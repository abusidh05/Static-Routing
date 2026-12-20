<div align="center">

# 🌐 Static Routing Between Two Networks

### Inter-Network Communication with Static Routes in Cisco Packet Tracer

**Two Routers. Three Networks. One Path.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abusidh05-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abusidh05/)
[![GitHub](https://img.shields.io/badge/GitHub-abusidh05-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abusidh05)

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet_Tracer-1BA0D7?logo=cisco&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco_IOS-CLI-049FD9?logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-Static-2E7D32)
![IPv4](https://img.shields.io/badge/IPv4-Class_A_%2F8-455A64)
![Subnet Mask](https://img.shields.io/badge/Mask-255.0.0.0-6A1B9A)
![Level](https://img.shields.io/badge/Level-Beginner-F9A825)

*Networking lab project · CCNA fundamentals*

</div>

---

## 📑 Table of contents

1. [Project description](#-project-description)
2. [Features](#-features)
3. [Prerequisites](#-prerequisites)
4. [Network topology](#️-network-topology)
5. [IP addressing plan](#-ip-addressing-plan)
6. [How static routing works here](#-how-static-routing-works-here)
7. [Configuration steps](#️-configuration-steps)
8. [Verification](#-verification)
9. [Screenshots](#-screenshots)
10. [How to replicate](#-how-to-replicate)
11. [Learning outcomes](#-learning-outcomes)
12. [Author](#-author)

---

## 📖 Project description

This project demonstrates a simple **static routing** setup between two different networks using **Cisco Packet Tracer**. Two routers, **Router A** and **Router B**, are configured to enable communication between the networks connected to their respective **Fast Ethernet** and **Serial** interfaces. Static routes are configured manually so each router knows how to reach the other router's LAN.

> 🎯 **Goal:** allow traffic between `10.0.0.0/8` (Router A side) and `30.0.0.0/8` (Router B side) across the `20.0.0.0/8` serial link.

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| ⚙️ | **Basic network settings** | IP addresses assigned to Fast Ethernet and Serial interfaces |
| 🛣️ | **Static routing** | Manually configured routes for inter-network communication |
| 🧮 | **Class A subnetting** | Demonstrates the `255.0.0.0` (`/8`) subnet mask |
| 📦 | **Packet flow simulation** | Data packet flow between networks in Packet Tracer |
| ✅ | **Connectivity testing** | End-to-end verification with `ping` |

---

## 📋 Prerequisites

| Requirement | Details |
|---|---|
| 🖥️ Software | **Cisco Packet Tracer** installed on your system |
| 📚 Knowledge | Basic networking concepts — IP addressing, interfaces and routing |

---

## 🗺️ Network topology

```mermaid
flowchart LR
    N1(["🖧 Network 10.0.0.0/8"]) ---|"Fa0/0 · 10.0.0.1"| RA["🔀 Router A"]
    RA ===|"Serial · 20.0.0.1  ⟷  20.0.0.2<br/>Network 20.0.0.0/8"| RB["🔀 Router B"]
    RB ---|"Fa0/0 · 30.0.0.1"| N3(["🖧 Network 30.0.0.0/8"])
```

---

## 🧾 IP addressing plan

| Device | Interface | IP address | Subnet mask | Network |
|---|---|---|---|---|
| 🔀 Router A | `FastEthernet0/0` | `10.0.0.1` | `255.0.0.0` | `10.0.0.0/8` |
| 🔀 Router A | `Serial0/0` | `20.0.0.1` | `255.0.0.0` | `20.0.0.0/8` |
| 🔀 Router B | `Serial0/0` | `20.0.0.2` | `255.0.0.0` | `20.0.0.0/8` |
| 🔀 Router B | `FastEthernet0/0` | `30.0.0.1` | `255.0.0.0` | `30.0.0.0/8` |

### 🛣️ Static routes

| Router | Destination network | Mask | Next hop |
|---|---|---|---|
| Router A | `30.0.0.0` | `255.0.0.0` | `20.0.0.2` (Router B) |
| Router B | `10.0.0.0` | `255.0.0.0` | `20.0.0.1` (Router A) |

---

## 🧠 How static routing works here

Each router automatically knows its **directly connected** networks. A remote network must be added by hand with `ip route <network> <mask> <next-hop>`.

| Router | Directly connected (C) | Learned by static route (S) |
|---|---|---|
| Router A | `10.0.0.0/8`, `20.0.0.0/8` | `30.0.0.0/8` via `20.0.0.2` |
| Router B | `20.0.0.0/8`, `30.0.0.0/8` | `10.0.0.0/8` via `20.0.0.1` |

```mermaid
sequenceDiagram
    autonumber
    participant A as Router A
    participant B as Router B
    Note over A: ping 30.0.0.1
    A->>A: Lookup 30.0.0.1 → S 30.0.0.0/8 via 20.0.0.2
    A->>B: ICMP Echo Request over the serial link
    B->>B: 30.0.0.1 is its own Fa0/0 → reply
    B->>B: Lookup 20.0.0.1 → C 20.0.0.0/8 (serial)
    B-->>A: ICMP Echo Reply
    Note over A: !!!!! Success rate 100%
```

> 💡 Routes are needed in **both directions**. Without Router B's route back to `10.0.0.0/8`, packets from Router A's LAN would reach Router B but replies would have no path home.

---

## ⚙️ Configuration steps

### 1️⃣ Router A configuration

**a. Assign IP addresses to the interfaces**

```bash
RouterA> enable
RouterA# configure terminal
RouterA(config)# interface FastEthernet0/0
RouterA(config-if)# ip address 10.0.0.1 255.0.0.0
RouterA(config-if)# no shutdown
RouterA(config-if)# exit
RouterA(config)# interface Serial0/0
RouterA(config-if)# ip address 20.0.0.1 255.0.0.0
RouterA(config-if)# no shutdown
RouterA(config-if)# exit
```

**b. Configure a static route to Router B's network**

```bash
RouterA(config)# ip route 30.0.0.0 255.0.0.0 20.0.0.2
```

### 2️⃣ Router B configuration

**a. Assign IP addresses to the interfaces**

```bash
RouterB> enable
RouterB# configure terminal
RouterB(config)# interface FastEthernet0/0
RouterB(config-if)# ip address 30.0.0.1 255.0.0.0
RouterB(config-if)# no shutdown
RouterB(config-if)# exit
RouterB(config)# interface Serial0/0
RouterB(config-if)# ip address 20.0.0.2 255.0.0.0
RouterB(config-if)# no shutdown
RouterB(config-if)# exit
```

**b. Configure a static route to Router A's network**

```bash
RouterB(config)# ip route 10.0.0.0 255.0.0.0 20.0.0.1
```

> 📝 **Tip:** On a serial link, the router at the **DCE** end of the cable (shown with a clock icon in Packet Tracer) may also need `clock rate 64000` under its serial interface for the link to come up.

---

## ✅ Verification

### 3️⃣ Ping from Router A to Router B's Fast Ethernet interface (`30.0.0.1`)

```bash
RouterA# ping 30.0.0.1
```

### 4️⃣ Ping from Router B to Router A's Fast Ethernet interface (`10.0.0.1`)

```bash
RouterB# ping 10.0.0.1
```

### 🔍 Useful show commands

| Command | Purpose |
|---|---|
| `show ip route` | Check that the static route appears with code **S** |
| `show ip interface brief` | Confirm interfaces are **up/up** with correct IPs |
| `show running-config` | Review the full saved configuration |

---

## 📸 Screenshots

### 1. Network topology diagram

<p align="center">
  <img src="https://github.com/user-attachments/assets/e5026339-bbb6-4276-8e23-7ea78bffe642" alt="Network topology diagram" width="85%">
</p>

### 2. Router A configuration

<p align="center">
  <img src="https://github.com/user-attachments/assets/015c1b3a-fe49-44d0-a261-e14ca1e4cd84" alt="Router A configuration" width="85%">
</p>

### 3. Router B configuration

<p align="center">
  <img src="https://github.com/user-attachments/assets/163db7f2-5c87-4730-bde4-17a9b81e40aa" alt="Router B configuration" width="85%">
</p>

---

## 🔁 How to replicate

```mermaid
flowchart LR
    A([1 · Open Cisco<br/>Packet Tracer]) --> B[2 · Build the topology<br/>2 routers + serial link]
    B --> C[3 · Configure Router A<br/>IPs + static route]
    C --> D[4 · Configure Router B<br/>IPs + static route]
    D --> E([5 · Verify with ping ✅])
```

1. Open **Cisco Packet Tracer**.
2. Create the topology as shown in the diagram.
3. Configure **Router A** and **Router B** using the commands above.
4. Verify connectivity using the `ping` command.

---

## 🎓 Learning outcomes

- 🛣️ Understanding **static routing** and its configuration.
- 🔌 Familiarity with **router interface setup** in Cisco Packet Tracer.
- 🧮 Insight into **subnet masking** and route configuration for inter-network communication.
- 🔍 Reading the **routing table** and verifying connectivity with `ping`.

---

## 👨‍💻 Author

<div align="center">

**Abubakkar Sidhik I**

Cybersecurity Student · Networking Enthusiast · Security Researcher

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abusidh05-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abusidh05/)
[![GitHub](https://img.shields.io/badge/GitHub-abusidh05-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abusidh05)

</div>
