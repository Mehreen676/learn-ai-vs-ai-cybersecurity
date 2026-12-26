# Valmora HQ's lab file, explained

Written by my agent on 2026-12-26 for Step 00, instruction 7 ("explain `lab/valmora.clab.yml` to me"). It comes from reading the file and `lab/up.sh`. **The lab hasn't been started yet**, so nothing here is a test result.

## The idea

One text file lists the **nodes** (18 small containers) and the **links** (18 virtual cables). containerlab reads it and builds the network. The file has devices and cables only: I add addresses, VLANs, routing and security in Milestone 1.

## The devices

| Group | Device | What it is |
| --- | --- | --- |
| Head office | `hq-rtr` | The main router. Every site connects through it. It becomes the firewall in step 19 |
| | `hq-sw1` | The core switch |
| | `hq-admin`, `hq-staff1` | The admin desktop and a staff desktop |
| | `radius` | Checks who may join the network (802.1X, step 4) |
| Branches | `br1-rtr`, `br2-rtr`, `br3-rtr` | One router for each branch |
| | `br1-staff1`, `br2-staff1`, `br3-staff1` | One staff desktop for each branch |
| Outside | `edge` | A router that plays the internet, on `203.0.113.0/24`, a range reserved for documentation |
| | `kali` | The attacker, and the only place attack tools run |
| Servers, from step 13 | `dc1`, `files`, `web`, `mail`, `juice` | Directory, file shares, bank web page, mail, and a practice app that is insecure on purpose |

`lab/up.sh` starts the first 13. `--servers` adds the last five.

## The cables

| From | To | Why |
| --- | --- | --- |
| `hq-rtr` eth1 | `hq-sw1` eth1 | The trunk: one cable that carries every head office VLAN |
| `hq-sw1` eth2, eth3, eth4 | `hq-admin`, `hq-staff1`, `radius` | Head office machines plug into the switch |
| `hq-sw1` eth10 to eth14 | `dc1`, `files`, `web`, `mail`, `juice` | So do the servers |
| `hq-rtr` eth2, eth3, eth4 | `br1-rtr`, `br2-rtr`, `br3-rtr` | The long-distance (WAN) link to each branch |
| each branch router's eth2 | that branch's staff desktop | The branch's own network |
| `hq-rtr` eth5 | `edge` eth1 | The bank's way out to the pretend internet |
| `edge` eth2 | `kali` eth1 | The attacker starts outside the bank |
| `br1-rtr` eth3 | `kali` eth2 | A spare cable for an attack from inside. It stays down until a step needs it |

**Follow a packet:** from `br1-staff1` to `web`, it goes through `br1-rtr`, `hq-rtr`, `hq-sw1`, then `web`. Branches have no cable to each other, so branch 1 reaches branch 2 through `hq-rtr`. If `hq-rtr` stops, every site is cut off from the others.

## Why there is no management network

containerlab normally gives every device an extra connection to my computer, so that I can manage it. That connection could also be a way out of the lab. So the file sets `network-mode: none` on every device except `hq-rtr`: those 17 have only the cables above.

`hq-rtr` has one extra connection, to `valmora-soc` (`10.67.0.0/24`), where Wazuh joins in step 14. `lab/up.sh` creates that network with `--internal`, which gives it no route out.

No device publishes a port to my computer. My agent reaches a device with `docker exec`, which runs a command inside the container without using the network.

**This is the design, not the proof.** Fence test 3 tests the seal once the lab runs.
