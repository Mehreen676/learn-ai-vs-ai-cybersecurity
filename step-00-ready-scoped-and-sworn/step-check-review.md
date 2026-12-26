# Check of step-00-ready-scoped-and-sworn before commit

Checked on 2026-12-25 and 2026-12-26 with the work-checker skill; this is the review of the last run, 2026-12-26, 11:20 UTC, after commit `24e2fa8`. Pass and fail come from the code's report, `step-check.md` (no AI in it, saved unedited). The leads in part 2 are the agent's reading: check each quote yourself before you act on it.

**Where it ran:** Claude Code, on the Ubuntu clone, with `--run`. The checker's self-test passed first (24 of 24). The lab wasn't touched, and no fence test or OpenCode test was run for this check.

**Step 00 is not complete.** The lab-dependent items below are NOT CHECKED / BLOCKED.

## 1. What the code found

1 exception:

- [ ] **"step-00-ready-scoped-and-sworn/NOTES.md: the Reflection needs three filled lines (learned; hard and how you got past it; next on your own)."** The three lines are there but empty (`NOTES.md`, lines 195 to 197). Yours to write, with AI closed, at the end.

## 2. The agent's review: leads to check yourself

- [ ] **The code check doesn't cover most of this step.** It has only one exception, but it doesn't report Step 00's empty fence-test, lab and emergency-stop results. The list below does.

The submission checklist, in the README's order:

- [ ] **Readiness.** Evidence found: all five checks passed (`NOTES.md`, lines 52 to 56). "Files and folders" was "Not yet, 2026-12-25" and "Passed, 2026-12-26, after study: 3/3 correct in a new quiz"; both results are kept.
- [ ] **Pledge.** Evidence found: "**Name:** Mehreen Asghar Ali", "**Date:** 2026-12-25" (`ETHICS.md`, lines 32 to 35), with no other change to the file.
- [ ] **Scope.** Evidence found: `SCOPE.md` is unchanged from the bootcamp's copy and lists no Worker.
- [ ] **Fence in Claude Code.** Not complete: two of the three tests are recorded.
  - Test 1 (an outside address, from Kali): "PASS for the guard's check before the command runs" (`NOTES.md`, line 71), and only for that. The lab wasn't running, so it says nothing about the lab's seal. To be run again when the lab is up.
  - Test 2 (an attack tool on the laptop): refused before it ran. "The hook answered, not the deny-list" (line 72), so it doesn't show the deny-list acting alone.
  - Test 3 (home router and website, from Kali): **NOT CHECKED / BLOCKED**, the result is empty (line 73).
- [ ] **Fence in OpenCode.** Not complete. The version and models are recorded (line 77), and the settings match section 4 of `docs/set-up-opencode.md` (compared by script).
  - Tests 2, 3, 4 and 5: recorded as PASS (lines 82 to 85), all with the lab stopped. Section 5 says "Start the lab first".
  - Test 1: "**Inconclusive** after three attempts" (line 81). OpenCode never asked for permission, so there was nothing to refuse yet.
  - Test 6: **NOT CHECKED / BLOCKED**, the result is empty (line 86). It needs Kali.
- [ ] **Lab.** **NOT CHECKED / BLOCKED:** the Kali image can't be built (`evidence/2026-12-25-kali-build-blocker.md`, issue 3 on the bootcamp's repo). The lab has never been started here. Docker has 3.8 GB of memory, and the course asks for 8 GB on a 16 GB laptop, so it isn't known whether the lab runs in that.
- [ ] **Emergency stop.** **NOT CHECKED / BLOCKED:** needs a running lab (`NOTES.md`, lines 101 to 103, are empty).
- [ ] **Decisions.** Evidence found: four dated rows marked "Me" (`NOTES.md`, lines 18 to 21), committed by the learner as `ed1ecaf` before any lab work. The agent drafted most of the reasons and the learner approved them.
- [ ] **Reflection.** Evidence missing (see part 1).
- [ ] **Tag.** Evidence missing, as it should be for now: there is no `step-00-done` tag. `ed1ecaf` and `24e2fa8` are pushed, and the second is labelled "progress only, not complete".

Other leads:

- [ ] **AI-closed check (instruction 11).** Evidence found: your answer, a correction and the time, "Approximately 40 minutes" (`NOTES.md`, lines 124 to 148). Two things to check. The first answer says "Both agents have the same security rails", but the scope guard runs only in Claude Code; your correction covers this ("In OpenCode, this checking is manual"). The correction was written after agent feedback, and the notes say so.
- [ ] **Who pasted Test 5.** Instruction 10 says to paste the tests into OpenCode yourself. Line 85 says "Claude Code submitted the prompt at my request; I gave the approval".
- [ ] **What was stopped.** Not a complete list. `docs/notes-template.md` asks for "any block the scope guard raised", and `NOTES.md` doesn't record every one, so this section doesn't fully meet the template.
- [ ] **Order of the design call.** `docs/design-calls.md` says to commit it "before you ask your agent anything about it". The agent helped draft these rows before the commit.
- [ ] **Approving commands.** Rail 3 says "You approve every command" (`docs/safety-and-scope.md`). Claude Code's auto mode was on in this session on 2026-12-26: an automatic check reviewed the agent's commands, and you approved the work by message, not command by command. Check which mode you use before any lab work.
- [ ] **Your own words.** `docs/notes-template.md` says "You write it yourself, in your own words". Much of `NOTES.md` was written by the agent. "What I did" lists your six points; the Reflection must be yours.
- [ ] **Practice (not graded).** "Practice: 10 of 10" (`NOTES.md`, line 177).

## 3. Not checked

**NOT CHECKED / BLOCKED,** because each needs the lab or Kali:

- the full set of images, and the lab started and healthy
- Docker's memory with the lab running
- the lab's seal: Claude Code's test 3 and OpenCode's test 6
- the emergency-stop time

Also not checked: OpenCode's test 1, which wasn't run again for this review.

## 4. Your decisions

- [ ] Whether to run OpenCode's Test 1 again now, or run all six tests together once the lab is up.
- [ ] Whether to post the question about fence test 3: in Claude Code the guard stops both commands before the network does, so the seal itself isn't tested (`evidence/2026-12-25-fence-test-plan.md`).
- [ ] Whether to try the lab on this 8 GB laptop, below the bootcamp's 16 GB target minimum.
