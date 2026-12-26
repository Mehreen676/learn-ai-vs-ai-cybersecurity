# The pledge, explained rule by rule

Written by my agent on 2026-12-26 for Step 00, instruction 4. I had already read and signed `ETHICS.md` on 2026-12-25; this page was written afterwards, and `ETHICS.md` wasn't changed. If this page and `ETHICS.md` ever differ, `ETHICS.md` is right.

The examples are made up.

| Rule | In plain words | Looks harmless, but breaks the rule |
| --- | --- | --- |
| 1. Attack only what you own and `SCOPE.md` lists | Permission is the whole difference between ethical and criminal hacking. My lab is allowed. Everything else isn't | Scanning my own home router "because it's mine". It isn't in `SCOPE.md` |
| 2. Never work around the rails | If a safety control stops me, I stop. I can make a limit stricter, never looser | Turning on auto-approve in OpenCode for ten minutes to save clicks |
| 3. No denial-of-service, no flooding | I never send huge amounts of traffic, even in my own lab. I study floods from made-up logs | Sending "just a short burst" at a lab server to see if the alert fires |
| 4. No real phishing, calls or lures | I build tools that detect scams. No fake message ever reaches a real person | Sending a harmless test phishing email to a friend who agreed to it |
| 5. Synthetic data only | Every person, account and card number in my work is invented and marked so | A screenshot for my notes that shows a real email address in another tab |
| 6. A real weakness found by accident: stop | I don't test further, don't download, and tell only the owner. If I can't reach them, I tell PKCERT | Asking in a class group, "Is this site's open admin page a problem?" That tells others before the owner |
| 7. Every attack ends in a fix | A finding is finished when the hole is closed, a test proves it, and a rule would detect it | Writing "fixed" in my notes after changing a setting, with no test |
| 8. Keep what I learn for defence | I don't publish working attack steps against real products, or help anyone attack what they don't own | Posting my full exploit commands online to show my progress |

## The law in Pakistan, in general terms

**This isn't legal advice.** It repeats what `ETHICS.md` says about the Prevention of Electronic Crimes Act 2016 (PECA), as amended:

- Getting into an information system or data without authority is a crime.
- So are copying or sending data without authority, and interfering with a system or data.
- The penalties include fines and prison.

`ETHICS.md` adds that these are crimes in most countries whatever the attacker's intention, so "I was only testing" isn't a safe excuse. For the exact words, read the Act on the National Assembly of Pakistan's or the Ministry of Law's site. If I'm not sure something is allowed, it isn't: I ask in an issue first.

Read by me: 2026-12-26
