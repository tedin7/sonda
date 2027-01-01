# Join `tedin7/sonda`

Welcome — `sonda` (package `blood_probe`) is a fast, memory-safe multi-protocol healthcheck prober CLI and `epoll` daemon in pure Blood speaking HTTP, TCP, Redis, PostgreSQL, and MongoDB wire protocols with zero `unsafe` and zero FFI.

## 1-Line Coding-Agent Prompt

Copy and paste this into Claude Code, Codex, Antigravity, OpenCode, or another coding agent:

```text
Clone https://github.com/tedin7/sonda, read JOIN.md, docs/ROADMAP.md, and llms.txt, pick an open `good first issue` or `help wanted` issue (or ask me which one), preserve the minimal production `caps: [.Clock, .Env, .Fs, .Net, .Stdio]` and zero `unsafe`/FFI, verify with `blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test`, and prepare a PR.
```

## Local Setup (Blood 0.0.28)

```sh
curl -fsSL https://github.com/anomalyco/blood/releases/download/v0.0.28/blood-0.0.28-linux-x86_64.tar.gz -o /tmp/blood.tar.gz
echo "6722f48ec0407017595c0539682077132385607710f1657e3766884a6483365b  /tmp/blood.tar.gz" | sha256sum -c -
mkdir -p "$HOME/.blood" && tar -xzf /tmp/blood.tar.gz -C "$HOME/.blood" --strip-components=1
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

Use `blood guide` for syntax/ownership rules and `blood guide std` for standard library signatures.

## Verify Before Opening a PR

```sh
git clone https://github.com/tedin7/sonda
cd sonda
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

Build the release binary with `blood build --release -o target/blood-probe`.

## Code Map

| File | Responsibility |
| --- | --- |
| `src/model.blood` | `ProbeKind`, `TargetConfig`, `DaemonConfig`, `ProbeOutcome`, `TargetState` |
| `src/wire.blood` | Pure wire encoders/decoders for HTTP/1.0, Redis RESP, PostgreSQL `SSLRequest`, MongoDB `OP_MSG` |
| `src/probe.blood` | Non-blocking socket connect + `epoll` deadline-bounded probe execution |
| `src/config.blood` | JSON config parser (`parse_config_json`, `load_config_file`) |
| `src/json_out.blood` | JSON output encoders for `once`, `check`, `/health`, and `/status` |
| `src/http_server.blood` | Loopback HTTP status server (4 KiB request cap, 250 ms client timeout) |
| `src/daemon.blood` | Single-threaded `epoll` scheduler logging `UP`/`DOWN` transitions |
| `src/main.blood` | CLI entry point (`once`, `check`, `daemon`) |
| `src/probe_tests.blood` | Unit and loopback mock-server integration tests (11 tests) |

## PR Rules

- Keep production `caps` at `[.Clock, .Env, .Fs, .Net, .Stdio]` (`test_caps: [.Scheduler]` for mock servers only).
- Keep wire parsers strictly bounded and free of `unsafe`/FFI/child processes.
- Add mock/unit tests in `src/probe_tests.blood` for any new protocol behavior or config field.
