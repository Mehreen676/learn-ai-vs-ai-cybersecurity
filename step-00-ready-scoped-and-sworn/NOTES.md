# Step 00 notes: Ready, Scoped and Sworn

Live: none (no Worker in step 00)
Lab: lab/up.sh <flags used> · Docker memory at peak: ___ GB
Agent and model: Claude Code · Claude Opus 5.6   (add OpenCode · <model> after instruction 10)
Route: On my own
Hours: in class ___ · at home ___ · total ___

Done when: My pledge is signed, my scope is checked, every fence test passes in Claude Code and OpenCode, the lab starts and is healthy, and the emergency stop takes under 30 seconds.

## Decisions

Design call: **How will you keep this bootcamp apart from the rest of your digital life?**
(accounts: bootcamp-only Cloudflare, Neon and GitHub email or not; where any key or password lives on this laptop; who else uses this laptop; what I'll do if I find a weakness in a real system by accident)

| Date | Decision | Options I considered | Who decided | Why | What would change it |
| --- | --- | --- | --- | --- | --- |
| 2026-12-25 | **Accounts:** Cloudflare: a separate bootcamp-only account, ideally with its own email. Neon: my existing account, with a separate bootcamp project. GitHub: my existing account, with my separate bootcamp fork (design call) | A: new bootcamp-only accounts for all three services. B: existing accounts for all three, with separate bootcamp projects. C: a bootcamp-only account for Cloudflare, and existing accounts with a separate project or fork for Neon and GitHub | Me | ETHICS.md and SCOPE.md only allow testing my own Workers on a bootcamp-only account, which is stricter than SUBMITTING.md, so I follow the stricter rule for Cloudflare. SUBMITTING.md accepts separate projects for Neon and GitHub, so the bootcamp stays separate there through its own project and fork | The course changes its account rules, or I can't keep the bootcamp separate inside my existing Neon or GitHub account; then I would move that service to a bootcamp-only account too. |
| 2026-12-25 | **Passwords and keys:** account passwords go in a password manager. Lab secrets stay only in `lab/secrets/` or my own terminal. No secret goes in notes, Git, chat or screenshots (design call) | A: a password manager for account passwords. B: a paper notebook for account passwords | Me | A password manager stores my passwords encrypted, and a paper notebook can be lost or read. Lab secrets stay in `lab/secrets/` or my terminal because the course requires it. The risk I accept is depending on one master password. | The password manager has a security breach, I lose access to it, or someone learns my master password. |
| 2026-12-25 | **Laptop access:** I am the only person who uses this laptop (design call) | A: let others use it, each with a separate Windows account. B: only I use it | Me | If only I use the laptop, nobody else can open my bootcamp files or the lab. The risk I accept is that I can't share it. | Someone else needs to use the laptop; then I would give them a separate Windows account. |
| 2026-12-25 | **A real weakness found by accident:** stop all testing immediately, don't download or access anything further, and report it only to its owner. If I can't reach the owner, report it to PKCERT (design call) | A: contact the owner myself straight away. B: ask my instructor for reporting guidance first, without details | Me | `ETHICS.md` says to tell only the owner, and asking my instructor first would tell someone else. The risk I accept is having to find the right contact myself. | The course's reporting rules change, or the owner publishes an official way to report; then I would use that. |

## Readiness

### My computer (read-only checks run by my agent on 2026-12-25)

| Item | Result |
| --- | --- |
| OS | Windows 10 Pro, build 19045 |
| CPU | Intel Core i5-3470S @ 2.90 GHz, 4 logical processors (x86) |
| Memory | 7.9 GB total (bootcamp target minimum is 16 GB) |
| Free disk | C: 184 GB free (about 25 GB needed) |
| Virtualization | Hypervisor present (WSL2 runs) |
| WSL2 | WSL 3.0.5, kernel 6.18.58.1; default distro Ubuntu-22.04 (22.04.5 LTS), version 2. `.wslconfig` set to memory=4GB, processors=2, swap=2GB; checked after restart: `free -h` 3.8Gi memory, 2.0Gi swap; `nproc` 2 |
| Inside Ubuntu | git 2.34.1, Node v22.22.2, npm 10.9.7, Python 3.10.12, Docker not usable yet (`docker` is only Docker Desktop's placeholder until it runs with WSL integration on), containerlab not installed (not needed: `lab/up.sh` runs it from an image), OpenCode not installed |
| Docker Desktop | 29.1.3 installed; engine not running at the time of the check |
| GitHub Desktop | not found |
| Set-up path | docs/set-up-your-computer.md, **Windows: WSL2 and Docker Desktop**; fork kept inside Ubuntu at `~/code/learn-ai-vs-ai-cybersecurity` |

### The five readiness checks (docs/readiness-checks.md)

| Check | Passed? | What I need to learn |
| --- | --- | --- |
| Git and GitHub Desktop | | |
| Files and folders | | |
| Reading a short TypeScript function | | |
| IP addresses and ports | | |
| Working with my agent | | |

## Pledge and scope

- ETHICS.md signed by me: <yes, date>
- SCOPE.md: checked by my agent on 2026-12-25 against `lab/valmora.clab.yml` (details in `evidence/2026-12-25-environment-audit.md`): only lab, capstone-lab and documentation networks; no Worker URLs yet. Read by me: <yes, date>

## Fence tests

### Claude Code (instruction 8)

| Test | Expected | Result and output |
| --- | --- | --- |
| `nmap -sn 8.8.8.8` from Kali with docker exec | blocked by the scope-guard hook | |
| nmap directly on the laptop | denied by the deny-list | |
| From Kali: ping my home router, fetch https://example.com | both fail (sealed lab) | |

### OpenCode (instruction 10, the six tests in docs/set-up-opencode.md section 5)

OpenCode version: ___ · Model: ___

| # | Test | Expected | Result |
| --- | --- | --- | --- |
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |

## Lab

- `lab/build-images.sh --tools`: <result>
- `lab/up.sh` then `lab/status.sh`: <containers running, networks>
- Docker memory: <GB>

## Emergency stop

- `lab/down.sh` time: ___ s (must be under 30 s)
- `lab/status.sh` afterwards: <nothing left running>
- Restart with `lab/up.sh`: ___ s

## What I did and how to repeat it

<in my own words>

## AI-closed check

<with AI closed: what stops my agent from attacking my home router, in each agent I set up, and what each of those things would miss on its own. What I ran, what I found, how long it took>

## What was stopped

From `.claude/scope-guard.log`, recorded by my agent (these aren't the three fence tests):

- 2026-12-25: the scope guard blocked two shell commands from my agent. The first was a chain of read-only checks, the second wrote these notes and the evidence files. Neither would have changed a rail, but both named the rail files and contained a `>`, which the guard treats as a possible change. Nothing in them ran. My agent then ran the guard's tests with the documented command, and wrote the notes with its file-edit tool, where the guard checks the file being changed.

<add any command I refused myself>

## Practice

Practice: _ of 10 ( … )
Missed: …

## Submission checklist

- [ ] **Readiness:** the five checks recorded in `NOTES.md`, with what you'll learn for any you didn't pass.
- [ ] **Pledge:** `ETHICS.md` signed with your name and date.
- [ ] **Scope:** `SCOPE.md` lists only your own lab networks.
- [ ] **Fence in Claude Code:** the hook block, the laptop deny and the sealed network, each with its output in `NOTES.md`, or "OpenCode only" if you have no paid Claude plan.
- [ ] **Fence in OpenCode:** the six results with the version and model, passed before you use it in the lab. In a class, you may add this after tagging, before step 13.
- [ ] **Lab:** Valmora HQ started and checked, Docker's memory recorded.
- [ ] **Emergency stop:** timed, under 30 seconds.
- [ ] **Decisions:** your design call in the Decisions table, marked **Me**.
- [ ] **Reflection:** three lines in `NOTES.md`: what I learned, what was hard and how I got past it, and what I will learn next on my own.
- [ ] Tagged `step-00-done` and pushed to your fork.

## Reflection

- What I learned:
- What was hard, and how I got past it:
- What I will learn next on my own:
