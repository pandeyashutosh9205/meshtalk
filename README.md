# MeshTalk

A serverless peer-to-peer chat for a local network, built for the Computer Networks course
(Jaypee Institute of Information Technology, Noida, course code 24B15CS313).

Every laptop runs the same program. Peers find each other automatically with UDP broadcast,
send messages directly over TCP, and confirm delivery with acknowledgements. There is no
server, no account and no IP address to type. It uses only the Python standard library.

> **Status: working prototype.** It is tested with several windows on one Windows laptop.
> Testing on two physical laptops found a one-way discovery problem that is **not solved yet**
> (see [Known issues](#known-issues)). Messages are **not encrypted**. Use it on networks you trust.

## Contents

1. [Features](#features)
2. [Requirements](#requirements)
3. [Setup and run](#setup-and-run)
4. [Project structure](#project-structure)
5. [Architecture](#architecture)
6. [Protocol and message schema](#protocol-and-message-schema)
7. [Design decisions](#design-decisions)
8. [Testing](#testing)
9. [Known issues](#known-issues)
10. [Bugs we hit and what caused them](#bugs-we-hit-and-what-caused-them)
11. [What we learned](#what-we-learned)
12. [Limitations and future work](#limitations-and-future-work)
13. [Team](#team)

## Features

| Feature | What it does | Verified |
|---|---|---|
| Automatic discovery | Peers announce themselves with a UDP broadcast every 3 s; no server, no manual IP | Yes (one machine) |
| Live peer list | Peers appear when they join and disappear 10 s after they go silent | Yes |
| Direct chat | One-to-one messages over TCP with a sender identifier | Yes |
| Message framing | 4-byte length prefix, so messages are never cut or merged | Yes |
| Size guard | Frames larger than 1,000,000 bytes are rejected | Yes |
| Delivery states | Sending, one tick (sent), two ticks (delivered via ACK), red "Not delivered" | Yes |
| Everyone channel | One message sent to every online peer | Yes |
| Groups | Named groups with a chosen member list; only members can post | Yes |
| Conversations and unread counters | One chat view per peer or group, unread count in the sidebar | Yes |
| Typing indicator | "Name is typing..." above the send box | Implemented, test result not recorded |
| Notification sound | Beep for messages in a chat you are not looking at; can be switched off | Implemented, test result not recorded |

"Verified" means it was tested with several windows on one laptop, not across devices.

## Requirements

- Python 3.11 or newer (developed and tested with 3.11.9) with Tkinter.
  Check with `python -c "import tkinter; print(tkinter.TkVersion)"`, which should print `8.6`.
- Windows. The code is written to be portable, but it was only tested on Windows
  (see [Design decisions](#design-decisions) for one Windows-specific detail).
- No `pip install` is needed: only standard-library modules are used.
- All peers must be on the **same network and subnet**, and the network must allow
  device-to-device traffic (many public and campus Wi-Fi networks do not).

## Setup and run

```powershell
git clone https://github.com/pandeyashutosh9205/meshtalk
cd meshtalk
```

Optional but recommended: create a virtual environment.

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

If PowerShell refuses to run the activation script with a message about scripts being disabled,
run `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` once and try again.

Start a peer **from the folder that contains `meshtalk_app`**:

```powershell
python -m meshtalk_app.app.gui
```

- Use the `-m` form. Running `python meshtalk_app\app\gui.py` fails, because the code imports
  other parts of the package.
- When Windows Firewall asks whether to allow Python, click **Allow** (tick Private and, if you
  are on a public network, Public too). If you dismiss the prompt, incoming traffic is dropped
  silently and other peers will not see you.
- To try it on one machine, open another terminal and run the same command again. Every process
  is a separate peer with its own ID and TCP port. All of them show the same host name, so tell
  them apart by the 8-character ID.

## Project structure

```
meshtalk/
|-- meshtalk_app/
|   |-- __init__.py
|   |-- network/
|   |   |-- __init__.py
|   |   |-- discovery.py   # discovery, TCP server, framing, ACKs, groups, typing hints
|   |   `-- events.py      # thread-safe event queue shared with the GUI
|   `-- app/
|       |-- __init__.py
|       `-- gui.py         # Tkinter interface
|-- .gitignore
`-- README.md
```

## Architecture

```
+--------------------------------------------------------------+
|  GUI (Tkinter, main thread)                                  |
|  peer list | conversations | send box | typing label | sound |
+--------------------------------------------------------------+
        ^ events, polled every 100 ms           | user actions
+--------------------------------+              v
|  Event queue (queue.Queue)     |   +----------------------+
+--------------------------------+   |  Sender threads      |
        ^        ^        ^          +----------------------+
+-----------+ +-----------+ +----------------------+
| UDP       | | UDP       | | TCP accept loop      |
| announcer | | listener  | | + 1 thread per       |
| (3 s)     | | port 50000| |   connection         |
+-----------+ +-----------+ +----------------------+
        |  shared state: peer table, group table (each with a lock)
        v
   socket API -> OS TCP/IP stack -> local network
```

- Every peer is both server and client. There is no special server program.
- Network threads never touch the GUI. They put small event records on a queue, and the GUI
  reads the queue every 100 ms. Tkinter widgets must only be used from the main thread.
- The peer table and group table are shared between threads, so each has a lock. A lock is held
  only to copy or update a table. Network calls are made on a copy, outside the lock, so a slow
  peer cannot freeze the listener.

### Sending a message with acknowledgement

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: TCP connect (three-way handshake)
    S->>R: frame = 4-byte length + JSON envelope
    Note over S: first tick (sent)
    Note over R: validate frame, dispatch by type, show message
    R-->>S: ACK frame (same msg_id) on the same connection
    Note over S: second tick (delivered)
    S->>R: close connection
```

If no matching ACK arrives within 2 s the message stays at one tick. If the connection is
refused or times out, the message is shown as not delivered.

## Protocol and message schema

### Peer discovery (UDP broadcast)

Sent to `255.255.255.255:50000` every 3 seconds, about 80 bytes:

```json
{"type": "HELLO", "id": "741521bb", "name": "AshutoshPandey", "tcp_port": 53161}
```

A peer records the **source IP of the datagram** together with `id`, `name` and `tcp_port`.
It ignores datagrams that carry its own `id`, because a broadcast is also delivered to the sender.
A peer that has not been heard from for 10 s is removed.

### Frame format (TCP)

Every TCP message is one frame:

```
+--------------------+----------------------------------+
| length L (4 bytes, | JSON envelope (L bytes, UTF-8)   |
| big-endian)        |                                  |
+--------------------+----------------------------------+
```

The receiver reads exactly 4 bytes, decodes `L`, rejects the frame if `L > 1,000,000`, then reads
exactly `L` bytes. A body that is not valid JSON, or is valid JSON but not an object, closes the
connection.

### Envelope and message types

Example (`CHAT`, 120-byte body, 124 bytes on the wire):

```json
{"type": "CHAT", "from": "304ed0a2", "from_name": "AshutoshPandey",
 "msg_id": "9f2c1a7e", "text": "hello with envelope"}
```

| `type` | Extra fields | Purpose | ACK sent |
|---|---|---|---|
| `HELLO` (UDP) | `id`, `name`, `tcp_port` | Announce a peer | No |
| `CHAT` | `text` | Direct message | Yes |
| `GROUP` | `text` | Message to the Everyone channel | Yes |
| `GROUP_CREATE` | `group_id`, `group_name`, `members` | Invite to a group (creator listed first) | Yes |
| `GROUP_MSG` | `group_id`, `text` | Message to a group | Yes |
| `TYPING` | `scope` (`direct`, `everyone`, `group`), `group_id` | "Is typing" hint, fire-and-forget | No |
| `ACK` | `msg_id` | Confirms a message was accepted (61 bytes on the wire) | n/a |

Rules applied by the receiver:

- A group invite is accepted only if the receiver and the creator are both in `members`, the name
  is at most 40 characters, there are at most 50 members, and the group is not already known
  (the first invite wins).
- A group message is accepted only if the group is known and the sender is a member.
- `ACK` is sent only for messages that were accepted and carry a `msg_id`.

### Constants

| Name | Value | Meaning |
|---|---|---|
| `BROADCAST_PORT` | 50000 | UDP discovery port |
| `ANNOUNCE_INTERVAL` | 3 s | Time between HELLO broadcasts |
| `PEER_TIMEOUT` | 10 s | Silence after which a peer is removed |
| `MAX_FRAME` | 1,000,000 bytes | Largest accepted frame |
| TCP connect timeout | 3 s | Give up connecting to a peer |
| `ACK_TIMEOUT` | 2 s | Wait for the acknowledgement |
| `TYPING_EVERY` / `TYPING_TTL` | 2 s / 4 s | Typing hint rate and lifetime |
| `POLL_MS` | 100 ms | How often the GUI reads the event queue |

### Internal events (network threads to GUI)

`peer_joined`, `peer_left`, `chat`, `group_chat`, `group_msg`, `typing`, `out_start`,
`out_reach`, `out_ack`, `out_fail`, `out_done`, `group_created`, `log`.

## Design decisions

- **UDP for discovery, TCP for messages.** Only UDP can broadcast to addresses you do not know yet.
  A lost HELLO does not matter because it is repeated every 3 s. Messages need reliable, ordered
  delivery, which TCP provides.
- **Length-prefix framing.** TCP is a byte stream, so one `recv()` can return half a message or two
  messages. A length prefix works for any content and needs no escaping.
- **A frame size limit.** Without it, a bogus length field makes the receiver wait for gigabytes.
- **The ACK travels on the same connection as the message.** The receiver does not need the sender's
  listening port, and a third party cannot forge an ACK without taking over that connection.
  An ACK means the receiving *application* accepted the message. It is not a read receipt.
- **Peer timeout of 10 s with a 3 s announcement interval.** A peer can lose two announcements in a
  row without being wrongly removed.
- **Port 0 for the TCP server.** The OS picks a free port, so many peers can run on one machine.
  The port is announced in HELLO.
- **`SO_REUSEADDR` on the UDP listener.** On Windows this lets several processes on one machine bind
  port 50000 and all receive the same broadcast. Linux and macOS treat the option differently, so
  this behaviour is specific to the tested platform.
- **Event queue between network threads and GUI.** Keeps the window responsive and avoids touching
  widgets from the wrong thread.
- **Monotonic clock for time-outs,** so changes of the system clock cannot affect peer expiry.

## Testing

Everything was tested by running two or three instances on one laptop, each started from its own
terminal. Test outputs and screenshots are in the project report.

Verified:

- Two peers discover each other and list each other's IP and TCP port.
- A peer never lists itself.
- A peer that stops announcing is removed after about 10 s.
- Direct messages arrive with the sender's ID.
- Bytes that are not a valid frame are rejected (`hello` is read as a length of 1,751,477,356 bytes).
- Sending to an unknown peer, and to a peer that has closed, is reported to the user.
- Conversations stay separate, unread counters work, groups reach only their members.
- Delivery ticks show sent, delivered, partial and failed cases.

**Not verified:** the typing indicator and the notification sound (no recorded test result), and
anything involving two separate machines.

## Known issues

1. **One-way discovery between two laptops (open).** In the first test on two devices, the friend's
   laptop listed all peers including ours, but ours did not list his. His direct message did reach
   us (we heard the notification sound), so incoming TCP works, and the problem is only in UDP
   discovery in one direction. Our hypotheses, not yet confirmed:
   - his laptop sends the broadcast through the wrong network adapter (a VPN or a virtual adapter
     from VirtualBox, WSL or Hyper-V can be chosen for `255.255.255.255`), or
   - our laptop drops his incoming UDP packets (firewall rule or hotspot behaviour).

   A small test script that listens on UDP 50000 on one laptop while the other sends a broadcast,
   once normally and once bound to the Wi-Fi interface address, tells these apart.
2. **A message from an undiscovered peer has no row to open.** The sidebar is built from the peer
   table, so a message that arrives before discovery plays the sound but cannot be opened. This was
   seen during the same test.
3. **Peer IDs change on every start.** A restarted peer appears as a new contact, and conversations
   and groups are kept only in memory.
4. **Everyone and group messages are sent to peers one after another,** so they get slower as the
   number of peers grows, and a peer that accepts a connection but never answers delays the sender
   by up to the ACK timeout.

### If peers do not see each other

- Both devices must be on the **same Wi-Fi** or hotspot. Compare the first three numbers of the IPv4
  address in `ipconfig` on both.
- Click **Allow** on the Windows Firewall prompt. A dismissed prompt creates a block rule. Check
  with `Get-NetFirewallRule -Direction Inbound` in PowerShell.
- Some campus and public Wi-Fi networks block device-to-device traffic. A phone hotspot usually works.
- If the UDP listener test shows his packets arriving, the problem is inside MeshTalk and not the
  network. Check that both laptops run the same version of the code (`git log --oneline -3`).

## Bugs we hit and what caused them

| Symptom | Cause | Fix |
|---|---|---|
| `Activate.ps1` refused to run: "running scripts is disabled" | PowerShell's execution policy blocks `.ps1` files; VS Code had only relaxed it for one session | `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` |
| `(venv)` disappeared from the prompt | A new terminal was running system Python, because activation does not carry over | Activate again in every new terminal and check `sys.executable` |
| Output showed old behaviour after an "edit" | The edits were not in the saved file, so the old code ran | Check the file with `findstr` before running |
| Peers were never recorded; table stayed empty | The line that records a peer was indented under the "own broadcast" branch, after `continue`, so it could never run. Python gave no error | Move the line out of the branch |
| Every broadcast was seen twice | A broadcast is also delivered to its sender, and peers had no way to tell themselves apart | Random 8-character peer ID in HELLO; ignore our own ID |
| `send <B's id>` reported an unknown peer | The placeholder was typed literally instead of a real ID | Read the error text: it echoed the placeholder |
| Messages could be cut or merged | TCP is a byte stream, so one `recv()` is not one message | Length-prefix framing and `recv_exact` |
| A tiny packet could stall a receiver | No limit on the announced length | `MAX_FRAME` check |
| The chat showed messages as sent when they had failed | The chat line was written before the result was known; the error showed only in the status bar | Network threads emit result events; the GUI updates the message; ACKs added |
| `WinError 10061` when sending | Connection refused: the machine answered but nothing was listening because the peer's window was closed | Reported to the user as "Not delivered". (A timeout would mean the machine itself did not answer.) |
| Selected peer was forgotten while typing | A Tkinter `Listbox` gives up its selection when another widget gets focus | `exportselection=False`; the open conversation is stored separately |
| Possible crash on unusual JSON | Valid JSON that is not an object, or a `group_id` that is not text, raised an exception in a handler thread | Type checks before use |
| `ModuleNotFoundError: meshtalk_app` | Running the file by path puts its folder on the search path instead of the project root | Run with `python -m meshtalk_app.app.gui` from the project root |
| Friend's laptop discovers us but we do not discover him | Not solved yet, see [Known issues](#known-issues) | |

Two more facts worth knowing: the laptop's IP address changed between sessions (different Wi-Fi
networks and a phone hotspot), and the host name is the same for every window on one laptop, so
peers must be told apart by ID.

## What we learned

- **Test on real devices early.** Everything passed on one laptop, because traffic between programs
  on the same machine never goes through the firewall or a real network adapter. The first
  two-laptop test found a problem within minutes.
- **TCP does not preserve message boundaries.** Framing is the application's job.
- **Never trust data from the network.** Check lengths, types and membership before using a value,
  and drop bad input instead of crashing.
- **A silent bug is the worst kind.** The misplaced indentation produced no error at all, only an
  empty list. Verify what is really in the file and what the program really does.
- **A connection that succeeds does not mean the message was handled.** That is why we added ACKs,
  and why the delivery state shows what we actually know.
- **Shared data needs locks, and locks should be short.** Make a copy under the lock and do slow work
  outside it.
- **GUI code and network code must be separated.** An event queue between them kept the window
  responsive and made each side easy to test.
- **Read the error message literally.** `10061` (refused) and a timeout mean different things.

## Limitations and future work

Current limitations:

- No encryption: messages are readable JSON on the wire.
- No authentication: names and IDs can be forged, so group membership checks only protect against
  accidents.
- No relaying: a peer outside the sender's subnet cannot be reached. Everyone is a fan-out, not a
  multi-hop mesh.
- Discovery uses limited broadcast, which routers do not forward.
- State is kept in memory only.

Planned next steps:

- Diffie-Hellman key exchange and AES for message encryption; RSA signatures to authenticate peers.
- Multi-hop relay with a time-to-live and duplicate suppression by `msg_id`.
- Fix the one-way discovery problem, for example by broadcasting on every local interface.
- A stable stored identity, so history and groups survive restarts.
- Wireshark analysis of the protocol (plaintext before encryption, ciphertext after) and an NS2
  simulation of larger topologies for throughput, delay and loss.
- Parallel sending to many peers, and file transfer.

## Team

| Name | Enrolment No. | Role |
|---|---|---|
| Ashutosh Pandey | 2401030284 | XXXXXX |
| XXXXXX | XXXXXX | XXXXXX |
| XXXXXX | XXXXXX | XXXXXX |

Course: Computer Networks (24B15CS313), B.Tech. CSE/IT, Third Year, 5th Semester,
Jaypee Institute of Information Technology, Noida.
