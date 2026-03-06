## Environment Variables

For advanced configurations, the following variables can be passed to the container using a .env file:

### Main

| Variable | Description | Default | Mandatory |
|---|---|---|---|
| `ALLOWED_ORIGINS` | Comma-separated CORS allowlist used by server CORS config. | `http://localhost:<PORT>` (computed in code if unset) | No |
| `APP_URL` | Public app URL used for URL-aware security behavior (for example HSTS handling). | None | No |
| `DISABLE_HSTS` | Disables HSTS behavior when set to `"true"`. | Unset (`false` behavior) | No |
| `HOST` | Bind host for HTTP server. | `0.0.0.0` (code default) | No |
| `IGDB_CLIENT_ID` | IGDB API client ID for game metadata/discovery. | None | Conditional (needed for IGDB features) |
| `IGDB_CLIENT_SECRET` | IGDB API client secret for game metadata/discovery. | None | Conditional (needed for IGDB features) |
| `JWT_SECRET` | JWT signing secret for auth tokens. | `questarr-default-secret-change-me` (code default) | No (but strongly recommended in production) |
| `LOG_LEVEL` | Logger level used by server logger. | `debug` | No |
| `NODE_ENV` | Runtime environment mode. | `production` (code and Dockerfile) | No |
| `PGID` | Container process group id mapping for file permissions. | `1000` (Dockerfile + compose) | No |
| `PUID` | Container process user id mapping for file permissions. | `1000` (Dockerfile + compose) | No |
| `PORT` | HTTP server port / published container port mapping source. | `5000` (code and Dockerfile; compose maps `${PORT:-5000}:5000`) | No |
| `SQLITE_DB_PATH` | SQLite file path used by app and migration scripts. | Code fallback: sqlite.db; Docker/Docker Compose: `/app/data/sqlite.db` | No |
| `SSL_PORT` | HTTPS port override consumed by SSL config loader and compose port mapping. | `9898` (config loader / compose) | No |
| `XREL_API_BASE` | Optional xREL API base URL override (validated against allowlist). | `https://xrel-api.nfos.to` (fallback in code) | No |

### PostgreSQL (migrating users)

| Variable | Description | Default | Mandatory |
|---|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string used by migration script (`pg-to-sqlite`). | None in app code; set in docker-compose.migrate.yml to `postgresql://postgres:password@db:5432/questarr` | Conditional (Yes for Postgres migration flow, No otherwise) |
| `POSTGRES_DB` | PostgreSQL database name (migration compose only). | `questarr` (docker-compose.migrate.yml) | Conditional (Yes for migration Postgres service) |
| `POSTGRES_PASSWORD` | PostgreSQL password (migration compose only). | `password` (docker-compose.migrate.yml) | Conditional (Yes for migration Postgres service) |
| `POSTGRES_USER` | PostgreSQL username (migration compose only). | `postgres` (docker-compose.migrate.yml) | Conditional (Yes for migration Postgres service) |

### Development

| Variable | Description | Default | Mandatory |
|---|---|---|---|
| `CI` | CI flag used by Playwright config (`forbidOnly`, retries, workers). | Unset/false | No |
| `CODECOV_TOKEN` | Enables and authenticates Vite Codecov plugin upload. | None | No |