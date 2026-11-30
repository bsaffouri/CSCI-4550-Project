# CSCI 4550 Mini Internet Project

A small virtual internet built in Python 3 using UDP sockets. Two hosts exchange messages through four routers, each running as its own process on one machine. On top of this best-effort network we implemented **Track B: reliable transfer** (stop-and-wait with ACKs, timeouts, retransmission and duplicate detection).

## Team

| Member | Area |
|---|---|
| Aida Bah | Packet format and validation (`packet.py`), hosts (`host.py`), stop-and-wait / best-effort sender (`sender.py`), fake-neighbor DATA drop mode, unit and sender tests |
| Breona Saffouri | Topology and forwarding configs, routers (`router.py`, incl. `--drop-ack`), receiver (`receiver.py`), README launch instructions |

Sahand Darwish was originally assigned network conditions, logs and evidence; that part was not completed. Breona took over the receiver and ACK-drop tool. See the final report for details.

## Topology

```
              RB
             /  \
H1 —— RA          RD —— H2
             \  /
              RC
```

All links are bidirectional. H1 and H2 are never neighbors, so all traffic passes through the routers. The upper path goes through RB and the lower path through RC; the active path is chosen by the static forwarding tables.

### Devices

| Device | Virtual address | UDP endpoint |
|---|---|---|
| Host 1 | H1 | 127.0.0.1:50001 |
| Router A | RA | 127.0.0.1:50002 |
| Router B | RB | 127.0.0.1:50003 |
| Router C | RC | 127.0.0.1:50004 |
| Router D | RD | 127.0.0.1:50005 |
| Host 2 | H2 | 127.0.0.1:50006 |

Ports 50001–50006 avoid conflicts with port 5000, which macOS uses.

### Links

| Link | Role |
|---|---|
| H1 ↔ RA | edge |
| RA ↔ RB | upper path |
| RB ↔ RD | upper path |
| RA ↔ RC | lower path |
| RC ↔ RD | lower path |
| RD ↔ H2 | edge |

## Repository layout

| Path | Contents |
|---|---|
| `src/packet.py` | Packet encoding, decoding and validation (no network I/O) |
| `src/host.py` | Host: PROBE/ECHO, RTT and timeout tracking |
| `src/router.py` | Static router: hop limit, neighbor check, drop logging, `--drop-ack` |
| `src/sender.py` | Track B sender: stop-and-wait and best-effort modes |
| `src/receiver.py` | Track B receiver: ACKs, duplicate detection, linger |
| `tests/fake_neighbor.py` | Stand-in for RA or RD used for fault tests |
| `tests/test_packet.py`, `tests/test_sender.py` | Unit and end-to-end tests |
| `config/` | Topology and forwarding tables |
| `docs/packet_spec.md` | Packet format and sender/receiver states |
| `docs/evidence.pdf` | Terminal screenshots for every test in the report |

## Requirements

- Python 3 (standard library only; no packages to install)
- Wireshark (optional, for packet captures)

## Setup and launch

Run every command from the project root, with each process in its own terminal.

| | Windows | macOS / Linux |
|---|---|---|
| Python command | `python` (or `py`) | `python3` |
| Path separator | `src\host.py` | `src/host.py` |

