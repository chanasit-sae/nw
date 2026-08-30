# Lab 6 — Subnetting Practice & Configuring NAT and DHCP

## Goal

Three parts:
1. See the effect of different **subnet masks** on host reachability (ping).
2. Configure and observe **Static NAT, PAT, and Dynamic NAT**.
3. Configure a router as a **DHCP server**.

## Student-ID variables

- **x** = last digit of your student ID.
- **y** = the three digits before the last, **mod 254**.
- Example: ID `63111222-6` → x = 6, y = 222.

## Subnetting reference

Subnetting borrows bits from the host part to make smaller networks. The last address in each subnet is the **broadcast** and is not usable for a host.

| Prefix | Subnet mask | Subnets | Usable hosts/subnet |
|---|---|---|---|
| /24 | 255.255.255.0 | 1 | 254 |
| /25 | 255.255.255.128 | 2 | 126 |
| /26 | 255.255.255.192 | 4 | 62 |
| /27 | 255.255.255.224 | 8 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 32 | 6 |
| /30 | 255.255.255.252 | 64 | 2 |
| /31 | 255.255.255.254 | 128 | 2* |

## NAT / DHCP theory (quick reference)

- **Static NAT** — fixed one-to-one mapping of an inside (private) address to an outside (public) address.
- **Dynamic NAT** — inside addresses are mapped from a **pool** of public addresses, first-come first-served (like DHCP but for the NAT public side).
- **PAT (Port Address Translation) / NAPT / "overload"** — many-to-one: many inside hosts share one public IP, distinguished by translated source **port**.
- **Static PAT** — one-to-one like static NAT, but also pins a specific port.
- **DHCP** — a server hands out IP addresses with a **lease time**; unrenewed leases return to the pool for reuse.

## Relevant commands

```
! ---- Static NAT ----
Router# configure terminal
Router(config)# interface <type slot/port>      ! inside interface
Router(config-if)# ip nat inside
Router(config-if)# exit
Router(config)# interface <type slot/port>      ! outside interface
Router(config-if)# ip nat outside
Router(config-if)# exit
Router(config)# ip nat inside source static <ip_inside> <ip_nat_outside>

! verify
Router# show ip nat translations

! ---- PAT (overload) ----
Router(config)# access-list 101 permit ip any any
Router(config)# ip nat inside source list 101 interface <type slot/port> overload
!   Standard ACL: 1-99 (match source ip)
!   Extended ACL: 100-199 (match src/dst ip, port, protocol)

! ---- Dynamic NAT ----
Router(config)# ip nat pool <pool_name> <ip_start> <ip_end> netmask <mask>
Router(config)# access-list 101 permit ip any any
Router(config)# ip nat inside source list 101 pool <pool_name>

! ---- DHCP ----
Router(config)# ip dhcp excluded-address <ip_start> <ip_end>
Router(config)# ip dhcp pool <pool_name>
Router(dhcp-config)# network <network_ip> <subnet_mask>
Router(dhcp-config)# default-router <gateway>
Router(dhcp-config)# lease <day> <hour> <minute>

! verify DHCP
Router# show ip dhcp binding
Router# show ip dhcp pool
```

`excluded-address` reserves IPs DHCP must NOT hand out (router interfaces, static-IP devices, broadcast e.g. `.255`).

## Part 3.1 — Subnet mask experiment

Topology: 4 PCs on one switch (PC1–PC4), no router.

Initial addressing:

| Device | IP | Subnet mask |
|---|---|---|
| PC1 | 10.x.y.100 | 255.255.255.0 |
| PC2 | 10.x.y.101 | 255.255.255.240 |
| PC3 | 10.x.y.120 | 255.255.255.0 |
| PC4 | 10.x.y.121 | 255.255.255.240 |

Steps:
1. Ping every PC to every other PC; record pass/fail in a 4×4 table and explain why.
2. Then set **all** PCs to the same mask and re-test ping, repeating for each mask:
   `255.255.255.0`, `.240`, `.128`, `.192`, `.252`, `.224`, `255.255.224.0`, `255.224.0.0`.
