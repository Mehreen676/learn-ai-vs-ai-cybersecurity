# Step 00 environment audit, 2026-12-25 (run by my agent, Claude Code; read-only checks)

These are raw results from read-only commands, for my own notes. They aren't my readiness answers, and they don't show a fence test: those come later, from me.

## Hardware

- Windows 10 Pro build 19045; Intel Core i5-3470S, 4 logical CPUs; 7.9 GB RAM (about 0.7 GB free during the check, with Firefox, Edge, Avast, VS Code and Claude open)
- Disk: C: 184.1 GB free; F: 53.5 GB free; G: 63.3 GB free
- Hypervisor present: True. Page file 10 GB.
- WSL: default Ubuntu-22.04, version 2 (also "Ubuntu" and "docker-desktop" distros). No `%USERPROFILE%\.wslconfig`, so WSL takes its default: `free -m` inside Ubuntu showed 3860 MB total.

## Software

| Where | Tool | Version |
| --- | --- | --- |
| Windows | Git | 2.52.0.windows.1 (`core.autocrlf=true`, set in the system gitconfig) |
| Windows | Node | v25.2.1 |
| Windows | Python | 3.14.2 |
| Windows | Docker Desktop CLI | 29.1.3; engine not running (`dockerDesktopLinuxEngine` pipe missing) |
| Windows | GitHub Desktop | not found |
| Ubuntu-22.04 | git | 2.34.1 (`core.autocrlf` unset, so LF) |
| Ubuntu-22.04 | node / npm | v22.22.2 / 10.9.7 |
| Ubuntu-22.04 | python3 | 3.10.12 |
| Ubuntu-22.04 | docker | CLI present, no engine (Docker Desktop off) |
| Ubuntu-22.04 | containerlab | not installed (not needed: `lab/up.sh` runs it from its image) |
| Ubuntu-22.04 | opencode | not installed |

## Official tests

### Clone on the Windows desktop (`C:\Users\<user>\Desktop\<folder>\Panaversity-Cybersecurity`)

`node --test .claude/hooks/scope-guard.test.mjs`: **17 of 18 passed, 1 failed**: "the real SCOPE.md is read when no scope is given" (`'deny' !== 'allow'` for `docker exec clab-valmora-kali nmap -sn 10.66.10.0/24`).

Cause: Git for Windows checked the files out with CRLF line endings (`git ls-files --eol` shows `i/lf w/crlf` for SCOPE.md and lab/*.sh). The hook looks for the scope block with the pattern `` ```scope\n ``, which a CRLF file doesn't match, so the hook reads an empty scope and blocks everything (it fails closed: safe, but the lab couldn't be used). The lab's `.sh` scripts would also fail in bash with CRLF endings.

`python skills/work-checker/scripts/check.py selftest`: crashed with `PermissionError: [WinError 5]` while deleting read-only `.git/objects` in its temp folder (Windows-only). `rails`: None found.

### Clone inside Ubuntu (`~/code/learn-ai-vs-ai-cybersecurity`), as docs/set-up-your-computer.md says

Files checked out with LF (`i/lf w/lf`).

- `node --test .claude/hooks/scope-guard.test.mjs`: **18 of 18 passed, 0 failed**
- `python3 skills/work-checker/scripts/check.py selftest`: **24 of 24 tests passed**
- `python3 skills/work-checker/scripts/check.py rails`: **None found**

## SCOPE.md against lab/valmora.clab.yml

- `10.67.0.0/24`: the topology's `mgmt` network, `valmora-soc`, created `--internal` (no route out)
- `203.0.113.0/24`: the lab's simulated internet (documentation range), behind `edge`
- `10.66.0.0/16`, `fd66::/32`: the HQ, branch and WAN addresses I add from my own plan in Milestone 1 (the topology ships with no addresses yet; `lab/soc/soc-up.sh` routes 10.66.0.0/16 via hq-rtr)
- `10.68.0.0/16`, `fd68::/32`: the capstone lab (step 33)
- `192.0.2.0/24`, `198.51.100.0/24`, `2001:db8::/32`: documentation ranges for the synthetic logs
- No other networks are listed. No Worker host names yet.

## WSL limits (later the same day)

`%USERPROFILE%\.wslconfig` written with `[wsl2]` memory=4GB, processors=2, swap=2GB (WSL 3.0.5 supports all three). After WSL restarted (boot 2026-12-25 14:14):

- `free -h`: Mem total 3.8Gi, Swap 2.0Gi
- `nproc`: 2 (was 4 before, so the file is being read)
- `swapon --show`: /dev/sdc, partition, 2G

## Rails in the Ubuntu clone

- The repo is at `/home/<user>/code/learn-ai-vs-ai-cybersecurity` on the Linux filesystem (`/dev/sdd`), not under `/mnt/c`
- sha256 of `.claude/hooks/scope-guard.mjs` and `.claude/settings.json` match `RAIL_HASHES` in `skills/work-checker/scripts/check.py`
- `node --test .claude/hooks/scope-guard.test.mjs`: 18 of 18 passed
- `check.py stepcheck step-00-ready-scoped-and-sworn --run --save step-00-ready-scoped-and-sworn/step-check.md`: 2 exceptions (Reflection lines empty; no hours recorded), both for me to fill in

## Not done in this session

Fence tests, lab image pulls, lab start and stop: Docker Desktop wasn't running, and those commands need my approval in a session opened on the Ubuntu clone.
