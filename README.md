# 🌐 Enterprise Network Infrastructure – Core/Leaf & Data Center

> **A professional Cisco Packet Tracer project implementing a scalable, segmented, and redundant enterprise network infrastructure based on a Core/Leaf architecture.**

---

## 📌 Project Overview

This project demonstrates the design and implementation of a **modern enterprise network infrastructure** using **Cisco Packet Tracer**.

The network is designed around a **central Layer 3 Core Switch**, two redundant distribution switches (**LEAF1** and **LEAF2**), five building networks (**IDF1–IDF5**), and a dedicated **Data Center** hosting essential enterprise services.

The architecture focuses on **high availability, redundancy, scalability, network segmentation, and centralized services**.

---

## 🏗️ Network Architecture

```text
                              ┌──────────────────────┐
                              │     CORE L3 SWITCH   │
                              │   Inter-VLAN Routing │
                              │      SVI Gateway     │
                              └──────────┬───────────┘
                                         │
                        ┌────────────────┴────────────────┐
                        │                                 │
              ┌─────────▼─────────┐             ┌─────────▼─────────┐
              │      LEAF1        │             │      LEAF2        │
              │ Distribution SW   │◄───────────►│ Distribution SW   │
              └──────┬─────┬──────┘  Redundant  └──────┬─────┬──────┘
                     │     │                           │     │
        ┌────────────┘     └────────────┐  ┌───────────┘     └────────────┐
        │                               │  │                                │
   ┌────▼────┐                     ┌────▼────┐                         ┌────▼────┐
   │  IDF1   │                     │  IDF2   │        ...              │  IDF5   │
   │ VLAN 10 │                     │ VLAN 11 │                         │ VLAN 14 │
   └─────────┘                     └─────────┘                         └─────────┘

                                         │
                              ┌──────────▼──────────┐
                              │     DATA CENTER     │
                              │      VLAN 50        │
                              ├─────────────────────┤
                              │ DNS Server          │
                              │ Web Server          │
                              │ Email Server        │
                              └─────────────────────┘
```

---

## 🎯 Project Objectives

* Design a professional enterprise network architecture
* Implement logical network segmentation using VLANs
* Provide connectivity between multiple buildings
* Configure centralized **Inter-VLAN Routing**
* Ensure redundancy between distribution switches
* Implement **EtherChannel** for increased bandwidth and link redundancy
* Prevent Layer 2 loops using **Spanning Tree Protocol**
* Connect users to centralized Data Center services
* Deploy DNS, Web, and Email services
* Build a scalable infrastructure suitable for enterprise environments

---

# 🧩 Infrastructure Components

## 🟦 Core Layer

The **Core Layer 3 Switch** is responsible for:

* Inter-VLAN routing
* Default gateway services using SVI interfaces
* High-speed connectivity between the distribution layer and Data Center
* Centralized routing between enterprise departments

### Core Gateways

| VLAN    | Network         | Default Gateway |
| ------- | --------------- | --------------- |
| VLAN 10 | `10.10.10.0/24` | `10.10.10.254`  |
| VLAN 11 | `10.10.11.0/24` | `10.10.11.254`  |
| VLAN 12 | `10.10.12.0/24` | `10.10.12.254`  |
| VLAN 13 | `10.10.13.0/24` | `10.10.13.254`  |
| VLAN 14 | `10.10.14.0/24` | `10.10.14.254`  |
| VLAN 50 | `10.10.50.0/24` | `10.10.50.254`  |

---

# 🔄 Distribution Layer

The network includes two redundant distribution switches:

### 🟢 LEAF1

### 🟢 LEAF2

Their main responsibilities include:

* Aggregating connections from IDF switches
* Providing redundant Layer 2 paths
* Carrying multiple VLANs through 802.1Q trunks
* Participating in STP topology calculations
* Supporting EtherChannel links where applicable

```text
                 ┌──────────────┐
                 │    CORE L3   │
                 └──────┬───────┘
                        │
              ┌─────────┴─────────┐
              │                   │
        ┌─────▼─────┐       ┌─────▼─────┐
        │   LEAF1   │═══════│   LEAF2   │
        │           │Port-  │           │
        │           │Channel│           │
        └───────────┘       └───────────┘
```

---

# 🏢 IDF Building Network

The enterprise infrastructure contains **five IDF networks**, each assigned to a dedicated VLAN.

