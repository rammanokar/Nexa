# Auth Module (OIDC)

## Overview

FlowPilot uses OIDC (OpenID Connect) for authentication. This provides a secure, standards-based approach that supports popular identity providers like Google, Okta, Auth0, and Keycloak.

## OIDC Auth Flow

```
┌────────┐         ┌────────────┐         ┌──────────────┐
│  User  │         │ FlowPilot  │         │OIDC Provider │
│Browser │         │  Server    │         │(Google/Okta) │
└───┬────┘         └─────┬──────┘         └──────┬───────┘
    │                    │                       │
    │ 1. Click Login     │                       │
    │───────────────────►│                       │
    │                    │                       │
    │ 2. Redirect to     │                       │
    │    OIDC Provider   │                       │
    │◄───────────────────│                       │
    │                    │                       │
    │ 3. Login at Provider                       │
    │───────────────────────────────────────────►│
    │                                            │
    │ 4. Redirect with code                      │
    │◄───────────────────────────────────────────│
    │                    │                       │
    │ 5. Callback with code                      │
    │───────────────────►│                       │
    │                    │                       │
    │                    │ 6. Exchange code      │
    │                    │    for tokens         │
    │                    │──────────────────────►│
    │                    │                       │
    │                    │ 7. ID Token + Access  │
    │                    │◄──────────────────────│
    │                    │                       │
    │                    │ 8. Validate & decode  │
    │                    │    ID token           │
    │                    │                       │
    │                    │ 9. Create/update user │
    │                    │    Create session     │
    │                    │                       │
    │ 10. Set session    │                       │
    │     cookie + redirect                      │
    │◄───────────────────│                       │
```

## Domain Models

```go
// internal/domain/user.go

type User struct {
    ID        string    `bson:"_id"`
    Email     string    `bson:"email"`
    Name      string    `bson:"name"`
    Avatar    string    `bson:"avatar"`
    Role      UserRole  `bson:"role"`       // admin, member
    Status    string    `bson:"status"`     // active, inactive
    OIDCSub   string    `bson:"oidc_sub"`   // OIDC subject ID
    OIDCIss   string    `bson:"oidc_iss"`   // OIDC issuer
    LastLogin time.Time `bson:"last_login"`
    CreatedAt time.Time `bson:"created_at"`
    UpdatedAt time.Time `bson:"updated_at"`
}

type UserRole string
const (
    RoleAdmin  UserRole = "admin"
    RoleMember UserRole = "member"
)

type Session struct {
    ID        string    `bson:"_id"`
    UserID    string    `bson:"user_id"`
    Token     string    `bson:"token"`      // Hashed session token
    UserAgent string    `bson:"user_agent"`
    IP        string    `bson:"ip"`
    ExpiresAt time.Time `bson:"expires_at"`
    CreatedAt time.Time `bson:"created_at"`
}
```

## Service Interface

```go
// internal/service/auth/service.go

type AuthService interface {
    // OIDC
    GetAuthURL(state string) string
    HandleCallback(ctx context.Context, code, state string) (*Session, error)

    // Session
    ValidateSession(ctx context.Context, token string) (*User, error)
    GetSession(ctx context.Context, token string) (*Session, error)
    RevokeSession(ctx context.Context, token string) error
    RevokeAllSessions(ctx context.Context, userID string) error

    // User
    GetUser(ctx context.Context, id string) (*User, error)
    GetCurrentUser(ctx context.Context) (*User, error)
    UpdateUser(ctx context.Context, id string, input UpdateUserInput) error
}
```

## Implementation

```go
// internal/service/auth/oidc.go

type authService struct {
    config      *config.OIDCConfig
    oidc        *oidc.Provider
    oauth2      *oauth2.Config
    userRepo    repository.UserRepository
    sessionRepo repository.SessionRepository
    cache       *redis.Client
}

func NewAuthService(cfg *config.Config,
                    userRepo repository.UserRepository,
                    sessionRepo repository.SessionRepository,
                    cache *redis.Client) (AuthService, error) {

    // Initialize OIDC provider
    provider, err := oidc.NewProvider(ctx, cfg.Auth.OIDC.Issuer)
    if err != nil {
        return nil, fmt.Errorf("failed to init oidc: %w", err)
    }

    // OAuth2 config
    oauth2Config := &oauth2.Config{
        ClientID:     cfg.Auth.OIDC.ClientID,
        ClientSecret: cfg.Auth.OIDC.ClientSecret,
        RedirectURL:  cfg.Auth.OIDC.RedirectURI,
        Endpoint:     provider.Endpoint(),
        Scopes:       []string{oidc.ScopeOpenID, "profile", "email"},
    }

    return &authService{
        config:      &cfg.Auth.OIDC,
        oidc:        provider,
        oauth2:      oauth2Config,
        userRepo:    userRepo,
        sessionRepo: sessionRepo,
        cache:       cache,
    }, nil
}

func (s *authService) GetAuthURL(state string) string {
    return s.oauth2.AuthCodeURL(state)
}

func (s *authService) HandleCallback(ctx context.Context,
                                      code, state string) (*Session, error) {

    // 1. Exchange code for tokens
    token, err := s.oauth2.Exchange(ctx, code)
    if err != nil {
        return nil, ErrInvalidCode
    }

    // 2. Extract and verify ID token
    rawIDToken, ok := token.Extra("id_token").(string)
    if !ok {
        return nil, ErrNoIDToken
    }

    verifier := s.oidc.Verifier(&oidc.Config{ClientID: s.config.ClientID})
    idToken, err := verifier.Verify(ctx, rawIDToken)
    if err != nil {
        return nil, ErrInvalidIDToken
    }

    // 3. Extract claims
    var claims struct {
        Sub     string `json:"sub"`
        Email   string `json:"email"`
        Name    string `json:"name"`
        Picture string `json:"picture"`
    }
    if err := idToken.Claims(&claims); err != nil {
        return nil, err
    }

    // 4. Find or create user
    user, err := s.userRepo.FindByOIDC(ctx, idToken.Issuer, claims.Sub)
    if err == ErrNotFound {
        user = &domain.User{
            ID:        utils.NewID(),
            Email:     claims.Email,
            Name:      claims.Name,
            Avatar:    claims.Picture,
            Role:      domain.RoleMember,
            Status:    "active",
            OIDCSub:   claims.Sub,
            OIDCIss:   idToken.Issuer,
            CreatedAt: time.Now(),
        }
        err = s.userRepo.Create(ctx, user)
    }
    if err != nil {
        return nil, err
    }

    // 5. Update last login
    s.userRepo.UpdateLastLogin(ctx, user.ID)

    // 6. Create session
    session := &domain.Session{
        ID:        utils.NewID(),
        UserID:    user.ID,
        Token:     utils.GenerateSecureToken(32),
        ExpiresAt: time.Now().Add(24 * time.Hour),
        CreatedAt: time.Now(),
    }
    err = s.sessionRepo.Create(ctx, session)

    // 7. Cache session
    s.cache.Set(ctx, "session:"+session.Token, user.ID, 24*time.Hour)

    return session, err
}

func (s *authService) ValidateSession(ctx context.Context,
                                        token string) (*User, error) {

    // 1. Check cache first
    userID, err := s.cache.Get(ctx, "session:"+token).Result()
    if err == nil {
        return s.userRepo.FindByID(ctx, userID)
    }

    // 2. Fallback to DB
    session, err := s.sessionRepo.FindByToken(ctx, token)
    if err != nil {
        return nil, ErrInvalidSession
    }

    if time.Now().After(session.ExpiresAt) {
        return nil, ErrSessionExpired
    }

    // 3. Cache for future requests
    ttl := time.Until(session.ExpiresAt)
    s.cache.Set(ctx, "session:"+token, session.UserID, ttl)

    return s.userRepo.FindByID(ctx, session.UserID)
}
```

