# Roadmap — `sonda`

## What it does today (`v0.1.0`)

`sonda` (package `blood_probe`) is a zero-`unsafe`, zero-FFI, zero-fork multi-protocol healthcheck CLI and daemon (~577 KiB release binary, ~721 KiB PSS live daemon footprint) running on Blood `0.0.28`:

- **Five real wire protocols (`src/wire.blood`, `src/probe.blood`):**
  - `http`: CRLF-sanitized HTTP/1.0 `GET` with status range (`200..399` or `expect_status`) and optional body substring (`expect`), 64 KiB cap.
  - `tcp`: Non-blocking TCP connect with end-to-end monotonic deadline enforcement.
  - `redis`: RESP `PING` + optional `AUTH <password>` from `auth_env` env var, 4 KiB cap.
  - `pg`: 8-byte PostgreSQL `SSLRequest` checking postmaster `'N'`/`'S'` byte.
  - `mongo`: 51-byte `OP_MSG` (`opCode = 2013`) BSON `{ "ping": 1, "$db": "admin" }`, checking header and truthy `"ok"` field, 1 MiB cap.
- **CLI & daemon (`src/main.blood`, `src/daemon.blood`, `src/http_server.blood`):**
  - `once` (single probe JSON), `check` (batch config JSON), `daemon` (single-threaded `epoll` loop logging only state transitions).
  - Loopback JSON status server exposing `GET /health` (`200`/`503`) and `GET /status` with per-target latency and counters.
  - Hardened systemd unit at `packaging/blood-probe.service` and sample config at `blood-probe.example.json`.
- **Verification:** `11` unit & loopback integration tests passing under Blood `0.0.28` (`check`, `lint`, `test`).

## How we're expanding it

### Near-term

- **Redis ACL username + password (`AUTH <user> <pass>`):** Support optional `auth_user_env` / `auth_user` config for Redis 6+ ACL deployments while keeping secrets out of config files.
- **Prometheus exposition endpoint (`GET /metrics`):** Add an optional `/metrics` endpoint alongside `/health` and `/status` emitting target up/down gauge, latency, and check/failure counters with zero allocations per scrape where practical.
- **HTTP `HEAD` / custom method & `Host` header validation:** Let HTTP probes specify method/headers cleanly (e.g., `User-Agent` or `Host` override for vhost healthchecks) with strict CRLF sanitization.

### Medium-term

- **Non-blocking multi-target probe overlap in the daemon:** Avoid head-of-line blocking when multiple slow/unreachable targets share a single-threaded `epoll` loop by tracking in-flight probe sockets in the main poller state machine.
- **Additional plaintext wire protocols:** Candidate lightweight probes for Memcached (`version\r\n`), ClickHouse native/HTTP defaults, gRPC healthcheck framing, or DNS UDP/TCP queries.
- **Config validation diagnostics:** Report exact target index and field name on malformed JSON configs, including duplicate target names and invalid port/timeout bounds.

### Longer-term

- **Optional TLS/HTTPS probe backend:** Evaluate opt-in TLS probing once Blood's `pkg/tls` reaches audited maturity, keeping plaintext minimal builds available.
- **Webhook/transition notifier hook:** Optional rate-limited alert dispatch on `UP -> DOWN` / `DOWN -> UP` transitions without adding `.Process` capabilities.