| IDF             | VLAN | VLAN Name  | Network         |
| --------------- | ---: | ---------- | --------------- |
| 🏢 IDF1         |   10 | IDF1-USERS | `10.10.10.0/24` |
| 🏢 IDF2         |   11 | IDF2-USERS | `10.10.11.0/24` |
| 🏢 IDF3         |   12 | IDF3-USERS | `10.10.12.0/24` |
| 🏢 IDF4         |   13 | IDF4-USERS | `10.10.13.0/24` |
| 🏢 IDF5         |   14 | IDF5-USERS | `10.10.14.0/24` |
| 🖥️ Data Center |   50 | SERVERS    | `10.10.50.0/24` |

Each IDF contains access switches and end-user devices connected through dedicated access ports.

---

# 🗂️ VLAN Segmentation

## VLAN 10 — IDF1 USERS

```text
Network:         10.10.10.0/24
Default Gateway: 10.10.10.254
Purpose:         IDF1 User Network
```

## VLAN 11 — IDF2 USERS

```text
Network:         10.10.11.0/24
Default Gateway: 10.10.11.254
Purpose:         IDF2 User Network
```

## VLAN 12 — IDF3 USERS

```text
Network:         10.10.12.0/24
Default Gateway: 10.10.12.254
Purpose:         IDF3 User Network
```

## VLAN 13 — IDF4 USERS

```text
Network:         10.10.13.0/24
Default Gateway: 10.10.13.254
Purpose:         IDF4 User Network
```

## VLAN 14 — IDF5 USERS

```text
Network:         10.10.14.0/24
Default Gateway: 10.10.14.254
Purpose:         IDF5 User Network
```

## VLAN 50 — DATA CENTER

```text
Network:         10.10.50.0/24
Default Gateway: 10.10.50.254
Purpose:         Enterprise Servers
```

---

# 🖥️ Data Center

The Data Center is centralized in **VLAN 50** and provides essential network services.

```text
                    ┌─────────────────────┐
                    │    DATA CENTER      │
                    │     VLAN 50         │
                    └──────────┬──────────┘
                               │
             ┌─────────────────┼─────────────────┐
             │                 │                 │
       ┌─────▼─────┐     ┌────▼─────┐    ┌─────▼─────┐
       │    DNS    │     │   WEB    │    │   EMAIL   │
       │10.10.50.100│    │10.10.50.101│   │10.10.50.102│
       └───────────┘     └──────────┘    └───────────┘
```

| Service         | Server IP Address | Function                   |
| --------------- | ----------------- | -------------------------- |
| 🌐 DNS Server   | `10.10.50.100`    | Domain name resolution     |
| 🖥️ Web Server  | `10.10.50.101`    | HTTP / HTTPS services      |
| 📧 Email Server | `10.10.50.102`    | SMTP / POP3 email services |

---

# 🔗 Trunking

**IEEE 802.1Q trunk links** are used between:

* Core Switch ↔ LEAF1
* Core Switch ↔ LEAF2
* LEAF1 ↔ LEAF2
* LEAF switches ↔ IDF switches
* Distribution switches ↔ Data Center infrastructure

Trunk links allow multiple VLANs to travel across a single physical connection.

### Allowed VLANs

```text
10,11,12,13,14,50
```

---

# ⚡ EtherChannel

EtherChannel is implemented to combine multiple physical links into a single logical interface.

### Benefits

* Increased bandwidth
* Link redundancy
* Load balancing
* Reduced STP blocking
* Improved network availability

```text
Interface Fa0/1 ───┐
                   │
Interface Fa0/2 ───┼──── Port-Channel ──── Network Link
                   │
Interface Fa0/3 ───┘
```

The logical Port-Channel is configured as an **802.1Q trunk** to transport the required VLANs.

---

# 🔁 Spanning Tree Protocol

STP is implemented to prevent Layer 2 switching loops caused by redundant network links.

### STP Functions

* Prevents broadcast storms
* Eliminates switching loops
* Controls redundant paths
* Automatically blocks unnecessary links
* Recalculates the topology after link failures

The network uses redundant connections between the distribution and access layers while STP maintains a stable Layer 2 topology.

---

# 🚀 PortFast

PortFast is configured on access ports connected directly to end devices.

### Benefits

* Faster transition to forwarding state
* Reduces device connection time
* Avoids unnecessary STP delays for PCs and servers

> ⚠️ PortFast should only be configured on ports connected to end devices and not on switch-to-switch trunk links.

---

# 🌐 Inter-VLAN Routing

Inter-VLAN communication is performed by the **Layer 3 Core Switch** using Switch Virtual Interfaces (SVIs).

### Example

