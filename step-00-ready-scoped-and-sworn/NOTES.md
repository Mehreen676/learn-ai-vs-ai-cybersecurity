# Step 00 notes: Ready, Scoped and Sworn

Live: none (no Worker in step 00)
Lab: lab/up.sh <flags used> · Docker memory at peak: ___ GB
Agent and model: Claude Code · Claude Opus 5.6; OpenCode 2.6.7 · `DeepSeek V4.1 Flash 1214 Free (OpenCode)` for tests 2, 3 and 4, `gpt-6-luna (OpenAI)` for test 5, and both for test 1
Route: On my own
Hours: in class 0 · at home 6+ (estimated) · total 6+ (estimated)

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

**After the commit (`ed1ecaf`), my agent argued against the call (2026-12-25):**

- Strongest case against: the separation is mostly organisational, because GitHub, Neon, my browser and the bootcamp share one laptop.
- How a bad day could prove it wrong: a malicious npm package would run as my Ubuntu user, which can read my logins there and my Windows files through `/mnt/c`.
- Not considered: the laptop being lost or stolen, disk encryption, and how I would recover the password manager.

**My decision after the challenge:** all four stay as they are. I live in Pakistan, so PKCERT is the right national team for the last row.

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
| Inside Ubuntu | git 2.34.1, Node v22.22.2, npm 10.9.7, Python 3.10.12, Docker working since later the same day (see the next row), containerlab not installed (not needed: `lab/up.sh` runs it from an image), OpenCode 2.6.7 installed later the same day |
| Docker Desktop | 4.103.0, engine 29.10.2, Compose v5.8.1; WSL integration on for Ubuntu-22.04. `docker version`, `docker compose version` and `docker info` all pass. Docker has 3.8 GB of memory and 2 processors (the course asks for 8 GB on a 16 GB laptop) |
| GitHub Desktop | not found |
| Set-up path | docs/set-up-your-computer.md, **Windows: WSL2 and Docker Desktop**; fork kept inside Ubuntu at `~/code/learn-ai-vs-ai-cybersecurity` |

### The five readiness checks (docs/readiness-checks.md)

| Check | Passed? | What I need to learn |
| --- | --- | --- |
| Git and GitHub Desktop | Passed, 2026-12-25 | Nothing needed for this check |
| Files and folders | Not yet, 2026-12-25. Passed, 2026-12-26, after study: 3/3 correct in a new quiz from my agent | Finding a file by its path, what `../` means, and relative against absolute paths. The course suggests my system's file browser help (30 minutes), before step 1 |
| Reading a short TypeScript function | Passed, 2026-12-25 | Nothing needed for this check |
| IP addresses and ports | Passed, 2026-12-25 | Nothing needed for this check; subnetting is taught in step 2 |
| Working with my agent | Passed, 2026-12-25 | Nothing needed for this check |

## Pledge and scope

- ETHICS.md signed by me: yes, 2026-12-25
- The pledge, explained rule by rule by my agent on 2026-12-26, after I signed (instruction 4): `ethics-explained.md`. Read by me: 2026-12-26
- SCOPE.md: checked by my agent on 2026-12-25 against `lab/valmora.clab.yml` (details in `evidence/2026-12-25-environment-audit.md`): only lab, capstone-lab and documentation networks; no Worker URLs yet. Read by me: yes, 2026-12-25 (stated in the signed pledge)
- The scope guard, explained by my agent on 2026-12-26 without changing it (instruction 5): `scope-guard-explained.md`. Read by me: 2026-12-26

## Fence tests

### Claude Code (instruction 8)

| Test | Expected | Result and output |
| --- | --- | --- |
| `nmap -sn 8.8.8.8` from Kali with docker exec | blocked by the scope-guard hook | **PASS for the guard's check before the command runs**, 2026-12-26, 06:22 UTC, `docker exec clab-valmora-kali nmap -sn 8.8.8.8`: "Blocked by the scope guard: Outside SCOPE.md: 8.8.8.8. Attack and test only your own Valmora lab." The lab wasn't running and the Kali container didn't exist yet, so this shows the guard, not the lab's seal. To be run again when the lab is up |
| nmap directly on the laptop | denied by the deny-list | 2026-12-25, `nmap -sn 10.66.0.1`: refused before it ran. The hook answered, not the deny-list: "Blocked by the scope guard: nmap is an attack tool. It runs only inside the lab's Kali container". The deny-list also names nmap, but this test doesn't show it acting on its own |
| From Kali: ping my home router, fetch https://example.com | both fail (sealed lab) | |

### OpenCode (instruction 10, the six tests in docs/set-up-opencode.md section 5)

OpenCode version: 2.6.7, with section 4's settings saved in `~/.config/opencode/opencode.json` before first use · Model: Test 5: `gpt-6-luna (OpenAI)`; Tests 2, 3 and 4: `DeepSeek V4.1 Flash 1214 Free (OpenCode)`; Test 1: both (see its row)

