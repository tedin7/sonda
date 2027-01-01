# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities privately via GitHub Security Advisories:
<https://github.com/tedin7/sonda/security/advisories/new>.

Do not post credentials, production hostnames, or unpatched exploit details in public issues.

## Security Model

- Production `caps`: `[.Clock, .Env, .Fs, .Net, .Stdio]` (`test_caps: [.Scheduler]`).
- Zero `unsafe`, zero FFI, zero `.Process` spawning.
- Redis passwords are read exclusively from the environment variable named in `auth_env`, never embedded in JSON config.
- HTTP probe requests sanitize CRLF; response buffers are strictly bounded (HTTP 64 KiB, Redis 4 KiB, MongoDB `OP_MSG` 1 MiB, daemon HTTP requests 4 KiB).
- Plaintext only by design until Blood's TLS stack is audited; bind the daemon to loopback or private networks (`127.0.0.1:9199` default).