3. Record results (✓ / ✗) for step 1 and the `255.224.0.0` case.

## Part 3.2 — Static NAT, PAT, Dynamic NAT

Topology: **NAT inside** = Switch with PC1, PC2, PC3(Wireshark). **NAT outside** = PC4(Wireshark) on the far side of the Router.

| Device | Interface | IP | Mask | Gateway |
|---|---|---|---|---|
| PC1 | E0 | 192.x.y.2 | 255.255.255.0 | 192.x.y.1 |
| PC2 | E0 | 192.x.y.3 | 255.255.255.0 | 192.x.y.1 |
| PC3 (Wireshark) | E0 | 192.x.y.4 | 255.255.255.0 | 192.x.y.1 |
| PC4 (Wireshark) | E0 | 201.x.y.3 | 255.255.255.0 | 201.x.y.1 |
| Router | E1 (inside) | 192.x.y.1 | 255.255.255.0 | - |
| Router | E1 (outside) | 201.x.y.1 | 255.255.255.0 | - |

Steps:
1. Configure interface IPs; mark inside iface `ip nat inside`, outside iface `ip nat outside`.
2. **Static NAT:** `ip nat inside source static <ip_inside> <ip_nat_outside>`.
3. `show ip nat translations`.
4. Ping PC1 and PC2 → PC4. Capture on PC3 (source IPs) and PC4 (translated IPs) in Wireshark; record.
5. Remove static: `no ip nat inside source static <ip_inside> <ip_nat_outside>`.
6. **PAT:** `access-list 101 permit ip any any` + `ip nat inside source list 101 interface <iface> overload`. Ping PC1/PC2 → PC4, capture, record. Remove with `no ip nat inside source list 101 interface <iface> overload`.
7. **Dynamic NAT:** `ip nat pool …` + `access-list 101 permit ip any any` + `ip nat inside source list 101 pool <pool_name>`. Ping PC1/PC2 → PC4, capture, record.

## Part 3.3 — DHCP

Topology: PC1, PC2, PC3(Wireshark) on a switch → Router.

Steps:
1. Set every PC's IPv4 to **Obtain an IP address automatically** (disable NICs / unplug LAN first).
2. Configure DHCP on the router:
   ```
   Router(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
   Router(config)# ip dhcp pool LAN_POOL
   Router(dhcp-config)# network 192.168.1.0 255.255.255.0
   Router(dhcp-config)# default-router 192.168.1.1
   Router(dhcp-config)# lease 0 0 1
   Router(dhcp-config)# exit
   Router(config)# interface <type slot/port>
   Router(config-if)# ip address <ip_address> <subnet_mask>
   Router(config-if)# no shutdown
   ```
3. Put all switch ports on the same VLAN and give the switch a DHCP address:
   ```
   Switch(config)# interface range <type slot/port>
   Switch(config-if-range)# switchport mode access
   Switch(config-if-range)# switchport access vlan 1
   Switch(config-if-range)# no shutdown
   Switch(config-if-range)# exit
   Switch(config)# interface vlan 1
   Switch(config-if)# ip address dhcp
   Switch(config-if)# no shutdown
   ```
4. Re-enable each PC's NIC; watch it lease an address in Wireshark (DORA takes ~3 min for renewal here).
5. `show ip dhcp binding` and `show ip dhcp pool` on the router.
6. `ipconfig` on each PC.
7. Confirm the leased IP matches what Wireshark shows.

## Deliverables

- **Discussion:** from the Wireshark captures, describe the step-by-step operation of DHCP and NAT.
- **Question:** for Part 3.1 with mask `255.255.255.240`, give the number of subnets and, for each, the network address, broadcast address, and host range.

## GNS3 notes

- Router = **IOSv** or Dynamips (c7200/1841); switch = **IOSvL2**.
- PC3 and PC4 need real Wireshark → use a Linux/Docker node or VM, not VPCS. Capturing directly on the GNS3 link is an easy alternative.
- The lab addresses use `E0`/`E1`; on IOSv these are `GigabitEthernet0/0`, `0/1`, etc. — match `show ip interface brief`.
