# Sprint 5 Report: Link Degradation, Stateful Reconnection, and Retrospective

**Project:** CS 457 Term Project: Networked Pente
**Author:** Bode Kaanta
**Files:** [`sprint_5_degraded_network.pcap`](sprint_5_degraded_network.pcap) (required capture) · [`docs/sprint_5/`](docs/sprint_5/) (console logs and the first capture)
**Video walkthrough:** [https://youtu.be/z8qaXJL-jPE](https://youtu.be/z8qaXJL-jPE) (unlisted YouTube; Part 1 covers the network, Part 2 the gameplay demo)

---

# Part A: Impairment and Stateful Reconnection Testing

## A1. CML link condition

The impairment was applied to the link between **R1 Gi0/3** and **bk-Server eth0** (Subnet C), so all game traffic between both clients and the server passed through it.

| Setting | First capture | Final capture |
|---|---|---|
| Latency | 150 ms | 150 ms |
| Jitter | 20 ms | 20 ms |
| Packet loss | 8% | 10% |

![CML Link Condition on the R1 Gi0/3 to bk-Server link: latency 150 ms, jitter 20 ms, loss 10%, enabled](docs/sprint_5/cml_link_condition.png)

The gauge icon on the Gi0/3 to bk-Server link marks it as conditioned. The panel shows latency 150 ms, jitter 20 ms and loss 10%, with Enable on.

## A2. Wireshark degradation analysis (`sprint_5_degraded_network.pcap`)

The capture was taken on the impaired Gi0/3 link while two clients (bk-Client1 at 192.168.10.2 and bk-Client2 at 192.168.11.2) played against the server (192.168.20.100, TCP port 5457). It holds 208 game packets.

| Wireshark filter | Matches |
|---|---|
| `tcp.analysis.retransmission` | 6 |
| `tcp.analysis.duplicate_ack` | 10 |
| `tcp.analysis.out_of_order` | 3 |
| ACK round-trip time (`tcp.analysis.ack_rtt`) | min 132 ms, median 161 ms, max 1881 ms |

### Loss, reordering, duplicate ACK and retransmission in four frames (frames 7 to 10)

Right after Client 1 connected, the server sent two messages back to back: `LOBBY_WAIT` (159 bytes, seq 1) and `SCORE_UPDATE` (135 bytes, seq 160).

| Frame | Direction | What happened |
|---|---|---|
| 7 | Server → Client 1 | `SCORE_UPDATE` (seq 160) arrives first. Wireshark marks it "Previous segment not captured" |
| 8 | Server → Client 1 | `LOBBY_WAIT` (seq 1) arrives after it: an **out-of-order** segment, reordered by the 20 ms jitter |
| 9 | Client 1 → Server | The client ACKs seq 1 again: a **duplicate ACK**, telling the server there is a gap |
| 10 | Server → Client 1 | The server **retransmits** seq 1 (159 bytes). Frame 11 then ACKs 295, covering both messages |

### Other events

- **Retransmissions:** frames 10, 45, 161, 244 and 247 resend game messages (88 to 844 bytes) that were lost on the link. Frame 16 is a retransmitted SYN: Client 2's first connection attempt (frame 13) was dropped, and TCP resent it after 1.024 s.
- **Out-of-order segments:** frames 8, 31 and 232.
- **Duplicate ACKs:** frames 9, 28, 30, 47, 49, 206, 207, 230, 245 and 262. Several carry SACK blocks (`SLE`/`SRE`) telling the sender which later bytes already arrived.
- **Delay:** game messages normally take 132 to 165 ms to be acknowledged (the configured 150 ms plus jitter). When a segment is lost, its ACK takes up to 1.9 s, the time TCP waits before retransmitting.

### Annotated screenshots

**Retransmissions** (`tcp.analysis.retransmission`): the six resent segments, and Wireshark's analysis of frame 10 (no ACK within the 343 ms RTO, so TCP resent it).

![Annotated Wireshark capture filtered on tcp.analysis.retransmission](docs/sprint_5/ws_retransmissions.png)

**Duplicate ACKs and out-of-order segments** (`tcp.analysis.duplicate_ack || tcp.analysis.out_of_order`): frame 8 arrives out of order, and frame 9 is Client 1's duplicate ACK, still asking for Seq=1 while its SACK block reports the later segment.

![Annotated Wireshark capture filtered on duplicate ACKs and out-of-order segments](docs/sprint_5/ws_dup_ack.png)

**Delays and timeouts** (`tcp.port == 5457`, time shown since the previous packet): about 0.16 s round trips on the impaired link, and Client 2's SYN timing out and being resent after 1.024 s.

![Annotated Wireshark capture showing round-trip delays and a SYN timeout](docs/sprint_5/ws_delay.png)

### Why a second capture was needed

The first capture ([`docs/sprint_5/sprint_5_degraded_network_run1.pcap`](docs/sprint_5/sprint_5_degraded_network_run1.pcap), 8% loss) showed the latency clearly but only **one** retransmission and **no** duplicate ACKs. The cause was in the trace: the server still had **Nagle's algorithm** on. Nagle holds back a small message until the previous one is acknowledged. In frames 15 to 21, the server's second update waited about 0.85 s for the ACK of the first. With only one segment in flight, a lost packet could only be recovered by a timeout. No later segment could arrive to trigger a duplicate ACK.

The server now sets `TCP_NODELAY` on each client socket (`server.py`, `configure_socket`). This is standard for real-time games, because every message should go out at once. The final capture was then taken at 10% loss. The burst of back-to-back messages in frames 7 to 10 is exactly what Nagle used to prevent.

## A3. Stateful disconnect and reconnect: console logs

During the test game, Bode (P1, bk-Client1) pressed Ctrl+C mid-game. The client closes its socket with a TCP reset (`SO_LINGER` 0), so the server sees the same thing as a crash or a network failure. Full logs: [`server_console_log.txt`](docs/sprint_5/server_console_log.txt), [`client1_console_log.txt`](docs/sprint_5/client1_console_log.txt), [`client2_console_log.txt`](docs/sprint_5/client2_console_log.txt).

**Server: the drop, state preserved, the rejoin, and the resume**

```text
06:09:25 [conn-1] INFO  P1 (conn-1 192.168.10.2:34858) connection lost: ABRUPT ConnectionResetError
06:09:25 [conn-1] INFO  FSM PLAYER_TURN -> PAUSED_RECONNECT [D2 P1 dropped, waiting 60s]
06:09:25 [conn-1] INFO  P1 (Bode) marked TEMPORARILY_DISCONNECTED. Game state preserved in memory: turn 10, 8 stones on the board, captures P1 0 / P2 1, P1 to move
06:09:25 [conn-1] INFO  Holding P1's seat for 60s; the game room is NOT deleted
06:09:38 [MainThread] INFO  Accepted conn-3 192.168.10.2:48640
06:09:39 [conn-3] INFO  P1 (Bode) RECONNECT accepted on conn-3 192.168.10.2:48640 after being disconnected for 13s; new socket attached to the saved seat
06:09:39 [conn-3] INFO  FSM PAUSED_RECONNECT -> PLAYER_TURN [D4 P1 (Bode) rejoined on conn-3 192.168.10.2:48640]
06:09:39 [conn-3] INFO  STATE_RESUME sent to both players. Nothing lost: turn 10, 8 stones on the board, captures P1 0 / P2 1, P1 to move
06:09:49 [conn-3] INFO  FSM PLAYER_TURN -> EVALUATE_MOVE [G2 P1 MOVE L13 (row 6, col 11)]
```

**Client 1 (Bode): abrupt exit, then the rejoin**

```text
^C
[INFO] Closed without forfeiting. Run the client again with the same name within 60 s to rejoin.
bk-Client1:~/CS-457-Term-Project$ python3 client.py -i server.kaanta.edu -p 5457 -a Bode
[INFO] Resolved server.kaanta.edu -> 192.168.20.100
[INFO] Connected to server.kaanta.edu (192.168.20.100) port 5457.
[INFO] Found a saved game for Bode; trying to rejoin it...
[INFO] Server accepted the RECONNECT: you are still P1 (X). Waiting for STATE_RESUME...

==============================================================
  RECONNECTED - GAME RESUMED  (STATE_RESUME)
  You rejoined after being disconnected for 13 s.
  No progress was lost.
--------------------------------------------------------------
  P1 X  Bode             captures 0/5   session points 0  <- you
  P2 O  Kyle             captures 1/5   session points 0
  Turn 10, Bode (P1) to move
==============================================================
```

**Client 2 (Kyle): the pause, then the resume**

```text
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  OPPONENT TEMPORARILY DISCONNECTED: Bode (P1) dropped off
  The server is holding the board, scores and turn order.
  Waiting up to 60 s for Bode to reconnect...
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
[PAUSED] Still waiting for Bode to reconnect: 49 s left.
[STATUS] Bode is back. The game continues.

==============================================================
  OPPONENT RECONNECTED - GAME RESUMED  (STATE_RESUME)
  Bode rejoined after being disconnected for 13 s.
  No progress was lost.
--------------------------------------------------------------
  P1 X  Bode             captures 0/5   session points 0
  P2 O  Kyle             captures 1/5   session points 0  <- you
  Turn 10, Bode (P1) to move
==============================================================
```

The board, the captures (P1 0, P2 1) and the turn (turn 10, P1 to move) are identical before and after the 13-second outage. The game then continued and ended normally: Kyle won with five in a row at 06:09:58.

**Second test (the run captured in `sprint_5_degraded_network.pcap`):** the server log from that run, [`server_console_log_capture2.txt`](docs/sprint_5/server_console_log_capture2.txt), shows the same recovery twice in one game under 10% loss. The first drop came at turn 10 (back after 11 s) and the second at turn 19 (back after 9 s). Each time, `STATE_RESUME` restored the identical board and captures, and the game ended with a five-in-a-row win.

**If the player does not return:** after 60 s the server marks them `DISCONNECTED`, tells the remaining player with `PLAYER_STATUS DISCONNECTED`, and ends the game with `GAME_OVER` (`FORFEIT`, `OPPONENT_TIMEOUT`). This path is covered by `tests/test_fsm.py` (`test_timeout_forfeits_to_remaining_player`).

**How it works:** the server keeps every game in memory in `PenteServer` (`pente/fsm.py`). A lost socket moves the FSM to `PAUSED_RECONNECT` and starts a 60 s `threading.Timer`. The seat keeps its alias and a random 16-character session token from `GAME_START`. The client saves that token to `.pente_session_<alias>.json`, so running the client again sends `RECONNECT` instead of `CONNECT`. The server checks the alias and the token (`secrets.compare_digest`), cancels the timer, binds the new socket to the old seat and broadcasts `STATE_RESUME` (Blueprint §3.12).

---

# Part B: Architectural Choices and Retrospective

## B1. Concurrency model: threads vs. selectors

The server uses **one thread per client connection** plus the main accept thread and a grace-period timer thread. All shared state (the game, the seats, the leaderboard, the connection table) is guarded by **one `threading.Lock`** (`state_lock`). Details: [`sprint_2_concurrency.md`](sprint_2_concurrency.md).

| Concern | Thread per client (chosen) | `selectors` event loop |
|---|---|---|
| Code shape | Each handler is a plain blocking `recv()` loop that reads top to bottom | One loop must track partial reads and writes for every socket |
| Resource overhead | One OS thread (about 8 MB of virtual stack) per client. Fine for 2 players and an 8-connection cap | One thread total; scales to thousands of sockets |
| Context switching | The OS switches threads; negligible at 2 to 8 connections | None between clients |
| Synchronization | Needs a lock. One coarse lock makes every FSM transition atomic, and sends happen under it so broadcasts reach both players in the same order | No locks needed: only one handler runs at a time |
| State isolation | Each thread owns its socket and frame buffer; only the shared game is locked | All state lives in one loop |
| Scalability | Limited by threads and contention on the one lock | Better for many connections |

**Why threads:** a two-player turn-based game has tiny concurrency needs, so clarity mattered more than scale. Blocking I/O with one lock was easier to reason about and to test: the FSM tests call the server's entry points from two threads at once. I also wanted hands-on experience with real thread synchronization. The cost is the lock discipline: never hold the lock while waiting in `recv()`, and only the owning thread `close()`s a socket. A server for many simultaneous games would be better as a `selectors` loop or `asyncio`.

## B2. Libraries used (Python standard library only)

| Library | Used for | Why |
|---|---|---|
| `socket` | TCP sockets, DNS lookup (`getaddrinfo`), and the options `SO_KEEPALIVE`, `TCP_KEEPIDLE`, `TCP_USER_TIMEOUT`, `TCP_NODELAY`, `SO_LINGER`, `SO_REUSEADDR` | Direct control of the transport, which the course is about |
| `threading` | One handler thread per client, `Lock`, `Event`, and the grace-period `Timer` | The concurrency model in B1 |
| `json` | Encoding and decoding every protocol message | Human-readable messages, easy to inspect in Wireshark |
| `argparse` | The `-i`, `-p`, `-a`, `-s` and `-b` command-line flags | Standard CLI parsing with help text and validation |
| `logging` | Server logs with timestamps, thread names and FSM row IDs | Shows which thread did what, so the logs can be read against the FSM spec |
| `secrets` | Session tokens and constant-time token comparison | Rejoin tokens must not be guessable |
| `queue` | Passing typed lines from the client's input thread to its main thread | Thread-safe handoff |
| `struct` | Packing the `SO_LINGER` option | Needed for the abrupt Ctrl-C reset |
| `dataclasses` | `Connection`, `Seat`, `GameState` and `PlayerRecord` | Clear state records with little boilerplate |
| `time`, `re`, `os`, `sys`, `itertools` | Timeouts, alias validation, session files, exit codes, connection IDs | Small utilities |
| `unittest` | 104 tests, including real-socket games on localhost | No third-party dependencies |

`selectors` is not used; see B1 for why.

## B3. Retrospective

### What went right

- **The protocol stayed stable.** Newline-delimited JSON with a fixed envelope (`msg_type`, `player_id`, `payload`, `timestamp`) carried through every sprint. Sprint 5 only added one message, `STATE_RESUME`.
- **Reconnect was designed in from Sprint 1** (the `RECONNECT` message, session tokens and the `PAUSED_RECONNECT` state). Sprint 5 only needed a clearer resume message and screens.
- **The FSM spec made the server testable.** Every state change logs its transition row ID (G2, D2, D4 and so on), so the logs match the spec line for line.
- **The CML network worked as designed.** One router handles DHCP, authoritative DNS and routing, and the client finds the server by name.
- **The capture caught a real performance problem.** Nagle's algorithm was adding up to 0.85 s of delay to game updates.

### What could be improved

- **Nagle should have been off from the start.** Small interactive messages need `TCP_NODELAY`. I only found this when the first degraded capture had no duplicate ACKs.
- **Getting code onto CML nodes was harder than expected.** The Alpine nodes have no Python and no internet. I temporarily wired them to a NAT external connector to install Python and clone the repo, then restored the original links. A node image with Python, or a planned management network, would have saved time.
- **One game room.** The server hosts a single game at a time. Several rooms would need per-room locks, or a move to `selectors` or `asyncio`.
- **The leaderboard is in memory only.** It resets when the server restarts. A small file or SQLite store would keep it.
- **Session tokens are stored in plain files** in the client's working folder, and the protocol has no encryption. That is fine in a lab; a real game would use TLS.
