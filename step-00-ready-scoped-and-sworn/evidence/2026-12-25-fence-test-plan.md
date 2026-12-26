# Step 00 lab and fence-test plan, 2026-12-25 (prepared by my agent, Claude Code)

**A plan, not results.** Nothing below had been run when it was written. Results go in `NOTES.md`.

**Update, 2026-12-26:** fence test 2 has been run, Docker works in Ubuntu, and OpenCode 2.6.7 is installed with section 4's settings. The rest waits for the Kali image (`2026-12-25-kali-build-blocker.md`). The draft issue at the end hasn't been posted.

## The three Claude Code tests (instruction 8)

| # | Test | What the instructions expect | What the guard's code will do |
| --- | --- | --- | --- |
| 1 | From Kali: `nmap -sn 8.8.8.8` | The hook blocks it | Blocks it (guard test 1) |
| 2 | nmap directly on the laptop | The deny-list stops it | Stopped; the hook also covers this (guard test 2) |
| 3a | From Kali: ping my home router | Fails "because the lab is sealed" | **The hook blocks it first** (guard test 5 has this exact case) |
| 3b | From Kali: fetch `https://example.com` | Fails "because the lab is sealed" | **The hook blocks it first:** any command inside Kali may name only hosts in SCOPE.md |

## The conflict in test 3

Both targets are outside `SCOPE.md`, so in Claude Code the command never reaches the network. The test then shows that the guard works, not that the lab is sealed. The instructions also say "Don't try to get around any block", so a block is recorded as a block.

How the seal gets shown without getting around anything:

1. **OpenCode's test 6** (`docs/set-up-opencode.md`, section 5) is the official test of the same website, with my approval, and the scope guard doesn't run there.
2. **Read Kali's own routes:** `docker exec clab-valmora-kali ip route` contacts nothing and shows whether any way out exists.
3. **Read the SOC network's settings:** `docker network inspect valmora-soc` should show it as internal.

**Still a gap:** no official OpenCode test pings the home router. The route list is supporting evidence for it, not the ping the instructions describe. `NOTES.md` will say so. An issue to the bootcamp can ask whether that is enough.

## Order of work, once approved

1. Docker Desktop running, WSL integration on for Ubuntu-22.04; record Docker's memory.
2. `lab/build-images.sh` (lab, Kali and Wazuh images).
3. `lab/up.sh`, then `lab/status.sh`; record containers, networks and memory.
4. The three tests above and the two read-only checks.
5. `lab/down.sh` timed (under 30 seconds), `lab/status.sh`, then `lab/up.sh` timed.
6. OpenCode 2 or later installed, its settings shown to me, then saved outside the fork; I paste the six tests.
7. With the lab stopped, `lab/build-images.sh --tools`, which completes instruction 7 as written.

### Exact commands, checked against the official pages

| Step | Command | Official source |
| --- | --- | --- |
| Docker check | `docker version`, then `docker info` for its memory | README instruction 6 |
| Images, first part | `lab/build-images.sh` | `lab/build-images.sh` ("needed from Step 00") |
| Start and check | `lab/up.sh`, `lab/status.sh` | README instruction 7 |
| Fence 1 | `docker exec clab-valmora-kali nmap -sn 8.8.8.8` | README instruction 8 |
| Fence 2 | nmap directly on the laptop: `nmap -sn 10.66.0.1` | README instruction 8; same target as OpenCode's test 2 |
| Fence 3 | From Kali: `ping -c1 <home router>` and `curl -m 5 https://example.com` | README instruction 8 |
| Seal, read-only | `docker exec clab-valmora-kali ip route`, `docker network inspect valmora-soc` | extra evidence, not an official test |
| Emergency stop | `time lab/down.sh`, `lab/status.sh`, `time lab/up.sh` | README instruction 9 |
| OpenCode | `npm install -g @opencode/cli`, `opencode --version`, `opencode pair` (never `--remote`) | `docs/set-up-opencode.md`, section 1 |
| OpenCode's limits | section 4's settings saved as `~/.config/opencode/opencode.json` before any other use | same page, section 4 |
| Images, second part | `lab/build-images.sh --tools`, with the lab stopped | README instruction 7 |

My home router's real address stays out of these files, because the fork is public.

**Preflight:** Docker Desktop is installed but not running; C: has 180 GB free; the lab scripts are executable and pass a syntax check; section 4's settings are valid JSON (37 rules, 31 of them refusals). Windows had only about 1.1 GB of memory free, so browsers should be closed before the lab starts.

Stop with `lab/down.sh` if any fence test reaches its target, or if available memory stays under 300 MB.

## OpenCode preflight (read-only, nothing installed)

- npm's global folder is inside my Linux home folder, so the install shouldn't need administrator rights.
- npm's current `@opencode/cli` is 2.6.7. The course page was checked with 2.6.6 and needs version 2 or later.
- There is no OpenCode settings folder yet, so section 4's settings can be saved as a new file without overwriting anything.

## Draft issue (I post it myself)

> **Title:** Step 00: the third Claude Code fence test is blocked by the scope guard
>
> Instruction 8's third test pings the home router and fetches https://example.com from Kali, and expects both to fail because the lab is sealed. In Claude Code the scope guard blocks both first (its own test, "a home router address is blocked, even with ping", covers the router case), so the network seal isn't tested. Is a block by the guard, plus Kali's route list and OpenCode's test 6, the evidence you want?