The examples below use macOS/Linux syntax. On Windows, replace `python3` with `python` and `/` with `\`.

Check the setup by running the unit tests:

```
python3 -m unittest discover -s tests
```

### Configuration files

| File | Purpose |
|---|---|
| `config/topology.json` | Every device's host, port and neighbors |
| `config/forwardingUpper.json` | Static routes for H1 ↔ H2 via RB |
| `config/forwardingLower.json` | Static routes for H1 ↔ H2 via RC |
| `config/forwardingLoop.json` | RA and RB forward H2 traffic to each other, for the hop-limit test |

To switch paths, restart the routers with a different forwarding file. The topology file stays the same.

The router name (`RA`, `RB`, `RC` or `RD`) and `--forwarding` are required; `--config` defaults to `config/topology.json`. Device names are case-sensitive. Each router drops packets whose hop limit is 1 or less, packets for unknown destinations, and packets whose next hop is not a neighbor, and logs the reason.

## Common network tests

### Upper path (via RB)

Start each process in its own terminal, routers first:

```
python3 src/router.py RA --forwarding config/forwardingUpper.json
python3 src/router.py RB --forwarding config/forwardingUpper.json
python3 src/router.py RD --forwarding config/forwardingUpper.json
python3 src/host.py H2
python3 src/host.py H1 --count 20
```

H1 should print `summary: sent=20, received=20, timeouts=0, ...`. The router logs show each probe crossing RA → RB → RD, with the hop limit falling from 8 to 5.

### Probes from H2 to H1

Same routers as above, then:

```
python3 src/host.py H1
python3 src/host.py H2 --count 20
```

### Lower path (via RC)

Start RA, RC and RD with `config/forwardingLower.json` instead, then the hosts as above.

### Hop-limit loop

Start only RA and RB with `config/forwardingLoop.json`, then:

```
python3 src/host.py H1 --count 1
```

The probe bounces between RA and RB, losing one hop each time. RB logs `DROP hop limit` and H1 reports a timeout.

### Invalid packet

Do not start the real routers (the fake neighbor uses RD's port). Start H2, then send it a packet that is not valid JSON, then a valid probe:

```
python3 src/host.py H2
python3 tests/fake_neighbor.py RD --mode send --target H2 --packet garbage
python3 tests/fake_neighbor.py RD --mode send --target H2 --destination H2
```

H2 logs `invalid packet, dropped: packet is not valid UTF-8 JSON: ...` and keeps running. It then answers the valid probe with an ECHO, which the fake neighbor prints.

### Host-only check with a fake router

```
python3 tests/fake_neighbor.py RA --mode echo
python3 src/host.py H1 --count 4 --interval 1 --timeout 2
```

The fake neighbor supports `echo`, `drop`, `silent`, `send` and `ack` modes. The host's `--count` defaults to `0`, which leaves it listening and responding without sending probes.

## Track B: reliable transfer

Sender defaults: `--count 10`, `--timeout 0.5` s, `--retries 5` (up to 6 sends per message), `--interval 0.01` s (max 100 messages/s), `--observe 2.0` s (best-effort ACK wait), `--run-id r1`. Receiver default: `--linger 3` s.

### 1. No loss

Start the routers for the upper path, then the receiver, then the sender:

```
python3 src/router.py RA --forwarding config/forwardingUpper.json
python3 src/router.py RB --forwarding config/forwardingUpper.json
python3 src/router.py RD --forwarding config/forwardingUpper.json
python3 src/receiver.py H2
python3 src/sender.py H1 --count 10
```

The sender prints `stop-and-wait: delivered 10/10, retransmissions=0, elapsed=...`. About 3 seconds after the last message, the receiver prints `receiver: delivered=10, full_sequence=True, duplicates=0` and exits.

### 2. Dropped DATA

Stop the routers first (the fake neighbor takes RA's port). The fake neighbor stands in for RA, ACKs DATA itself and drops the 3rd DATA it receives (seq 2):

```
python3 tests/fake_neighbor.py RA --mode ack --drop-number 3
python3 src/sender.py H1 --count 10
```

The fake neighbor prints `dropped DATA number 3`. The sender prints `timed out on seq=2`, `retransmit seq=2 (attempt 1)`, then `delivered 10/10, retransmissions=1`.

The fake neighbor's DATA counter persists between runs: restart it before each repeat.

### 3. Dropped final ACK

Same as the no-loss test, but start RD with `--drop-ack 10` so it drops the 10th ACK it forwards (the ACK for seq 9):

```
python3 src/router.py RD --forwarding config/forwardingUpper.json --drop-ack 10
```

The sender times out, resends seq 9, and finishes with `retransmissions=1`. The receiver re-ACKs the duplicate without delivering it again and reports `delivered=10, full_sequence=True, duplicates=1`.

### 4. Unreachable destination

Start the three upper-path routers but no receiver, then:

```
python3 src/sender.py H1 --count 10
```

The sender sends seq 0 six times, then prints `FAILED: no ACK for seq=0 after 5 retries` and `delivered 0/10, retransmissions=5` after about 3 seconds, and exits with status 1. On Windows, RD logs `neighbor reported an unreachable UDP destination: [WinError 10054] ...` and keeps running.

### 5. Best-effort comparison

Add `--mode best-effort` to the sender. It sends every message once without retransmitting and counts ACKs for `--observe` seconds after the last send.

- No loss: run with the upper-path routers and receiver as in test 1.
- With loss: restart the fake neighbor as in test 2, then run `python3 src/sender.py H1 --count 10 --mode best-effort`. Expect `acked=9/10`.

## Troubleshooting

| Problem | Fix |
|---|---|
| `WinError 10048` / address already in use | A previous process still holds the port. Stop it with Ctrl+C. |
| `ModuleNotFoundError` or config not found | Run commands from the project root. |
| Every DATA times out in the no-loss test | Start the receiver before the sender, and check that all three routers use the same forwarding file. |
| No DATA dropped in test 2 | Restart the fake neighbor. |

## Not implemented

- Configurable random loss and delay on a link (the network-conditions tool), so the random-loss baseline and the 0% / 5% Track B comparison were not run. Our comparison uses single runs with one deterministic drop.
- Saved log files: logs print to each process's terminal only.
- Wireshark captures and an unknown-destination demonstration.

## Wireshark

Capture on the loopback interface and filter to project ports:

```
udp.port >= 50001 && udp.port <= 50006
```