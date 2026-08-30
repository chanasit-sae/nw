# VLAN Setup Guide (Cisco IOSvL2 in GNS3)

## 1. The mental model

A **VLAN** splits one physical switch into several isolated virtual switches. Ports in VLAN 10 can't talk to ports in VLAN 20 — until a **router** connects them.

Two port types:

- **Access port** — belongs to exactly one VLAN. Connect PCs here. Traffic is untagged.
- **Trunk port** — carries many VLANs between switches (or switch↔router). Traffic is tagged with **802.1Q** so the other side knows which VLAN each frame belongs to.

## 2. Create VLANs and assign access ports

```
Switch> enable
Switch# configure terminal

! create the VLANs
Switch(config)# vlan 10
Switch(config-vlan)# name SALES
Switch(config-vlan)# exit
Switch(config)# vlan 20
Switch(config-vlan)# name ENG
Switch(config-vlan)# exit

! put PC ports into VLANs
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# no shutdown
Switch(config-if)# exit

Switch(config)# interface gigabitEthernet 0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# no shutdown
Switch(config-if)# exit
```

Do a range at once:

```
Switch(config)# interface range gi0/1 - 4
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
```

At this point: PC on Gi0/1 (VLAN 10) **cannot** ping PC on Gi0/2 (VLAN 20). That's correct — they're isolated.

## 3. Trunk between two switches

If VLAN 10 spans two switches, the link between the switches must be a trunk:

```
! on BOTH switches, on the interconnect port
Switch(config)# interface gi0/24
Switch(config-if)# switchport trunk encapsulation dot1q   ! only if the IOS asks for it
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20     ! optional: limit which VLANs cross
Switch(config-if)# switchport trunk native vlan 99         ! optional: untagged VLAN
Switch(config-if)# no shutdown
```

Now VLAN 10 on switch A reaches VLAN 10 on switch B. VLANs stay isolated from each other, but span both switches.

## 4. Inter-VLAN routing (router-on-a-stick)

To let VLAN 10 talk to VLAN 20, you need a **router**. One trunk link carries both VLANs to the router, which has a **subinterface** per VLAN acting as each VLAN's gateway.

**Switch side** — make the port to the router a trunk:

```
Switch(config)# interface gi0/24
Switch(config-if)# switchport mode trunk
```

**Router side** — one subinterface per VLAN:

```
Router(config)# interface gi0/0
Router(config-if)# no shutdown          ! bring the physical port up, no IP on it
Router(config-if)# exit

Router(config)# interface gi0/0.10       ! subinterface number, convention = VLAN id
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# exit

Router(config)# interface gi0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
```

Set each PC's **default gateway** to its subinterface IP (VLAN 10 PCs → 192.168.10.1, VLAN 20 PCs → 192.168.20.1). Now they can ping across VLANs, routed by the router.

## 5. Verify

```
Switch# show vlan brief                 ! which ports are in which VLAN
Switch# show interfaces trunk           ! confirm trunk + allowed/native VLANs
Switch# show interfaces gi0/1 switchport
Router# show ip route                   ! connected subnets appear as "C"
```

## GNS3 gotchas

- Use an **IOSvL2** node for the switch — the built-in GNS3 "Ethernet switch" can't do this CLI.
- Ping across VLANs only works **after** step 4 (the router). Isolation in steps 2–3 is expected, not a bug.
- IOSvL2 ports are usually `GigabitEthernet0/0`–`0/3`; adjust interface names to what `show ip interface brief` lists.
