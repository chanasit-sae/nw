# GNS3 Setup Guide (Lab 1)

Brief setup based on Lab 1's actual steps. GNS3 simulates real network gear by running device **IOS images**, and pairs with **Wireshark** for packet capture.

> **If using the KKU server:** connect **VPN KKU first**. The remote server already has the IOS images loaded, so you can skip the local image download (steps under "Add a router image").

## 1. Install GNS3 (use version 2.2.53)

Download only **v2.2.53** from the GitHub release page:
<https://github.com/GNS3/gns3-gui/releases/tag/v2.2.53>

- **Windows:** `GNS3-2.2.53-all-in-one.exe` (~105 MB)
- **Mac:** `GNS3-2.2.53.dmg` (~109 MB)

### Windows installer steps

1. Run the `.exe` → **Next**.
2. License → **I Agree**.
3. Choose Start Menu Folder → **Next**.
4. **Choose Components:** type = **Custom**; keep **GNS3 Desktop** + **Tools** checked (this also installs **WinPcap** and **Wireshark**).
5. Solarwinds Standard Toolset → select **No** → **Next**.
6. Finish install. (Mac: just click Next through the `.dmg` installer.)

## 2. The GNS3 window

| # | Area | Purpose |
|---|---|---|
| 1 | **Menu bar** | File / Edit / View / Control / Node / Annotate / Tools / Help |
| 2 | **Shortcut icon bar** | Common actions (open, start/stop, save) |
| 3 | **Node type panel** | Pick routers/switches/end devices to drag onto the canvas |
| 4 | **Topology graphic view** | The canvas where you build the topology |
| 5 | **Console** | CLI configuration of nodes |
| 6 | **Topology summary** | List of all nodes in the project |

## 3. Server preferences

1. **Edit → Preferences → Server.**
2. Set the **Main server** (local). If you're **not** using a remote server, you're done — skip to step 5.
3. For a remote/KKU server, open the **Remote servers** tab → **Add**.
4. Fill in **Edit server settings**:
   - **Name** — any label
   - **Protocol** — HTTP
   - **Host** — the GNS3 server IP
   - **Port** — GNS3 server port (default `3080`)
   - **Username / Password** — server credentials
5. Create a new project (File → New) and name it.

## 4. Add a router image (skip if the remote server already has it)

The course uses a **Dynamips c7200** router.

1. **Edit → Preferences → Dynamips → IOS routers → New.**
2. Server type:
   - **Run this IOS router on a remote computer** — if using the KKU/remote server (image already there).
   - **Run this IOS router on my local computer** — if local; you must supply the image file.
3. Choose the image: **c7200-adventerprisek9-mz.152-4.M5.image**.
4. Name it (e.g. `c7200`), platform **c7200**.
5. **Default RAM = 512 MiB.**
6. Network adapters: **slot 1 = PA-4T+** (serial), **slot 2 = PA-4E** (ethernet).
7. On the **Idle-PC** page, click **Idle-PC finder** and wait for it to finish (keeps CPU usage sane).
8. Done — the c7200 appears in the Routers list on the left.

## 5. Build and run a topology

1. Drag **VPCS** (PCs) and **routers/switches** from the node panel onto the canvas.
2. Click **Add a link**, click a node → pick a port → drag to the other node's port.
3. Press **Start** (green ▶) to power on all nodes. (⏸ pause, ⏹ stop.)
4. **Right-click a node → Console** to configure it.
5. **Right-click a link → Start Capture** to open Wireshark on that link.

## 6. Basic config commands

### VPCS (PCs)

```
VPCS[1]> ip <ip_address> <subnet_mask> <gateway>
! e.g.  ip 192.168.1.10 255.255.255.0 192.168.1.1
VPCS[1]> ping <ip_address>
```

### Router — modes

```
Router> enable            ! user → privileged
Router# disable           ! back to user
Router# configure terminal
```

### Router — Ethernet interface

```
Router> enable
Router# configure terminal
Router(config)# interface <type slot/port>       ! e.g. Ethernet1/0
Router(config-if)# ip address <ip> <mask>
Router(config-if)# no shutdown
```

### Router — Serial interface (DCE end sets clock)

```
Router(config)# interface <serial slot/port>
Router(config-if)# ip address <ip> <mask>
Router(config-if)# bandwidth 56
Router(config-if)# clock rate 56000
Router(config-if)# no shutdown
```

### Router — RIP routing

```
Router(config)# router rip
Router(config-router)# network <network_address>
Router(config-router)# network <network_address>
Router(config-router)# end
```

Remove any of these by prefixing `no` (e.g. `no router rip`, `no network <addr>`).

### Verify

```
Router# show interfaces
Router# show running-config
```

## Student-ID variables (used throughout the labs)

- **x** = last digit of your student ID.
- **y** = the three digits before the last, **mod 254**.
- Example: ID `63111222-6` → x = 6, y = 222.

## Lab 1 practice topologies

- **Topology 1:** Switch with PC1 (`192.x.y.2`), PC2 (`192.x.y.3`), PC3 (`194.x.y.2`), all mask `255.255.255.0`. Ping PC1→PC2 (same subnet, works) and PC1→PC3 (different subnet, needs a router — won't work). Then capture with Wireshark.
- **Topology 2:** Router **R1** between PC1 and PC2. R1: `E1/0 = 192.x.y.1`, `E1/2 = 194.x.y.1`; passwords Enable=`class`, Secret=`datacom`, Console=`Lab`, Vty=`Lab`. Configure interfaces + RIP (`network 192.x.y.0`, `network 194.x.y.0`), set PC gateways, then PC1 can ping PC2 across the router.

## Note on device models

Lab 1 (and the GNS3 course setup) uses the **c7200** Dynamips router for everything. Later lab diagrams name specific SKUs (1841, 4321, 3650, 2950), but in GNS3 you emulate them with the images your server provides — c7200/IOSv for routers, IOSvL2 for switches that need VLAN/STP features.
