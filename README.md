[![sonda — Mission Control multi-protocol healthcheck prober in pure Blood](site/headline.png)](https://tedin7.github.io/sonda/)

# sonda

[![CI](https://github.com/tedin7/sonda/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/sonda/actions/workflows/ci.yml)
[![BloodPkg](https://bloodpkg.org/badge/tedin7/sonda.svg)](https://bloodpkg.org/pkg/tedin7/sonda/)

[Live Site](https://tedin7.github.io/sonda/) · [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [Skill](skills/sonda/SKILL.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md) · [llms.txt](llms.txt)

<p align="center">
  <a href="https://tedin7.github.io/sonda/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="sonda live demo preview">
    </picture>
  </a>
</p>

A fast, ultra-lightweight, memory-safe multi-protocol healthcheck prober CLI and
daemon written in pure [Blood](https://github.com/anomalyco/blood) (`v0.0.23`).

## You need | You write

| You need | You write |
|---|---|
| Probe PostgreSQL without credentials | `blood-probe once --kind pg --host 127.0.0.1 --port 5432` |
| Probe MongoDB via native `OP_MSG` | `blood-probe once --kind mongo --host 127.0.0.1 --port 27017` |
| Probe Redis with env-var password | `blood-probe once --kind redis --host 127.0.0.1 --port 6379 --auth-env REDIS_PASSWORD` |
| One-shot batch check | `blood-probe check /etc/blood-probe/config.json` |
| Persistent `epoll` daemon | `blood-probe daemon /etc/blood-probe/config.json` |

### Agent Skill & Help Build It

```sh
npx skills add tedin7/sonda
```

```text
Clone https://github.com/tedin7/sonda, read JOIN.md, docs/ROADMAP.md, and llms.txt, pick an open good first issue, keep caps unchanged, run blood check --all-errors . && blood lint . && BLOOD_NO_VERDICT_CACHE=1 blood test ., and open a PR.
```

> **Note:** `sonda` (package `blood_probe`) is an **independent project, not part of Blood** or the
> official Blood organization.

`sonda` speaks five real wire protocols directly over `std.sys.Net` and
`std.sys.Poll` — with **zero `unsafe`**, **zero FFI**, and **zero child-process
spawning** — replacing heavyweight per-service healthcheck scripts (`mongosh`,
`pg_isready`, `redis-cli`, `curl`, bash `/dev/tcp` loops) with a single ~578 KiB
native binary (~0.7 MiB PSS live daemon footprint).

## Why sonda

| Probe | Legacy tooling | sonda |
|---|---|---|
| MongoDB | `mongosh` (Node.js runtime, ~275 MB RAM, >1s startup) | Native `OP_MSG` (opcode `2013`) BSON `{ "ping": 1, "$db": "admin" }` (<1 ms, <1 MiB PSS) |
| PostgreSQL | `pg_isready` / `psql` fork + libpq | Native 8-byte `SSLRequest` checking postmaster `'N'`/`'S'` byte (zero fork, zero credentials) |
| Redis | `redis-cli` fork + shell secret handling | Native RESP `PING` + optional `AUTH` read from an environment variable name |
| HTTP | `curl` / Python scripts | Native HTTP/1.0 `GET` checking status (`200..399` or exact code) + optional body substring |
| TCP | `bash /dev/tcp` or `nc` | Non-blocking `connect` + `epoll` deadline enforcement |
| Daemon observability | Ad-hoc cron + log spam | Single-threaded `epoll` daemon logging only `UP`/`DOWN` transitions + JSON `/health` and `/status` |

## Supported Wire Protocols

1. **`http`** — Sends a CRLF-sanitized HTTP/1.0 `GET <path>` with `Connection: close`, validates the HTTP status code (`200..399` by default, or exact `expect_status`), and optionally checks for a substring in the response body (e.g., `Ok.` for ClickHouse `/ping`).
2. **`tcp`** — Non-blocking TCP connect with strict end-to-end monotonic deadline enforcement.
3. **`redis`** — Sends RESP `*1\r\n$4\r\nPING\r\n` and verifies `+PONG`. When `auth_env` is configured, reads the password from that environment variable (never stored in the JSON config), sends `AUTH <pass>` checking `+OK`, then `PING`.
4. **`pg`** — Sends the 8-byte PostgreSQL `SSLRequest` startup packet (`00 00 00 08 04 d2 16 2f`) and verifies the single-byte postmaster response `'N'` (SSL disabled) or `'S'` (SSL enabled). Proves live postmaster protocol readiness without authenticating or opening a backend session.
5. **`mongo`** — Encodes a 51-byte MongoDB wire protocol `OP_MSG` (`opCode = 2013`) carrying BSON `{ "ping": 1, "$db": "admin" }`, reads the length-prefixed `OP_MSG` reply frame, validates header fields (`opCode == 2013`, `responseTo == 1`, section kind `0`), and walks the BSON body document to verify `"ok"` is truthy (`1.0`, `1`, or `true`).

## Capabilities & Security Model

`package.blood` declares the minimal production capability set:

- **Production `caps`:** `[.Clock, .Env, .Fs, .Net, .Stdio]`
- **Test-only `test_caps`:** `[.Scheduler]` (used only by unit/integration tests to spawn loopback mock TCP servers via `fork`)
- **Zero `unsafe`**, **zero FFI**, **zero `.Process`**, **zero `.Scheduler`** in the production binary.
- All sockets use non-blocking I/O with a single monotonic deadline covering connect, send, and receive.
- Daemon HTTP endpoints bind to `127.0.0.1:9199` by default and enforce a 4 KiB request cap and 250 ms per-client I/O timeout.

## Build & Test

Requires Blood toolchain `v0.0.23` and Clang 16+:

```sh
blood check --all-errors .
blood test --dev .
blood test --release .
blood lint .
blood build --release -o target/blood-probe
```

## CLI Reference

### Single probe (`once`)

```sh
blood-probe once \
  --kind <http|tcp|redis|pg|mongo> \
  --host <ip-or-host> \
  --port <u16> \
  [--path </health>] \
  [--expect <substr>] \
  [--expect-status <code>] \
  [--auth-env <ENV_VAR>] \
  [--timeout-ms <ms>] \
  [--name <label>]
```

Prints a single JSON object to stdout. Exits `0` if healthy, `1` if unhealthy, `2` on CLI/config error.

### Batch check (`check`)

```sh
blood-probe check /etc/blood-probe/config.json
```

Probes all configured targets once (reusing a single `Poller`), prints a JSON summary to stdout, and exits `0` only if every target is healthy (`1` otherwise).

### Persistent daemon (`daemon`)

```sh
blood-probe daemon /etc/blood-probe/config.json
```

- Runs an initial sweep of all targets and logs a single startup summary line to stderr.
- Enters a single-threaded `epoll` event loop that wakes only on due probe intervals or incoming HTTP requests.
- Logs to stderr **only** on state transitions (`UP -> DOWN`, `DOWN -> UP`, or initial `INIT DOWN`).
- Serves JSON status endpoints on `listen_host:listen_port`:
  - `GET /health` — `200 OK` (`{"status":"ok",...}`) when all targets are healthy, `503 Service Unavailable` (`{"status":"degraded",...}`) otherwise.
  - `GET /status` — `200 OK` with full per-target health, latency, status code, check/failure counters, and RFC 3339 timestamps.

### Systemd installation

```sh
sudo install -m 0755 target/blood-probe /usr/local/bin/blood-probe
sudo mkdir -p /etc/blood-probe
sudo cp blood-probe.example.json /etc/blood-probe/config.json
sudo cp packaging/blood-probe.service /etc/systemd/system/blood-probe.service
sudo systemctl daemon-reload
sudo systemctl enable --now blood-probe
```

## Measured Footprint & Latency

Measured on Linux x86-64 (`blood build --release`, Blood `v0.0.23`) against local loopback services (30 samples per protocol):

| Metric | Measured value |
|---|---|
| Release binary size | 577 KiB (591,080 bytes) |
| Live daemon PSS (`/proc/<pid>/smaps_rollup`) | 721 KiB (~0.70 MiB) |
| Live daemon Private_Dirty (heap + stack) | 144 KiB (~0.14 MiB) |
| Live daemon RSS | 2,176 KiB (~2.12 MiB) |
| Idle CPU | 0.0% |
| TCP loopback probe (median / p95) | 266.5 µs / 346 µs |
| MongoDB `OP_MSG` loopback probe (median / p95) | 865.5 µs / 1,219 µs |
| PostgreSQL `SSLRequest` loopback probe (median / p95) | 1,655 µs / 2,138 µs |
| HTTP/1.0 loopback probe (median / p95) | 3,021.5 µs / 3,960 µs |

## Limits

- **No TLS/HTTPS yet:** Blood's `pkg/tls` is currently pre-alpha and unaudited, so `blood-probe` intentionally supports plaintext local/private-network endpoints only (`http`, `tcp`, `redis`, `pg`, `mongo`).
- **Sequential probe scheduling inside the daemon:** The daemon runs in a single OS thread without `.Scheduler`; while individual probes are deadline-bounded and HTTP accepts are drained between probes, very large target lists with slow unreachable hosts can delay adjacent ticks up to `timeout_ms`. Keep `timeout_ms` tight (e.g., 500–2000 ms) for daemon deployments.
- **Response size caps:** HTTP probe responses are capped at 64 KiB, Redis replies at 4 KiB, MongoDB `OP_MSG` replies at 1 MiB, and daemon HTTP requests at 4 KiB.
- **Redis AUTH:** Only `AUTH <password>` (Redis 5+/default user ACL) is currently sent; ACL username + password (`AUTH <user> <pass>`) is not yet implemented.
- **Pre-alpha language:** Built with Blood `v0.0.23`; Blood syntax and stdlib APIs may change before Blood 1.0.

## AI Assistance Disclosure

AI coding assistants were used during the design, implementation, testing, and documentation of this project, with all code verified via compiler type/ownership checks, linter checks, unit/loopback tests, and live service benchmarks.

## License

Licensed under the [MIT License](LICENSE).
