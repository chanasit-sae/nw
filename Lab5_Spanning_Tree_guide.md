# Lab 5 — Implementing Spanning Tree Protocol on Cisco Switches

## Goal

Configure and observe STP on Cisco switches, then measure the effect of enabling vs. disabling STP on an FTP transfer and iperf3 throughput, capturing BPDUs and an I/O graph in Wireshark.

> **All switches operate on VLAN 9.**

## Prep before class (graded if not ready)

### 1. FileZilla Server (Windows)

1. Download from <https://filezilla-project.org/download.php?type=server>.
2. Run installer → **I Agree** → **Next** through *Server settings* (leave account username/password blank).
3. *Administration settings*: leave admin password blank → **Next** → **Install**.
4. Open the app → **Connect to Server** → **OK** (Host `127.0.0.1`, Port `14148`, no password).
5. Menu **Server → Configure**.
6. **Server listeners**: on Address `0.0.0.0`, set Protocol to **Explicit FTP over TLS and insecure plain FTP**.
7. **Rights management → Users → Add** a user; set a password → **Apply**.
8. Add a **Mount point**: Virtual path = `/`, Native path = the folder you want to share (right-click folder in Explorer → *Copy as path*). **Apply → OK**.

### 2. iperf3

1. Download from <https://iperf.fr/iperf-doc.php> → *Download iPerf binaries* → pick your OS.
2. Extract, open a terminal in the folder.
3. Run with `./iperf3.exe <command>`.

### 3. Wireshark

Know how to apply a **display filter** and open **Statistics → I/O Graphs**.

## STP theory (quick reference)

STP (IEEE **802.1d**) removes loops in a switched LAN. Election order:

1. **Root Bridge** — one per network; the switch with the lowest **Bridge ID** (`Bridge ID = Priority + MAC Address`). All its ports are Designated Ports.
2. **Root Port** — on each non-root switch, the port with the lowest **path cost** to the root (tie-break by Bridge ID). One per switch.
3. **Designated Port** — one per segment (link), lowest path cost to root (tie-break Bridge ID, then Port ID).
4. **Block Port** — every remaining port; blocked to break the loop.

**BPDU** = the frame switches exchange to carry Bridge ID, port cost, and other parameters used to build the loop-free topology.

## Relevant commands

```
! name / id a VLAN
Switch> enable
Switch# configure terminal
Switch(config)# vlan <vlan_id>
Switch(config-vlan)# name <vlan_name>

! assign access ports
Switch(config)# interface range fastethernet 0/A-B
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan <vlan_id>

! verify VLANs
Switch# show vlan
Switch# show vlan brief

! enable STP for a VLAN
Switch(config)# spanning-tree vlan <vlan_id>

! set bridge priority (lower = more likely root)
Switch(config)# spanning-tree vlan <vlan_id> priority <number>

! verify STP
Switch# show spanning-tree

! disable STP for a VLAN
Switch(config)# no spanning-tree vlan <vlan_id>

! port mirroring (for Wireshark)
Switch# monitor session <n> source interface <type slot/port> both
Switch# monitor session <n> destination interface <type slot/port>
Switch# show monitor session <n>
```

## Topology

Ring/triangle of switches: **FTP Client** and **FTP Server** each hang off a switch; **Wireshark** PC hangs off another switch. The switches are cross-connected so a physical loop exists (that's what STP resolves). Put **all switches on VLAN 9**.

## Procedure

### 4.1 Observe

Plug everything in; note whether switch link LEDs go orange, and why (STP port states: blocking/listening/learning before forwarding).

### 4.2 Set priority

1. Verify/enable STP: `spanning-tree vlan 9`, then `show spanning-tree`.
2. Identify which switch is **root** and each port's state. Draw the topology and label port states.
3. Change priority on a **non-root** switch: `spanning-tree vlan 9 priority <value>`.
4. Observe port state changes; redraw and label.

### 4.3 FTP transfer WITH STP

Transfer a file **≥ 30 MB** from server to client while capturing in Wireshark. Build an **I/O Graph**.

> Put the Wireshark PC as a **monitor (mirror) on the root-bridge switch**.

```
PC> ftp <server_ip>
FTPClient# ftp <ip_address>
FTPClient# ftp ls
FTPClient# get <filename.filetype>
```

Downloaded files land in the directory where you opened the prompt (usually `C:\Users\<username>`).

### 4.4 Repeat

Pull a cable mid-transfer to force STP to find a new path; observe.

### 4.5 FTP transfer WITHOUT STP (⚠ risk of switch hang/broadcast storm)

1. Disconnect all switch interconnects first.
2. Open Wireshark to catch BPDUs.
3. Disable STP on **every** switch: `no spanning-tree vlan 9`.
4. Reconnect the LAN exactly as before. **Do steps 4–5 quickly/together.**
5. Re-run the FTP transfer (≥ 30 MB) with Wireshark capturing; build an **I/O Graph**.
6. Record time and results from the graph.

### 4.6 iperf3 throughput

1. Open a terminal in the iperf3 folder.
2. Server: `./iperf3 -s`
3. Client: `./iperf3 -c <server_ip>`
4. Record results from both ends.
5. Repeat steps 3–4 for **9 runs total**, then average.

## Deliverables

- **Discussion:** compare STP results across the three states — priority set, STP enabled, STP disabled.
- **Final question:** from the Wireshark BPDU capture, show the captured values and all STP-related fields.

## GNS3 notes

- Use **IOSvL2** switches (the built-in GNS3 Ethernet switch can't do STP CLI or SPAN).
- FTP client/server and iperf3 need real hosts — use a Linux/Docker node or VM for the FTP-server and client ends, not VPCS.
- The lab's listings say `fastethernet 0/A-B`; on IOSvL2 your ports are likely `GigabitEthernet0/x` — adjust to what `show ip interface brief` reports.
