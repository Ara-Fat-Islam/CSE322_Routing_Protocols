<div align="center">

# Configuration of Routing Protocols

### RIP v1 · RIP v2 · OSPF · EIGRP — implemented and verified in Cisco Packet Tracer

**CSE322 — Computer Networks Lab · Experiment No: 02**

![Platform](https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Protocols](https://img.shields.io/badge/Protocols-RIPv1%20%7C%20RIPv2%20%7C%20OSPF%20%7C%20EIGRP-2E7D32?style=for-the-badge)
![Course](https://img.shields.io/badge/Course-CSE322-C62828?style=for-the-badge)
![Semester](https://img.shields.io/badge/Semester-Fall%202026-6A1B9A?style=for-the-badge)

**Daffodil International University** · Department of Computer Science and Engineering

</div>

---

## Lab Information

| | |
| :-- | :-- |
| **Experiment No** | 02 |
| **Experiment Name** | Configuration of Routing Protocols |
| **Course Code** | CSE322 |
| **Course Title** | Computer Networks Lab |
| **Date of Submission** | 30/11/2026 |

| Submitted To | Submitted By |
| :-- | :-- |
| **Name:** Jamilul Huq Jami | **Name:** Arafat Islam |
| **Designation:** Lecturer | **ID:** 242-15-388 |
| **Department:** CSE, Daffodil International University | **Section:** 67_O2 |
| | **Semester:** Fall 2026 |
| | **Department:** CSE, Daffodil International University |

---

## Table of Contents

1. [Overview](#overview)
2. [Objectives](#objectives)
3. [Network Topology](#network-topology)
4. [IP Addressing Table](#ip-addressing-table)
5. [Protocol Comparison](#protocol-comparison)
6. [Configuration Guide](#configuration-guide)
7. [PC Configuration](#pc-configuration)
8. [Verification and Testing](#verification-and-testing)
9. [Troubleshooting](#troubleshooting)
10. [How to Reproduce](#how-to-reproduce)
11. [Conclusion](#conclusion)

---

## Overview

A routing protocol lets routers share information with each other and choose the best path for forwarding data between different networks. Cisco routers are configured through the **Cisco IOS Command Line Interface (CLI)**.

This lab configures four dynamic routing protocols on the **same three-router topology** using Cisco Packet Tracer, one at a time, and verifies end-to-end connectivity between `PC1` and `PC2` for each.

| Part | Protocol | Category | Algorithm |
| :--: | :-- | :-- | :-- |
| 01 | RIP Version 1 | Distance-vector, classful | Bellman-Ford |
| 02 | RIP Version 2 | Distance-vector, classless | Bellman-Ford |
| 03 | OSPF | Link-state, classless | Dijkstra (SPF) |
| 04 | EIGRP | Advanced distance-vector, classless | DUAL |

---

## Objectives

- Configure IP addresses on router interfaces and end devices.
- Configure RIP v1, RIP v2, OSPF and EIGRP on Cisco routers.
- Understand the difference between classful and classless routing.
- Verify routing tables, protocol status and neighbor relationships.
- Test end-to-end connectivity between networks using `ping`.

---

## Network Topology

The same topology is used in all four parts: three routers (`R1`, `R2`, `R3`), two Layer 2 switches (`SW1`, `SW2`) and two PCs. Every network uses the subnet mask `255.255.255.0` (/24).

```mermaid
flowchart LR
    PC1["💻 PC1<br/>192.168.1.10<br/>GW: 192.168.1.1"] ---|"Fa0/1 - Fa0/1"| SW1["SW1"]
    SW1 ---|"Fa0/2 - G0/0 (.1)<br/>192.168.1.0/24"| R1(("R1"))
    R1 ---|"G0/1 (.1) - G0/0 (.2)<br/>192.168.2.0/24"| R2(("R2"))
    R2 ---|"G0/1 (.1) - G0/0 (.2)<br/>192.168.3.0/24"| R3(("R3"))
    R3 ---|"G0/1 (.1) - Fa0/2<br/>192.168.4.0/24"| SW2["SW2"]
    SW2 ---|"Fa0/1 - Fa0/1"| PC2["💻 PC2<br/>192.168.4.10<br/>GW: 192.168.4.1"]
```

<p align="center"><em>Figure 1: Network topology used in all four parts</em></p>

---

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
| :-- | :-- | :-- | :-- | :-- |
| R1 | Gig0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| R1 | Gig0/1 | 192.168.2.1 | 255.255.255.0 | N/A |
| R2 | Gig0/0 | 192.168.2.2 | 255.255.255.0 | N/A |
| R2 | Gig0/1 | 192.168.3.1 | 255.255.255.0 | N/A |
| R3 | Gig0/0 | 192.168.3.2 | 255.255.255.0 | N/A |
| R3 | Gig0/1 | 192.168.4.1 | 255.255.255.0 | N/A |
| PC1 | NIC | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC2 | NIC | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 |

> **Note:** Routers do not need a default gateway for dynamic routing. SW1 and SW2 are Layer 2 devices and need no configuration.

### Network Segments

| Network | Connected Devices |
| :-- | :-- |
| `192.168.1.0/24` | PC1 ↔ SW1 ↔ R1 |
| `192.168.2.0/24` | R1 ↔ R2 |
| `192.168.3.0/24` | R2 ↔ R3 |
| `192.168.4.0/24` | R3 ↔ SW2 ↔ PC2 |

---

## Protocol Comparison

| Feature | RIP v1 | RIP v2 | OSPF | EIGRP |
| :-- | :--: | :--: | :--: | :--: |
| Type | Distance-vector | Distance-vector | Link-state | Advanced distance-vector |
| Metric | Hop count | Hop count | Cost | Bandwidth + delay |
| Maximum hops | 15 | 15 | No limit | 255 (default 100) |
| Classful / Classless | Classful | Classless | Classless | Classless |
| Sends subnet mask | No | Yes | Yes | Yes |
| VLSM / CIDR support | No | Yes | Yes | Yes |
| Administrative Distance | 120 | 120 | 110 | 90 |
| Routing table code | `R` | `R` | `O` | `D` |
| Convergence | Slow | Slow | Fast | Fast |

---

## Configuration Guide

> Enter the commands in the **CLI** tab of each router in Cisco Packet Tracer. If the initial configuration dialog appears, type `n` and press Enter.
>
> Apply **one protocol at a time**. Each part removes the previous protocol before configuring the next.

### Step 0 — Base Interface Configuration

Do this **once**, before any protocol. It applies to all four parts.

<details open>
<summary><b>R1</b></summary>

```text
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
interface gigabitEthernet 0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 end
write
```

</details>

<details>
<summary><b>R2</b></summary>

```text
enable
configure terminal
hostname R2
interface gigabitEthernet 0/0
 ip address 192.168.2.2 255.255.255.0
 no shutdown
 exit
interface gigabitEthernet 0/1
 ip address 192.168.3.1 255.255.255.0
 no shutdown
 end
write
```

</details>

<details>
<summary><b>R3</b></summary>

```text
enable
configure terminal
hostname R3
interface gigabitEthernet 0/0
 ip address 192.168.3.2 255.255.255.0
 no shutdown
 exit
interface gigabitEthernet 0/1
 ip address 192.168.4.1 255.255.255.0
 no shutdown
 end
write
```

</details>

---

### Part 01 — RIP Version 1

**Objective:** Configure RIP v1 so that all networks can communicate.

**Theory:** RIP v1 is a classful distance-vector protocol. It uses hop count as its metric (maximum 15) and does **not** send the subnet mask in its updates.

<details open>
<summary><b>R1</b></summary>

```text
configure terminal
router rip
 version 1
 network 192.168.1.0
 network 192.168.2.0
 end
write
```

</details>

<details>
<summary><b>R2</b></summary>

```text
configure terminal
router rip
 version 1
 network 192.168.2.0
 network 192.168.3.0
 end
write
```

</details>

<details>
<summary><b>R3</b></summary>

```text
configure terminal
router rip
 version 1
 network 192.168.3.0
 network 192.168.4.0
 end
write
```

</details>

**Result:** RIP v1 was configured successfully. Routes were learned and the networks could communicate.

---

### Part 02 — RIP Version 2

**Objective:** Configure RIP v2 so that all networks can communicate.

**Theory:** RIP v2 is a classless distance-vector protocol. Unlike v1, it sends the subnet mask in its updates, so it supports VLSM, CIDR and route summarization.

> `no router rip` removes the previous RIP v1 configuration.
> `no auto-summary` keeps subnet details instead of summarizing to classful boundaries.

<details open>
<summary><b>R1</b></summary>

```text
configure terminal
no router rip
router rip
 version 2
 no auto-summary
 network 192.168.1.0
 network 192.168.2.0
 end
write
```

</details>

<details>
<summary><b>R2</b></summary>

```text
configure terminal
no router rip
router rip
 version 2
 no auto-summary
 network 192.168.2.0
 network 192.168.3.0
 end
write
```

</details>

<details>
<summary><b>R3</b></summary>

```text
configure terminal
no router rip
router rip
 version 2
 no auto-summary
 network 192.168.3.0
 network 192.168.4.0
 end
write
```

</details>

**Result:** RIP v2 was configured successfully. Routes were learned and the networks could communicate.

---

### Part 03 — OSPF

**Objective:** Configure OSPF so that all networks can communicate.

**Theory:** OSPF (Open Shortest Path First) is a link-state protocol. It uses **cost** as its metric and the **Dijkstra** algorithm to find the shortest path. It is classless and converges quickly.

> `1` is the OSPF process ID. `0.0.0.255` is the wildcard mask. `area 0` is the backbone area.

<details open>
<summary><b>R1</b></summary>

```text
configure terminal
no router rip
router ospf 1
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 end
write
```

</details>

<details>
<summary><b>R2</b></summary>

```text
configure terminal
no router rip
router ospf 1
 network 192.168.2.0 0.0.0.255 area 0
 network 192.168.3.0 0.0.0.255 area 0
 end
write
```

</details>

<details>
<summary><b>R3</b></summary>

```text
configure terminal
no router rip
router ospf 1
 network 192.168.3.0 0.0.0.255 area 0
 network 192.168.4.0 0.0.0.255 area 0
 end
write
```

</details>

**Result:** OSPF was configured successfully. Neighbors were formed, routes were learned and the networks could communicate.

---

### Part 04 — EIGRP

**Objective:** Configure EIGRP so that all networks can communicate.

**Theory:** EIGRP (Enhanced Interior Gateway Routing Protocol) is an advanced distance-vector protocol. It mainly uses **bandwidth and delay** as its metric and the **DUAL** algorithm to find the best path.

> `100` is the Autonomous System (AS) number. It must be **identical** on all neighboring routers.

<details open>
<summary><b>R1</b></summary>

```text
configure terminal
no router ospf 1
router eigrp 100
 no auto-summary
 network 192.168.1.0
 network 192.168.2.0
 end
write
```

</details>

<details>
<summary><b>R2</b></summary>

```text
configure terminal
no router ospf 1
router eigrp 100
 no auto-summary
 network 192.168.2.0
 network 192.168.3.0
 end
write
```

</details>

<details>
<summary><b>R3</b></summary>

```text
configure terminal
no router ospf 1
router eigrp 100
 no auto-summary
 network 192.168.3.0
 network 192.168.4.0
 end
write
```

</details>

**Result:** EIGRP was configured successfully. Neighbors were formed, routes were learned and the networks could communicate.

---

## PC Configuration

Set the following from **Desktop → IP Configuration** on each PC.

| PC | IP Address | Subnet Mask | Default Gateway |
| :-- | :-- | :-- | :-- |
| PC1 | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` |
| PC2 | `192.168.4.10` | `255.255.255.0` | `192.168.4.1` |

---

## Verification and Testing

Run these on each router after configuring a protocol:

```text
show ip route
show ip protocols
ping 192.168.4.10
```

Protocol-specific neighbor checks:

| Protocol | Command |
| :-- | :-- |
| OSPF | `show ip ospf neighbor` |
| EIGRP | `show ip eigrp neighbors` |

From **PC1**, open the Command Prompt and run:

```text
PC> ping 192.168.4.10
```

### Expected Results

| Check | Expected Result |
| :-- | :-- |
| `show ip route` | Routes to all four networks. Learned routes are marked `R` (RIP), `O` (OSPF) or `D` (EIGRP). |
| `show ip protocols` | The active protocol, its advertised networks and its neighbors are listed. |
| `show ip ospf neighbor` / `show ip eigrp neighbors` | Adjacent routers are listed as neighbors. |
| `ping 192.168.4.10` | Replies received, with 0% packet loss. |

> The first ping may show one timeout while ARP resolves. This is normal.

---

## Troubleshooting

| Problem | Likely Cause | Fix |
| :-- | :-- | :-- |
| Interface is down | `no shutdown` missing or wrong cable | Run `no shutdown` and check the cable and port |
| No routes learned | Wrong `network` statement | Match the `network` commands to the connected subnets |
| RIP routes missing | Mismatched RIP versions | Use the same `version` on all routers |
| EIGRP has no neighbors | Different AS numbers | Use the same AS number (`100`) on all routers |
| OSPF has no neighbors | Wrong wildcard mask or area | Use `0.0.0.255` and `area 0` on all routers |
| Ping fails from PC | Wrong PC gateway | Set the gateway to the connected router interface |

---

## How to Reproduce

1. Install **Cisco Packet Tracer**.
2. Build the topology in [Figure 1](#network-topology): 3 routers, 2 switches and 2 PCs.
3. Apply [Step 0](#step-0--base-interface-configuration) and configure both [PCs](#pc-configuration).
4. Configure the protocols in order: Part 01, 02, 03, 04.
5. Verify each protocol with the [verification commands](#verification-and-testing) before moving to the next.

---

## Conclusion

In this experiment, RIP Version 1, RIP Version 2, OSPF and EIGRP were configured and verified on a three-router topology in Cisco Packet Tracer. The lab covered the commands for each protocol, how they work, and how to verify them, giving practical knowledge of dynamic routing and communication between different networks.

---

<div align="center">

**Arafat Islam** · ID: 242-15-388 · Section: 67_O2 · Fall 2026
Department of CSE, Daffodil International University

<sub>CSE322 · Computer Networks Lab · Experiment 02 · Submitted 30/11/2026</sub>

</div>