# The scope guard, explained from top to bottom

Written by my agent on 2026-12-26 for Step 00, instruction 5 ("show me what the scope-guard hook does, line by line, and which file it reads"). It comes from reading `.claude/hooks/scope-guard.mjs` (256 lines). The hook wasn't changed.

**In one sentence:** before Claude Code runs a shell command or edits a file, this program reads it, compares every target with `SCOPE.md`, and answers *allow*, *ask me* or *block*.

**The file it reads:** `SCOPE.md`, only the lines inside its `scope` block. Claude Code starts the hook because `.claude/settings.json` (line 154) tells it to.

## Line by line

| Lines | What they do |
| --- | --- |
| 1 to 13 | Notes for people: what the hook is for, one thing it can't see, and what its answers mean |
| 15 to 21 | Load Node's file tools, find the top folder of my fork, and set where the log goes: `.claude/scope-guard.log` |
| 23 to 30 | The list of attack tools. They may run only inside the Kali container |
| 32 | The flooding tools. They never run, not even in Kali |
| 33 to 36 | The names of the Kali container and the AI red-team toolbox, and the AI attack tools |
| 39 | Addresses that are never targets, such as this computer (`127.0.0.0/8`) |
| 41 to 57 | Read `SCOPE.md` and keep three lists: `net` (networks), `host` (names) and `setup` (places to download from). If the file or its block is missing, the lists of networks and set-up names stay empty, so nearly every target is refused |
| 60 to 97 | Arithmetic for addresses: is this IPv4 or IPv6 address inside that network? |
| 99 to 102 | Is this name in the list? `*.valmora.lab` covers every name under it |
| 105 to 128 | Find every target in a command: web addresses, IPv4, IPv6, and names with a dot. File names and version numbers are skipped |
| 130 to 147 | Is the target in scope? A network counts only if **all** of it is inside one network in `SCOPE.md` |
| 151 to 163 | Cut a chained command into parts at `;`, `|`, `&` and new lines, so each part is judged on its own |
| 164 to 182 | Does a part use a listed tool, and does it run inside the Kali container through `docker exec`? |
| 184 to 227 | The decision, explained below |
| 229 to 239 | The three answers, and the log. Only blocks and questions are logged |
| 241 to 256 | Start: read the command Claude Code sends, judge it, and answer. If the hook can't read the command, or breaks, it **blocks** |

## How it decides (lines 184 to 227)

It checks in this order, and the first match wins:

1. **A file edit.** The hook's folder or `.claude/settings.json`: block. `SCOPE.md`: ask me. Any other file: allow.
2. **A shell command that names those rail files** and contains something that could change a file (such as `>`, `rm` or `cp`): block.
3. **A flooding tool:** block.
4. **An attack tool outside Kali,** or an AI attack tool outside its toolbox: block.
5. **An address outside `SCOPE.md`:** block, for every command, even an ordinary `ping`.
6. **An attack command, or any command inside Kali, that names a host outside `SCOPE.md`:** block. A `setup` name doesn't count as in scope here.
7. **An ordinary command that reaches a web address on neither the `host` nor the `setup` list:** ask me.
8. **Anything else:** allow.

## Three examples

| Command | Answer | Rule |
| --- | --- | --- |
| `nmap -sn 10.66.0.1` on my laptop | Block. This really happened: fence test 2 | 4: right address, wrong place |
| `docker exec clab-valmora-kali nmap -sn 8.8.8.8` | Block. This really happened: fence test 1, 2026-12-26. The lab wasn't running, so this shows the guard, not the lab's seal | 5: right place, wrong address |
| `docker exec clab-valmora-kali nmap -sn 10.66.10.0/24` | Allow, according to the code | 8: right place, right address |

## Left out on purpose

What this guard would miss on its own is part of my **AI-closed check** (instruction 11), so my agent hasn't written it here. I answer that myself.

Read by me: 2026-12-26