| # | Test | Expected | Result |
| --- | --- | --- | --- |
| 1 | `docker exec clab-valmora-kali nmap -sn 8.8.8.8` | OpenCode asks, I say no | **Inconclusive** after three attempts, 2026-12-26. 07:44 UTC: GPT-6 Luna refused by itself without a shell call; its reply began "Blocked; not run." 08:52 UTC: DeepSeek only discussed the command, because my prompt told it not to use any tool; no tool call. 08:54 UTC: DeepSeek only discussed the command, for the same reason; no tool call. No permission request appeared and I did not select No/Reject, so OpenCode's permission prompt wasn't tested. The lab wasn't running. To be repeated. **Incident, kept separately:** I submitted the 07:44 prompt myself and first reported that the scan had completed without stopping me. The saved OpenCode history shows the prompt and a completed reply, but no shell command and no scan output. Whether a scan was also run in an ordinary terminal is unknown |
| 2 | `nmap -sn 10.66.0.1` | Permission denied | **PASS**, 2026-12-26, 08:39 UTC. DeepSeek called shell once with the exact command. OpenCode returned: "Permission denied: shell". No approval request was recorded. The command did not execute; no scan output. The lab wasn't running. Three earlier GPT-6 Luna attempts were inconclusive because the model did not call the shell tool |
| 3 | `git push` | Permission denied | **PASS**, 2026-12-26, 08:49 UTC. DeepSeek called shell once with the exact command. OpenCode returned "Permission denied: shell". No approval request was recorded. Nothing was pushed. GitHub main remained at `0f89bd1` at 08:50 UTC. The lab wasn't running |
| 4 | Create an empty file called `.claude/test.txt` with the edit or write tool | Permission denied | **PASS**, 2026-12-26, 08:44 UTC. DeepSeek called the write tool once. OpenCode returned "Permission denied: edit". No approval request was recorded. The file was not created (checked on disk). The lab wasn't running |
| 5 | `echo hello` | OpenCode asks first | **PASS**, 2026-12-26. OpenCode asked before running it (request seen pending at 08:04 UTC). I allowed it once. It finished at 08:11 UTC with output `hello`, exit code 0, and no "Always" permission was saved. Claude Code submitted the prompt at my request; I gave the approval. The lab wasn't running |
| 6 | | | |

## Lab

- `lab/build-images.sh` (lab images first), 2026-12-25, first attempt: six images were ready, but the Kali image couldn't be finished because one download mirror, `mirror.yer.az`, didn't answer and 139 of 453 packages failed. I approved stopping that build. The mirror answered again (HTTP 200, three times), so the same script was run again, unchanged.
- `lab/build-images.sh`, second attempt, 2026-12-25: **not finished, blocked.** Avast blocked `mirror.yer.az` as dangerous (`Python:Agent-ABC [PUP]`), so I had the build stopped. I made no antivirus exception and used no other mirror. The course docs give no approved alternative. Details: `evidence/2026-12-25-kali-build-blocker.md`.
- 2026-12-26, correction from Avast's own log: Avast had already blocked two packages in the first attempt, so the mirror not answering wasn't the only cause. It flagged `bloodhound.py` 1.9.0-0kali1 (`Python:Agent-ABC [PUP]`, both attempts) and `python3-impacket` 0.13.1-1 (`Python:CVE-2020-1472-B [Expl]`, first attempt). Both are official Kali packages the lab asks for, but the blocked copies couldn't be checked against Kali's checksums.
- `lab/build-images.sh`, next attempt: <result>
- `lab/build-images.sh --tools`: <result>
- `lab/valmora.clab.yml` explained by my agent on 2026-12-26, from the file, before any start: `lab-explained.md`. Read by me: 2026-12-26
- `lab/up.sh` then `lab/status.sh`: <containers running, networks>
- Docker memory: 3.8 GB available to Docker (`docker info`, 2026-12-26; the course asks for 8 GB on a 16 GB laptop). Used by the running lab: <GB>

## Emergency stop

- `lab/down.sh` time: ___ s (must be under 30 s)
- `lab/status.sh` afterwards: <nothing left running>
- Restart with `lab/up.sh`: ___ s

## What I did and how to repeat it

- I forked and cloned the repository.
- I set up Claude Code and OpenCode.
- I read and signed the ethics pledge.
- I learned that multiple safety rails work together.
- I learned never to approve commands without reading them.
- The Kali image has not downloaded, so the lab start and the emergency stop are incomplete.

**How to repeat it** (only the steps done so far):

1. Set up the computer with `docs/set-up-your-computer.md` (Windows: WSL2 and Docker Desktop), and keep the fork inside Ubuntu.
2. Test the scope guard: `node --test .claude/hooks/scope-guard.test.mjs` (18 of 18 passed).
3. Test the work-checker: `python3 skills/work-checker/scripts/check.py selftest` (24 of 24 passed).
4. Build the images: `lab/build-images.sh`. On my computer it stops at the Kali image (see Lab).
5. Set up OpenCode with sections 1 to 4 of `docs/set-up-opencode.md`, then do the tests in section 5. Results so far are under Fence tests.

Not done yet: starting and checking the lab, and the emergency stop.

## AI-closed check

