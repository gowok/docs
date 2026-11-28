# Configuration

Gowok is configured through a configuration file (commonly `config.yaml`).
The file is loaded automatically when the project runs, and values are exposed via `gowok.Config` and `gowok.Config.Map()`.

## Structure

### Top-level

- `env` (string) - Environment name.
- `net` - Network listener settings. See [Net](#net).
- `web` - HTTP server settings. See [Web](#web).
- `security` - Security settings. See [Security](#security).
- `sql` (map: name -> SQL) - Named SQL connections. See [SQL](#sql).
- `smtp` (map: name -> Smtp) - Named SMTP connections. See [Smtp](#smtp).
- `others` (map: string -> any) - Arbitrary custom values.
- `env_file` (string) - Path to a `.env` file to load before parsing the config.
- `is_testing` (bool) - Testing flag.
- `forever` (bool, internal) - Runtime flag; not normally configured.

### Net

- `enabled` (bool, default: `false`) - Enable the network listener.
- `type` (string) - Listener type: `tcp` or `unix`.
- `address` (string) - Listener address, e.g. `:8080`, `localhost:8080`, `/tmp/app.sock`.

### Security

- `secret` (string) - Secret used for encryption/hashing (JWT, password hashing, etc.).

### Web

- `enabled` (bool, default: `false`) - Enable the HTTP server.
- `host` (string) - HTTP listener address, e.g. `:8080`, `localhost:8080`.
- `log` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable HTTP request logging.
- `cors` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable CORS middleware.
  - `allow_origins` (string) - Comma-separated allowed origins.
  - `allow_credentials` (bool) - Allow credentials.
  - `allow_methods` (string) - Comma-separated allowed methods.
  - `allow_headers` (string) - Comma-separated allowed headers.
  - `max_age` (int) - Preflight cache max age.
  - `expose_headers` (string) - Comma-separated exposed headers.
- `pprof` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable pprof endpoints.
  - `prefix` (string) - pprof route prefix.
- `rate_limit` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable rate limiting.
  - `requests` (int) - Allowed requests per window.
  - `window` (string duration, default: `1m`) - Rate limit window.
  - `burst` (int) - Burst size.
  - `exclude` (list of string) - Excluded paths.
  - `key` (string) - Key strategy: `client_ip`, `xff`, or `header:Name`.
  - `trusted_proxies` (list of string) - Trusted proxy IPs/CIDRs.
- `request_id` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable request ID middleware.
  - `header` (string) - Request ID header name.
- `timeout` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable request timeout.
  - `duration` (string duration) - Timeout duration.
- `compress` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable response compression.
  - `level` (int) - Compression level.
  - `brotli_level` (int) - Brotli compression level.
  - `zstd_level` (int) - Zstd compression level.
  - `content_types` (list of string) - Content types to compress.
- `auth_bearer` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable bearer token auth.
  - `header` (string) - Authorization header name.
  - `context_key` (string) - Context key for the authenticated value.
  - `realm` (string) - Auth realm.
  - `exclude` (list of string) - Excluded paths.
  - `tokens` (list of string) - Static bearer tokens.
  - `jwt_secret` (string) - JWT secret.
  - `authorizer` and `error_handler` are code hooks, not YAML values.
- `auth_basic` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable basic auth.
  - `realm` (string) - Auth realm.
  - `exclude` (list of string) - Excluded paths.
  - `authorizer` and `error_handler` are code hooks.
- `body_limit` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable request body size limit.
  - `limit` (int64) - Maximum body size in bytes.
  - `error_handler` is a code hook.
- `real_ip` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable real client IP resolution.
  - `trusted_proxies` (list of string) - Trusted proxy IPs/CIDRs.
- `idempotency` (optional object or null)
  - `enabled` (bool, default: `false`) - Enable idempotency middleware.
  - `header` (string) - Idempotency key header.
  - `ttl` (string duration) - Key TTL.
  - `methods` (list of string) - HTTP methods to apply.
  - `required` (bool) - Require the idempotency key.
  - `store` and `error_handler` are code hooks.
- `views`
  - `enabled` (bool, default: `false`) - Enable server-side views.
  - `dir` (string, default: `./views`) - Views directory.
  - `layout` (string) - Layout template.
- `static`
  - `enabled` (bool, default: `false`) - Enable static file serving.
  - `prefix` (string, default: `/public`) - URL prefix.
  - `dir` (string, default: `./public`) - Static files directory.

### SQL (map entry)

- `enabled` (bool, default: `false`) - Enable this connection.
- `driver` (string) - Driver key: `postgres`, `mysql`, `mariadb`, `sqlite3`.
- `dsn` (string) - Connection string.
- `with` (map: string -> string) - Additional driver options.
- `max_open_conns` (int) - Maximum open connections.
- `max_idle_conns` (int) - Maximum idle connections.
- `conn_max_lifetime` (string duration) - Maximum connection lifetime.
- `conn_max_idle_time` (string duration) - Maximum idle time.

### Smtp (map entry)

- `from` (string)
- `user` (string)
- `pass` (string)
- `host` (string)
- `port` (string)

### Others

`others` is a map of `string -> any` for custom configuration values.

## Optional object fields

Fields typed as `some.Some[T]` (`log`, `cors`, `pprof`, `rate_limit`, `request_id`, `timeout`, `compress`, `auth_bearer`, `auth_basic`, `body_limit`, `real_ip`, `idempotency`) may be omitted, `null`, or an object. When omitted or `null`, the middleware is disabled.

## Discovery and loading

- Default candidate files are resolved by `ConfigFiles(...)`. When none is provided, discovery returns no file.
- Register candidate files with `gowok.ConfigFiles("config.yaml", "config.local.yaml")`.
- The config file can be selected with the `--config` flag.
- Load a `.env` file via `env_file` in the config or the `--env-file` flag.
- Supported file types: `yaml`, `yml`, `json`, `toml`.
- File contents are processed with `os.ExpandEnv` before parsing.

## Reading configuration

To read the typed configuration:

```go
fmt.Println(gowok.Config)
```

To read the raw map:

```go
fmt.Println(gowok.Config.Map())
```

`gowok.Config.Map()` returns `map[string]any`.

## Example

```yaml
env: dev
net:
  enabled: true
  type: tcp
  address: ":8080"
web:
  enabled: true
  host: ":8080"
  log:
    enabled: true
security:
  secret: change-me
sql:
  default:
    enabled: true
    driver: postgres
    dsn: postgres://user:pass@localhost:5432/db
smtp:
  default:
    from: noreply@example.com
    host: smtp.example.com
    port: "587"
others:
  feature_flag: true
env_file: .env
is_testing: false
```