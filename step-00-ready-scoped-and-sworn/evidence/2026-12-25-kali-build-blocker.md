# Blocker: the Kali image can't be built yet (2026-12-25)

**Status: open**, waiting for the maintainers: [issue 3](https://github.com/panaversity/learn-ai-vs-ai-cybersecurity/issues/3), posted by the learner on 2026-12-25. Without `valmora/kali` the full lab can't start, so fence tests 1 and 3, the lab check and the emergency stop are still to do.

## What happened

*Corrected on 2026-12-26 from Avast's own log. The first version said Avast stepped in only during the second run.*

1. First run of `lab/build-images.sh`: Avast blocked two packages, one from each of two mirrors (table below). Later, connections to `mirror.yer.az` also failed. In all, 139 of 453 packages failed, and the build was stopped.
2. The mirror then answered (HTTP 200, three times), so the same script was run again, unchanged. Avast blocked one of the same packages again. The learner saw the alert and had the build stopped at once.

No Avast exception was made, the antivirus stayed on, and no other mirror was chosen by hand.

## What Avast blocked

From `report/WebShield.txt` in Avast's data folder, read only. Times are UTC, 2026-12-25.

| Time | Run | Package, and the file inside it | Detection | Source |
| --- | --- | --- | --- | --- |
| 11:55:45 | 1 | `bloodhound.py_1.9.0-0kali1_all.deb`: `bloodhound/ad/dumpntlm.py` | `Python:Agent-ABC [PUP]` | `http://mirror.yer.az/kali/pool/main/b/bloodhound.py/` |
| 11:56:26 | 1 | `python3-impacket_0.13.1-1_all.deb`: `impacket/examples/ntlmrelayx/clients/dcsyncclient.py` | `Python:CVE-2020-1472-B [Expl]` | `http://mirror.ourhost.az/kali/pool/main/i/impacket/` |
| 12:19:30 | 2 | the same `bloodhound.py` package and file | `Python:Agent-ABC [PUP]` | `http://mirror.yer.az/kali/pool/main/b/bloodhound.py/` |

Avast's message says it "aborted connection". The build logs agree: `apt` tried both packages again in the first run, and both ended in an error.

## Is it official Kali software?

- **The packages are.** `lab/images/kali/Dockerfile` asks for both by name. Kali's own package tracker lists the same versions in kali-rolling: [bloodhound.py 1.9.0-0kali1](https://pkg.kali.org/pkg/bloodhound.py) and [impacket 0.13.1-1](https://pkg.kali.org/pkg/impacket). The build asked `http.kali.org`, and the files came from the two mirrors.
- **The flagged files are a normal part of both tools.** Files with those names are in the public source of [BloodHound.py](https://github.com/dirkjanm/BloodHound.py/tree/master/bloodhound/ad) and [Impacket](https://github.com/fortra/impacket/tree/master/impacket/examples/ntlmrelayx/clients).
- **The exact copies aren't verified.** Avast stopped both downloads, so there is no file to compare with Kali's published checksum.

## What we know, and don't

- **Most likely Avast recognises the attack tools themselves, not a tampered mirror.** It named files that belong in these packages, on two different mirrors. This is likely, not proven, because the copies weren't checked.
- **Another mirror would probably not help,** because the same files would arrive.
- We don't know why the other connections to `mirror.yer.az` failed in the first run: the mirror, the network or Avast.
- The unfinished Kali image wasn't saved. Six finished images are intact: router, switch, radius, desktop, containerlab and Juice Shop. No other container changed.

## Is there an approved alternative?

None found in the README, `docs/`, `lab/` or Step 00 and step 13. They give no other mirror, no ready-made Kali image and no antivirus advice. `lab/README.md` lists a Windows laptop (WSL2) as still to be validated.

## Can the other images be built without Kali?

Not with the official script: its only option is `--tools`, and Kali comes before web, files, dc1, mail and Wazuh, so a failure at Kali stops the rest. Their Dockerfiles don't depend on Kali, so the script's own commands could be run one by one, but the docs don't mention this. Nothing was run. The question is in the issue below.

## The issue sent to the maintainers (my draft; the posted version has the same facts and questions)

**Title:** Step 00 on Windows/WSL2: Avast blocks the Kali image build, so the lab can't start

**Setup:** Windows with Avast, WSL2 (Ubuntu 22.04), Docker Desktop 4.103.0, 8 GB of RAM. Course files unchanged.

**What happened**

- `lab/build-images.sh` stops at `valmora/kali`. Kali's `http.kali.org` sent most package downloads to `mirror.yer.az`.
- First run: that mirror didn't answer, and 139 of 453 packages failed.
- Second run: Avast blocked `mirror.yer.az` as `Python:Agent-ABC [PUP]`, and I stopped the build. I don't know which file caused the alert, or whether it is a false alarm.
- I haven't made an antivirus exception or tried another mirror.
- Built or pulled so far: router, switch, radius, desktop, containerlab and Juice Shop.

**Questions**

1. The script builds Kali before web, files, dc1, mail and the three Wazuh images, and has no option to skip it. May I run the script's own `docker build` and `docker pull` commands for those seven images by hand?
2. Is there an approved Kali image (for example, a published `valmora/kali:2027.03` with its digest), an approved mirror, or a recommended way to install it with antivirus on?
3. How should I complete Step 00 on Windows/WSL2, including the fence tests that run inside Kali, the lab check and the emergency stop? If Kali can't be built yet, what evidence would you accept, or should I wait for a fix?