```text
interface vlan 10
 ip address 10.10.10.254 255.255.255.0
 no shutdown

interface vlan 11
 ip address 10.10.11.254 255.255.255.0
 no shutdown

interface vlan 12
 ip address 10.10.12.254 255.255.255.0
 no shutdown

interface vlan 13
 ip address 10.10.13.254 255.255.255.0
 no shutdown

interface vlan 14
 ip address 10.10.14.254 255.255.255.0
 no shutdown

interface vlan 50
 ip address 10.10.50.254 255.255.255.0
 no shutdown
```

Routing is enabled using:

```text
ip routing
```

---

# 🛠️ Technologies Implemented

| Technology          | Implementation                  |
| ------------------- | ------------------------------- |
| Cisco Packet Tracer | Network simulation platform     |
| VLAN                | Network segmentation            |
| SVI                 | Layer 3 VLAN gateways           |
| Inter-VLAN Routing  | Communication between VLANs     |
| 802.1Q Trunking     | Multi-VLAN transport            |
| STP                 | Layer 2 loop prevention         |
| EtherChannel        | Link aggregation and redundancy |
| PortFast            | Faster end-device connectivity  |
| DNS                 | Name resolution                 |
| HTTP                | Web service                     |
| HTTPS               | Secure web service              |
| SMTP                | Email sending                   |
| POP3                | Email retrieval                 |

---

# 🔐 Design Principles

This infrastructure follows key enterprise network design principles:

### 🛡️ Segmentation

Each building or department is separated into an independent VLAN.

### 🔄 Redundancy

Dual distribution switches and redundant links improve network availability.

### ⚡ Performance

EtherChannel aggregates multiple physical links to increase available bandwidth.

### 📈 Scalability

Additional IDFs, VLANs, servers, and users can be added without redesigning the entire infrastructure.

### 🧱 Centralization

The Data Center centralizes enterprise services such as DNS, Web, and Email.

---

# 🧪 Validation & Testing

The following tests should be performed after deployment:

```text
✓ Verify VLAN creation
✓ Verify access port assignments
✓ Verify trunk interfaces
✓ Verify allowed VLANs
✓ Verify EtherChannel status
✓ Verify STP topology
✓ Verify SVI interfaces
✓ Verify Inter-VLAN connectivity
✓ Ping default gateways
✓ Ping between authorized VLANs
✓ Test DNS resolution
✓ Access the Web Server using HTTP
✓ Access the Web Server using HTTPS
✓ Test SMTP email sending
✓ Test POP3 email reception
```

### Useful Verification Commands

```text
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree
show spanning-tree summary
show ip interface brief
show running-config
show cdp neighbors
```

---

# 📊 Network Summary

```text
                    ENTERPRISE NETWORK
                           │
                 ┌─────────▼─────────┐
                 │   CORE L3 SWITCH  │
                 │  Routing + SVIs   │
                 └─────────┬─────────┘
                           │
              ┌────────────┴────────────┐
              │                         │
       ┌──────▼──────┐           ┌──────▼──────┐
       │    LEAF1    │═══════════│    LEAF2    │
       │ Distribution│ EtherChannel Distribution│
       └──────┬──────┘           └──────┬──────┘
              │                         │
      ┌───────┼────────┐       ┌────────┼────────┐
      │       │        │       │        │        │
     IDF1    IDF2     IDF3    IDF4     IDF5     DC
   VLAN10  VLAN11   VLAN12  VLAN13   VLAN14   VLAN50
                                                    │
                                  ┌─────────────────┼─────────────────┐
                                  │                 │                 │
                                 DNS               WEB              EMAIL
```

---

# 🎓 Skills Demonstrated

This project demonstrates practical knowledge in:

* Enterprise Network Design
* Cisco Switching
* VLAN Segmentation
* Layer 2 Networking
* Layer 3 Switching
* Inter-VLAN Routing
* Network Redundancy
* EtherChannel Configuration
* Spanning Tree Protocol
* Trunk Configuration
* Data Center Networking
* DNS Administration
* Web Services
* Email Services
* Cisco Packet Tracer

---

## 👨‍💻 Author

**Nasser Souidi**

**Network & Telecommunications Engineer | Cisco Networking | Enterprise Infrastructure**

📌 **Project:** Enterprise Network Infrastructure – Core/Leaf & Data Center
🛠️ **Platform:** Cisco Packet Tracer
🏗️ **Architecture:** Core / Leaf / IDF / Data Center
🔗 **Repository:** Enterprise Network Data Center

---

> **This project demonstrates the design of a scalable and redundant enterprise network infrastructure, combining Layer 2 and Layer 3 technologies with centralized Data Center services.**
