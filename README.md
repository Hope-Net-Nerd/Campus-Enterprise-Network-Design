# Campus Enterprise Network Design

## 📌 Project Overview
This repository contains a fully configured, multi-VLAN campus network architecture designed and validated within Cisco Packet Tracer. The topology implements a highly scalable **Collapsed Core (Hub-and-Spoke)** design, focusing on high-bandwidth trunking, automated IP allocation, and logical network segmentation.

---

## 🗺️ Network Architecture & Topology
The infrastructure consolidates access layer connectivity into a centralized distribution tier to optimize traffic flow and eliminate unmanaged daisy-chaining:

* **Core Gateway (`RTR-CORE-GWAY`):** Serves as the Layer 3 boundary, handling Inter-VLAN routing (Router-on-a-Stick) and acts as the centralized DHCP server.
* **Distribution Hub (`SW-DIST-01`):** A central Layer 2 switch managing high-capacity trunk uplinks and acting as the VTP Server for database propagation.
* **Access Switches (`SW-ACC-FLOOR1`, `SW-ACC-FLOOR2`, `SW-ACC-MGMT`):** Dedicated access tier switches isolating end-user zones and infrastructure management hardware.

### Physical & Logical Connectivity
* `SW-DIST-01 [g0/1]` ➔ `RTR-CORE-GWAY [g0/0/0]` (Main Trunk Uplink)
* `SW-DIST-01 [fa0/1-2]` ➔ `SW-ACC-FLOOR1 [fa0/1-2]` (LACP EtherChannel 1)
* `SW-DIST-01 [fa0/3-4]` ➔ `SW-ACC-FLOOR2 [fa0/3-4]` (LACP EtherChannel 2)
* `SW-DIST-01 [fa0/5-6]` ➔ `SW-ACC-MGMT [fa0/5-6]` (LACP EtherChannel 3)

---

## 📊 Network Addressing & VLAN Schema
The design utilizes Variable Length Subnet Masking (VLSM) principles to isolate distinct broadcast domains and maximize IP allocation efficiency:

| VLAN Name | VLAN-ID | Target Device | Allocation | Network Address | 1st Usable IP | Last Usable IP | Subnet Mask |
| :--- | :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| **VLAN10_NATIVE_TRANSIT** | 10 | SW-DIST-01 | 120 Hosts | 172.168.12.0 | 172.168.12.1 | 172.168.12.126 | 255.255.255.128 |
| **VLAN20_USER_ZONE_A** | 20 | SW-ACC-FLOOR1 | 100 Hosts | 172.168.12.128 | 172.168.12.129 | 172.168.12.254 | 255.255.255.128 |
| **VLAN30_USER_ZONE_B** | 30 | SW-ACC-FLOOR2 | 80 Hosts | 172.168.13.0 | 172.168.13.1 | 172.168.13.126 | 255.255.255.128 |
| **VLAN40_INFRA_MGMT** | 40 | SW-ACC-MGMT | 40 Hosts | 172.168.13.128 | 172.168.13.129 | 172.168.13.190 | 255.255.255.192 |

---

## 🛠️ Implemented Technical Features

### 1. Link Aggregation (LACP EtherChannel)
Dual physical links between the distribution hub and access switches are bundled into logical Port-Channels. This effectively doubles available inter-switch bandwidth and prevents Spanning Tree Protocol (STP) from placing redundant connections into a wasteful blocking state.

### 2. Automated IP Provisioning (DHCP)
The core gateway handles automated IP addressing via dedicated pools for each operational subnet. To preserve infrastructure integrity, the first 10 usable IP addresses of every subnet are explicitly excluded from dynamic assignment to protect static SVIs and gateway interfaces.

### 3. VTP Domain Synchronization
Configured `SW-DIST-01` as a central VTP Server under the `ENTERPRISE_LAB` domain. This forces VLAN database propagation down to the access layer clients automatically, maintaining consistency across the infrastructure.

### 4. Trunking & Security hardening
To mitigate potential VLAN hopping attacks, the default Native VLAN 1 was explicitly changed to a dedicated, non-routable transit lane (VLAN 10) across all 802.1Q trunk links. Access ports utilize Spanning-Tree PortFast to allow end-user devices to bypass standard STP listening/learning states and acquire IP allocations instantly.

---
## 🧪 Verification & Proof of Concept (DHCP Validation)

To prove the integrity of the routing logic, trunk paths, and centralized DHCP provisioning, the infrastructure can be dynamically tested by introducing a raw end-user host into any access zone.

### Step-by-Step Validation Procedure:
1. **Connect a Host:** Add a standard PC into the Packet Tracer workspace.
2. **Link to an Access Switch:** Connect the PC via a straight-through cable to an available access port on `SW-ACC-FLOOR1` (e.g., interface `Fa0/10`).
3. **⏩ Fast-Forward Time:** Immediately click the **Fast Forward Time** button (or press `Alt + D` / `Ctrl + Shift + D` in Packet Tracer) a few times. 
   * *Why?* This forces the switch port to instantly bypass the 30-second Spanning Tree Protocol (STP) listening/learning loop-prevention states, changing the link light from amber to green.
4. **Toggle DHCP:** Open the PC's IP Configuration dashboard and switch the assignment setting from *Static* to *DHCP*.

### Expected Output & Results:
Once the link transitions to an active forwarding state, the host will successfully pull an automated configuration from the **SW-ACC-FLOOR1** pool.

> 💡 **Engineering Note on PortFast:** To permanently eliminate this manual delay on production networks, edge ports facing end-user devices should have `spanning-tree portfast` enabled globally. This configuration has been included in the provided access switch scripts to ensure immediate transition to the forwarding state.

---
## 📂 Repository Contents
* `/configs`: Directory containing production-ready Cisco IOS text configurations for each independent asset.
* `network_topology.pkt`: Complete Cisco Packet Tracer lab environment file.
