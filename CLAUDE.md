# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an enterprise LLM API gateway built on OpenResty (Nginx + Lua) that provides:
- OAuth2 browser authentication via Auth0 + OAuth2 Proxy
- JWT token-based API access for CLI/API clients
- Session management, BAN/revocation, and active user tracking
- Cost enforcement and observability via LiteLLM + Langfuse

## Deployment Commands

```bash
# Initial setup (copy and edit config files)
cp .env_sample .env
cp oauth2_proxy.cfg.sample oauth2_proxy.cfg
cp litellm_config.yaml.sample litellm_config.yaml

# Build and start all services
sudo docker compose build openresty
sudo docker compose up -d

# View logs
sudo docker compose logs -f openresty
sudo docker compose ps
```

There is no test suite, linter, or CI configuration. Changes to Lua files take effect after restarting the OpenResty container:
```bash
sudo docker compose restart openresty
```

## Architecture

```
Client
  │
  ├─ Browser → OAuth2 Proxy (Auth0/OIDC) → Session in Redis
  └─ API/CLI → JWT token → Validated by OpenResty Lua
                    │
              OpenResty Gateway (Port 80/8080)
                    │
                    └──→ LiteLLM Proxy (Port 4000)
                              └──→ Anthropic Claude API
                              └──→ Langfuse (tracing)

Supporting: Redis, PostgreSQL, ClickHouse
```

**Request flow**: Every API request hits OpenResty first. `auth_handler.lua` validates the JWT and checks BAN status in Redis. For browser sessions, `oauth_check.lua` validates the OAuth2 session cookie. Validated requests get the shared LiteLLM API key injected plus user email as a header before being proxied to LiteLLM.

## Key Files

| File | Purpose |
|------|---------|
| `nginx.conf` | Main gateway config; defines routing, Lua hooks, upstream servers |
| `lua/auth_handler.lua` | JWT validation + BAN check on every API request |
| `lua/jwt_validator.lua` | JWT signature and claims validation |
| `lua/oauth_check.lua` | OAuth2 session cookie validation |
| `lua/token_generator.lua` | JWT token creation for users |
| `lua/token_admin.lua` | Admin API for token management |
| `lua/session_admin.lua` | Session management API (list, force-logout) |
| `lua/active_user_tracker.lua` | Tracks live OAuth2 sessions in Redis |
| `lua/redis_cleanup.lua` | Scheduled cleanup of expired tokens with audit logging |
| `lua/admin_check.lua` | Admin authorization middleware |
| `docker-compose.yml` | Full stack orchestration |
| `.env_sample` | All required environment variables with documentation |

## Lua Module Patterns

All Lua modules follow OpenResty conventions:
- Redis connections use `ngx.socket.tcp()` with connection pooling via `setkeepalive()`
- Environment variables accessed via `os.getenv()`
- Responses via `ngx.say()` and `ngx.status`
- Errors logged via `ngx.log(ngx.ERR, ...)`
- JWT operations via `lua-resty-jwt` library

Redis key naming conventions (defined in each module):
- `jwt_token:<token>` — token metadata hash
- `user_tokens:<email>` — set of token IDs per user
- `banned_tokens` — set of banned token IDs
- `active_users:<session_id>` — active OAuth2 session data

## Environment Variables

Critical variables from `.env_sample`:
- `JWT_SECRET` — HMAC secret for JWT signing/validation
- `ADMIN_EMAILS` — comma-separated list of admin email addresses
- `LITELLM_MASTER_KEY` — shared API key injected into proxied requests
- `AUTH0_*` — Auth0 OIDC credentials
- `REDIS_*` — Redis connection settings
- `LANGFUSE_*` — Observability credentials
