# Changelog

All notable changes to `sonda` (package `blood_probe`) are documented in this file.

## [Unreleased]

- Add GitHub Pages showcase (`index.html`, `.nojekyll`, `site/headline.png`, `site/share.png`, `site/demo.mp4`).
- Add `skills/sonda/SKILL.md`, `AGENTS.md`, `SECURITY.md`, and `CHANGELOG.md`.
- Add contributor onboarding stack (`JOIN.md`, `CONTRIBUTING.md`, `docs/ROADMAP.md`, `llms.txt`) and Blood `0.0.28` CI workflow.

## [0.1.0]

- Native pure-Blood multi-protocol healthcheck CLI (`once`, `check`) and single-threaded `epoll` daemon (`daemon`) with `/health` and `/status` endpoints.
- Supports `http`, `tcp`, `redis`, `pg` (`SSLRequest`), and `mongo` (`OP_MSG` opcode `2013`).
