# What You Need to Know to Do These Labs in GNS3

## First: not all 6 labs are GNS3 labs

- **Lab 1** — GNS3 install/intro itself.
- **Labs 2, 4, 5, 6** — Cisco IOS labs → **do these in GNS3**.
- **Lab 3 (Mininet)** — **NOT GNS3.** It needs an Ubuntu 18.04 VM (VMware) running Mininet + `tc`/`netem` + `iperf3`. Do it separately; GNS3 won't help here.

## Cisco device images you must obtain

GNS3 doesn't ship IOS images — you supply them. The labs reference these models:

| Lab uses | Model | How to run in GNS3 |
|---|---|---|
| Router LAB-A | Cisco **1841** | Dynamips (needs the 1841 IOS `.bin`) |
| Router LAB-B | Cisco **4321** (ISR) | IOSv or real 4300 image via QEMU |
| Switch | **3650** | Cisco **IOSvL2** (QEMU appliance) |
| Switch | **2950** | Dynamips **EtherSwitch router** or IOSvL2 |

Practical GNS3 substitutions (the labs don't truly need those exact SKUs):

- **Routers** → use **IOSv** (`vios-adventerprise`) or **c7200** Dynamips. Both do RIP, NAT, DHCP, subinterfaces (router-on-a-stick).
- **Switches** → use **IOSvL2** (`vios_l2`). Standard GNS3 switch supporting VLANs, VTP, trunking, STP, and SPAN/port-mirroring. The built-in GNS3 "Ethernet switch" will **NOT** work for Labs 4/5 (no CLI, no STP config, no VLAN trunking).

> **Serial link (Lab 2):** LAB-A↔LAB-B is a serial WAN link (S0/1/0↔S0/1/1) with `bandwidth 56` and `clock rate 56000` on the DCE end. IOSv routers need a **serial NIM/WIC** in the GNS3 template, or you emulate it. Dynamips c7200/1841 support serial modules more cleanly.

## PC/host nodes

- Use **VPCS** for simple PCs (ping/IP testing) — enough for Labs 2, 4, 6.
- Where labs say "PC + Wireshark" or need FTP (Lab 5), use a **Docker/host node or a small Linux VM** so you can run Wireshark, FileZilla FTP server, and iperf3.

## Wireshark / packet capture

- GNS3 lets you **right-click any link → Start capture** (opens Wireshark directly). Use this for Labs 2, 5, 6.
- **Port mirroring (Lab 2):** on the 3650 switch —
  ```
  monitor session 1 source interface Gi1/0/1, Gi1/0/3 both
  monitor session 1 destination interface Gi1/0/13
  ```
  Requires IOSvL2 (built-in switch can't do SPAN).

## The student-ID IP variable scheme (Lab 2 + IP addressing throughout)

- **x** = last digit of your student ID.
- **y** = the three digits *before* the last digit, **mod 254**.
- Example: ID `63111222-6` → x=6, y=222 (222 mod 254 = 222).
- Plug x/y into the lab's IP tables before configuring, so you don't misaddress interfaces.

## Passwords used across labs (Lab 2 baseline)

- Enable password: **Class**
- Enable secret: **Datacom**
- Console line: **Lab**
- VTY (telnet): **Lab**

## IOS features/commands each lab exercises

### Lab 2 — Basic Switch & Router
- Interface IP + `no shutdown`; serial `bandwidth 56`, `clock rate 56000` on DCE.
- **RIP:** `router rip` / `network …`.
- Hostnames, passwords (above), `show ip route`, `show running-config`.
- Port mirroring + Wireshark.

### Lab 4 — VLANs
- Access vs trunk ports: `switchport mode access/trunk`, `switchport access vlan`.
- **802.1Q** trunking, native VLAN, `switchport trunk allowed vlan`.
- **VTP** server/client.
- **Router-on-a-stick:** subinterfaces `encapsulation dot1Q <vlan>`.
- Final requirement is **explicitly GNS3-tested:** 1 switch with **>3 VLANs** showing tagged vs untagged comms, plus a router serving **>3 VLANs**.

### Lab 5 — Spanning Tree
- All switches on **VLAN 9**.
- `spanning-tree vlan 9`, `spanning-tree vlan 9 priority <n>`, `no spanning-tree vlan 9`, `show spanning-tree`.
- Root bridge / bridge ID / priority manipulation.
- **FileZilla FTP server** transfer of a **≥30 MB** file, with and without STP; `iperf3` throughput; capture **BPDUs** and build a Wireshark **I/O graph**.

### Lab 6 — IP / DHCP / NAT
- Subnetting (/24–/31, masks, host counts).
- **NAT:** `ip nat inside` / `ip nat outside` on interfaces.
  - Static: `ip nat inside source static <in> <out>`
  - Dynamic: `ip nat pool …` + `access-list 101 permit ip any any` + `ip nat inside source list 101 pool …`
  - **PAT/overload:** `ip nat inside source list 101 interface <if> overload`
- **DHCP:** `ip dhcp pool`, `ip dhcp excluded-address`, `network`, `default-router`, `lease`.
- Topology: router between NAT-inside (switch + PC1/PC2/PC3-Wireshark) and NAT-outside (PC4-Wireshark).

## Suggested GNS3 setup checklist

1. Install GNS3 + the **GNS3 VM** (needed for QEMU IOSvL2/IOSv appliances).
2. Import IOS images: **IOSv** (router) and **IOSvL2** (switch). Add a **serial-capable** router (Dynamips 1841/c7200) for Lab 2's WAN link.
3. Add **VPCS** for PCs; add a **Linux/Docker** node where Wireshark/FTP/iperf3 are required.
4. Compute your **x** and **y** from your student ID.
5. Do Labs 2, 4, 5, 6 in GNS3. Do **Lab 3 in a separate Ubuntu 18.04 Mininet VM**.

---

> Note: Labs 2–6 were read in full. Lab 1's rendered pages did not come through during reading (only text extraction), so its exact GNS3 install steps/screenshots are not captured here.