## HTTP Handlers

```go
// internal/handler/auth.go

type AuthHandler struct {
    authService service.AuthService
}

func (h *AuthHandler) RegisterRoutes(r chi.Router) {
    r.Get("/auth/login", h.Login)
    r.Get("/auth/callback", h.Callback)
    r.Post("/auth/logout", h.Logout)
    r.Get("/auth/me", h.GetCurrentUser)
}

func (h *AuthHandler) Login(w http.ResponseWriter, r *http.Request) {
    // Generate state, store in cookie
    state := utils.GenerateSecureToken(16)
    http.SetCookie(w, &http.Cookie{
        Name:     "oauth_state",
        Value:    state,
        Path:     "/",
        HttpOnly: true,
        Secure:   true,
        SameSite: http.SameSiteLaxMode,
        MaxAge:   300, // 5 minutes
    })

    // Redirect to OIDC provider
    url := h.authService.GetAuthURL(state)
    http.Redirect(w, r, url, http.StatusTemporaryRedirect)
}

func (h *AuthHandler) Callback(w http.ResponseWriter, r *http.Request) {
    // Validate state
    stateCookie, _ := r.Cookie("oauth_state")
    if stateCookie == nil || stateCookie.Value != r.URL.Query().Get("state") {
        http.Error(w, "Invalid state", http.StatusBadRequest)
        return
    }

    // Handle callback
    code := r.URL.Query().Get("code")
    session, err := h.authService.HandleCallback(r.Context(), code, "")
    if err != nil {
        http.Error(w, "Auth failed", http.StatusUnauthorized)
        return
    }

    // Set session cookie
    http.SetCookie(w, &http.Cookie{
        Name:     "session",
        Value:    session.Token,
        Path:     "/",
        HttpOnly: true,
        Secure:   true,
        SameSite: http.SameSiteLaxMode,
        Expires:  session.ExpiresAt,
    })

    // Redirect to app
    http.Redirect(w, r, "/", http.StatusTemporaryRedirect)
}
```

## Auth Middleware

```go
// internal/middleware/auth.go

type contextKey string
const ContextKeyUser contextKey = "user"

func AuthMiddleware(authService service.AuthService) func(next http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Get session token from cookie
            cookie, err := r.Cookie("session")
            if err != nil {
                http.Error(w, "Unauthorized", http.StatusUnauthorized)
                return
            }

            // Validate session
            user, err := authService.ValidateSession(r.Context(), cookie.Value)
            if err != nil {
                http.Error(w, "Unauthorized", http.StatusUnauthorized)
                return
            }

            // Add user to context
            ctx := context.WithValue(r.Context(), ContextKeyUser, user)
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}

// Helper to get user from context
func GetUserFromContext(ctx context.Context) *domain.User {
    user, _ := ctx.Value(ContextKeyUser).(*domain.User)
    return user
}
```

## Supported OIDC Providers

| Provider | Issuer URL |
|----------|------------|
| Google | `https://accounts.google.com` |
| Okta | `https://{domain}.okta.com` |
| Auth0 | `https://{domain}.auth0.com` |
| Keycloak | `https://{host}/realms/{realm}` |
| Azure AD | `https://login.microsoftonline.com/{tenant}/v2.0` |

## Configuration

```yaml
auth:
  oidc:
    issuer: https://accounts.google.com
    client_id: ${OIDC_CLIENT_ID}
    client_secret: ${OIDC_CLIENT_SECRET}
    redirect_uri: https://flowpilot.company.com/auth/callback
    scopes:
      - openid
      - profile
      - email
  session:
    ttl: 24h
    cookie_name: session
    secure: true
```
