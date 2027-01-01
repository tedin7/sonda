# Agent Instructions

## Software Craft

Software is art. There is beauty and elegance in code.

## Working in `sonda`

- Package name in `package.blood` is `blood_probe` (`entry: "main"`).
- Preserve minimal capabilities: `caps: [.Clock, .Env, .Fs, .Net, .Stdio]` and `test_caps: [.Scheduler]`.
- Keep zero `unsafe`, zero FFI, and zero `.Process` in production.
- Before opening a PR, read `JOIN.md`, `docs/ROADMAP.md`, and `llms.txt`, and run:
  ```sh
  blood check --all-errors .
  blood lint .
  BLOOD_NO_VERDICT_CACHE=1 blood test .
  ```
- Inspect exports with `blood map --sig`. Never commit secrets or real production hostnames/passwords.
