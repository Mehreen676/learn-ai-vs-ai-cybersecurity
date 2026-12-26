# Step 00 Ubuntu session check, 2026-12-25 (run by my agent, Claude Code)

A second, independent check of the results in `2026-12-25-environment-audit.md`, from a session opened on the Ubuntu clone. These aren't fence tests or readiness answers.

| Check | Result |
| --- | --- |
| Platform and folder | Linux (WSL2); `/home/<user>/code/learn-ai-vs-ai-cybersecurity`, ext4 on `/dev/sdd`, 949 GB free inside the virtual disk (the real limit is the space free on C:) |
| Memory, swap, processors | 3.8Gi, 2.0Gi, 2 |
| Fork | `origin` is my fork, `upstream` is Panaversity; local `main`, my fork's `main` and Panaversity's `main` are all at `0f89bd1`; no tags on my fork |
| Line endings | SCOPE.md and the four main lab scripts are LF |
| Scope-guard tests | `node --test .claude/hooks/scope-guard.test.mjs`: 18 passed, 0 failed |
| Hook live in this session | Yes: it blocked three of my agent's commands (see "What was stopped" in `NOTES.md`) |
| Work-checker self-test | 24 of 24 passed |
| Rails | `check.py rails`: None found (includes the checksums of the hook, its tests and the settings) |
| Step check | `check.py stepcheck step-00-ready-scoped-and-sworn --run`: 2 exceptions (Reflection, hours) |
| Git identity in Ubuntu | not set at the first check; set by me later the same day, with my GitHub `noreply` address |
| Design call | committed by me as `ed1ecaf`, only `NOTES.md`, before any lab work |
| OpenCode, containerlab | not installed (containerlab isn't needed) |

## Correction to the earlier audit

The audit says the Docker CLI is present in Ubuntu. It isn't usable: `docker` there is Docker Desktop's placeholder, which answers "The command 'docker' could not be found in this WSL 2 distro. We recommend to activate the WSL integration in Docker Desktop settings." Next: start Docker Desktop, check that WSL integration is on for Ubuntu-22.04, and test again.

## Update, 2026-12-26

- Docker now works in Ubuntu (engine 29.10.2, 3.8 GB of memory, 2 processors), and OpenCode 2.6.7 is installed.
- Panaversity's `main` has moved one commit ahead, to `82dab6e`. It doesn't touch Step 00, the lab, `SCOPE.md` or the rails. My local `main` has my design call (`ed1ecaf`), which isn't pushed yet.
- Run again: scope-guard tests 18 of 18, work-checker self-test 24 of 24, rails and secrets "None found", step check the same 2 exceptions.
