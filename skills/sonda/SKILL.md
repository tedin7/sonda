---
name: sonda
description: Pure-Blood multi-protocol healthcheck CLI and epoll daemon (`blood_probe`) speaking HTTP/1.0, PostgreSQL SSLRequest, Redis RESP, MongoDB OP_MSG, and TCP with zero unsafe and zero FFI. Use when configuring, running, or contributing to tedin7/sonda.
---

# sonda

Memory-safe multi-protocol healthcheck prober CLI and single-threaded `epoll` daemon written in pure Blood (`package: blood_probe`).

## Build & Verify

```sh
git clone https://github.com/tedin7/sonda
cd sonda
blood check --all-errors .
blood lint .
BLOOD_NO_VERDICT_CACHE=1 blood test .
blood build --release -o target/blood-probe
```

## Capabilities & Constraints

- Production `caps`: `[.Clock, .Env, .Fs, .Net, .Stdio]`
- Test-only `test_caps`: `[.Scheduler]` (loopback mock servers)
- Zero `unsafe`, zero FFI, zero `.Process`, zero `.Scheduler` in production.
- Secrets for Redis are passed only via env var name (`auth_env`), never stored in JSON config.

## CLI Workflows

```sh
blood-probe once --kind pg --host 127.0.0.1 --port 5432
blood-probe once --kind mongo --host 127.0.0.1 --port 27017
blood-probe once --kind redis --host 127.0.0.1 --port 6379 --auth-env REDIS_PASSWORD
blood-probe once --kind http --host 127.0.0.1 --port 8123 --path /ping --expect Ok.
blood-probe check /etc/blood-probe/config.json
blood-probe daemon /etc/blood-probe/config.json
```

Daemon endpoints (default `127.0.0.1:9199`): `GET /health` (`200`/`503`) and `GET /status` (per-target JSON).

## Source Map

Inspect signatures anytime with `blood map --sig`.

- `src/wire.blood`: `build_http_request`, `parse_http_response`, `build_resp_command`, `build_redis_ping`, `build_redis_auth`, `build_pg_ssl_request`, `check_pg_ssl_reply`, `build_mongo_ping`, `parse_mongo_ping_response`
- `src/probe.blood`: `run_probe`, `run_probe_with_poller`
- `src/config.blood`: `parse_config_json`, `load_config_file`
- `src/daemon.blood`: `run_daemon`, `run_daemon_with_listener`
- `src/http_server.blood`: `/health` and `/status` HTTP responder
