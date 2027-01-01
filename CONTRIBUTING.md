# Contributing to `sonda`

Thank you for contributing! `sonda` (`blood_probe`) is an independent MIT-licensed pure-Blood healthcheck prober.

## Prerequisites

- Blood `0.0.28` (`blood --version`)
- Clang 16+ (for native builds)

See [JOIN.md](JOIN.md) for install commands and the 1-line coding-agent prompt.

## Development Workflow

1. Fork and create a branch from `main`.
2. Keep production `caps` minimal (`[.Clock, .Env, .Fs, .Net, .Stdio]`) — never add `.Process`, `unsafe`, or FFI.
3. Enforce strict response-size caps, CRLF sanitization, and monotonic deadlines on all socket I/O.
4. Add unit or loopback mock-server tests in `src/probe_tests.blood`.
5. Run checks before opening a PR:
   ```sh
   blood check --all-errors
   blood lint
   BLOOD_NO_VERDICT_CACHE=1 blood test
   ```

## Conventions

- **Secrets:** Never place credentials in JSON config files; reference environment variable names (like `auth_env`).
- **Loopback tests:** Use `test_caps: [.Scheduler]` mock listeners rather than requiring external databases in CI.
- **No silent errors:** Return descriptive `WireVerdict` / `ProbeOutcome` details on protocol mismatches or timeouts.

## AI Assistance

AI-assisted contributions are welcome provided the author reviews the diff, confirms all checks pass, and documents any limits clearly in the PR.