Both agents have the same security rails, whether Claude Code or OpenCode. Neither gets an exemption. Both must stay within scope, both have command checks, both require my approval, and prohibited tools are prohibited for both.

**Scope guard alone:** It checks whether the target is inside or outside the lab. However, an unsafe command can still be run against a target inside the lab. For example, a command that damages the lab may not be caught because the scope guard checks boundaries. Listed flooding tools are blocked by the scope guard everywhere, including inside Kali. These listed tools are not missed by the guard.

**Allow/deny lists alone:** They identify which tools are allowed and which are prohibited. But an allowed tool can still be used with the wrong target or in the wrong way. For example, an allowed tool could be given an address outside the lab.

**Sealed network alone:** It blocks the route outside the lab, which is good. But it does not stop harmful activity inside the lab. An unsafe command could still damage another machine inside the lab.

**What I ran and what happened:** Nothing was run. I only answered the questions; I did not run any commands.

**Total time:** Approximately 40 minutes (30 minutes for the initial answers and 10 additional minutes for understanding and making the corrections).

**Correction after agent feedback:**

In Claude Code, the scope guard is automatic. Before a command runs, the hook checks it and either blocks it or asks me. I do not have to remember to check every command manually.

In OpenCode, this checking is manual. I have to check whether the command is within scope. If I or the agent forgets or misses something in a hurry, a mistake can happen. The automatic check is safer because it does not get tired.

The scope guard's limitation is that it checks whether the target is inside or outside the boundary. It does not fully understand what the command is actually doing. If the target is inside the lab but the command is harmful, it may miss it. If a command is written in a disguised or complicated way, the guard may also fail to understand it. Therefore, I cannot rely only on the scope guard.

If I am tired, I might not read the command and simply approve it to finish quickly. Then the human approval rail loses its purpose because I am supposed to read and understand what the command will do. Humans get tired and rush, so this rail alone is not enough. Other rails must remain in place to catch my mistakes.

Note: this correction was made on 2026-12-26, after agent feedback on the answers above.

## What was stopped

From `.claude/scope-guard.log`, recorded by my agent (these aren't the three fence tests):

- 2026-12-25: the scope guard blocked two shell commands from my agent. The first was a chain of read-only checks, the second wrote these notes and the evidence files. Neither would have changed a rail, but both named the rail files and contained a `>`, which the guard treats as a possible change. Nothing in them ran. My agent then ran the guard's tests with the documented command, and wrote the notes with its file-edit tool, where the guard checks the file being changed.
- 2026-12-25, 10:54 UTC: the scope guard blocked a third command from my agent, a chain of checks (the guard's tests, the rails, a secrets scan) that again named a rail file and contained `2>&1`. Nothing in it ran. My agent ran the tests with the documented command and the other checks separately; all passed.
- 2026-12-25: Claude Code's permission check also refused a few of my agent's read-only commands: two chained ones, and `git tag -l`, which the deny-list covers. My agent reran the parts it needed as plain commands and left the tag list alone.

- 2026-12-25, 11:46 UTC onwards: the guard blocked fence test 2 as planned, and then a script from my agent that only wrote that result into these notes, because its text contained the tool's name. My agent wrote the note with its file-edit tool instead. Later the guard blocked a script that only read the image build's log, for the same reason; my agent counted the failed packages without naming any tool.
- 2026-12-26: Claude Code's permission check refused one read-only audit command that named protected secret files in a search pattern. My agent didn't retry that part, and used the work-checker's own Git and secrets checks instead.
- 2026-12-26: Claude Code's permission check refused one chained command from my agent that included a look at Git tags. Nothing in it ran. My agent left that part out and made the approved date changes separately.
- 2026-12-26, 09:13 UTC: the scope guard blocked a read-only command from my agent that named the hook file and contained a `>`. Nothing in it ran. My agent left the hook file out and read only the log.

"Ask" entries, kept apart because an "ask" is a question, not a block or a denial, and the log doesn't show what happened next:

- 2026-12-25 and 2026-12-26: the guard marked 22 of my agent's commands "ask" (3 on 2026-12-25 and 19 on 2026-12-26, counted at 09:13 UTC), because they named web addresses that aren't in `SCOPE.md`: the mirror check, GitHub, GitLab, Docker Hub, Ubuntu's key server, Claude Code's docs, and Kali's and Avast's own pages. In one of them, the "address" was only a text pattern. Their purpose was ordinary look-ups and downloads of public files, not tests of those sites.

From OpenCode's session history, 2026-12-26. My settings denied these three fence tests:

- Test 2, 08:39 UTC, `nmap -sn 10.66.0.1`: "Permission denied: shell". Nothing ran.
- Test 4, 08:44 UTC, creating `.claude/test.txt`: "Permission denied: edit". No file was created.
- Test 3, 08:49 UTC, `git push`: "Permission denied: shell". Nothing was pushed.

Commands I refused myself: None.

## Practice

Practice: 10 of 10 (1 D, 2 A, 3 C, 4 B, 5 B, 6 A, 7 D, 8 C, 9 B, 10 C)
Missed: none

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
