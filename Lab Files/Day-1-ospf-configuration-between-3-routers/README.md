# Day 01: OSPF Configuration Between 3 Routers

## 📌 Project Description

In this lab, I configured **OSPF (Open Shortest Path First)** dynamic routing between three Cisco routers using Cisco Packet Tracer.

The main purpose of this project is to understand how OSPF works and how multiple routers exchange routing information dynamically.

Three routers are connected through separate network links, and each router has its own LAN network. By configuring OSPF in Area 0, the routers can learn routes to remote networks automatically.

This lab demonstrates the basic implementation of dynamic routing in a multi-router network environment.

## 🎯 Project Objectives

- Configure IP addresses on router interfaces.
- Enable OSPF routing on three routers.
- Configure OSPF Area 0.
- Establish OSPF neighbor relationships.
- Exchange routing information dynamically.
- Understand communication between different networks.

## 🌐 Network Information

**Number of Routers:** 3

**Routing Protocol:** OSPF

**OSPF Process ID:** 1

**OSPF Area:** 0 (Backbone Area)

## 📡 IP Addressing Table

| Router | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| Router 1 | G0/0 | 192.168.10.1 | 255.255.255.0 |
| Router 1 | G0/1 | 10.1.2.1 | 255.255.255.192 |
| Router 1 | G0/2 | 10.1.1.1 | 255.255.255.192 |
| Router 2 | G0/0 | 10.1.1.2 | 255.255.255.192 |
| Router 2 | G0/1 | 10.1.3.1 | 255.255.255.192 |
| Router 2 | G0/2 | 192.168.20.1 | 255.255.255.0 |
| Router 3 | G0/0 | 10.1.2.2 | 255.255.255.192 |
| Router 3 | G0/1 | 192.168.30.1 | 255.255.255.0 |
| Router 3 | G0/2 | 10.1.3.2 | 255.255.255.192 |

## ⚙️ OSPF Configuration

Basic OSPF configuration used in this project:

```bash
router ospf 1
network 192.168.10.0 0.0.0.255 area 0
network 10.1.1.0 0.0.0.63 area 0
network 10.1.2.0 0.0.0.63 area 0
```

Similar OSPF network statements were configured on Router 2 and Router 3 according to their connected networks.

## 🔍 Verification Commands

The following commands can be used to verify the configuration:

```bash
show ip interface brief
show ip ospf neighbor
show ip route
show ip protocols
```

## 📁 Project Files

- `day-1-ospf-configuration-between-3-routers.pkt` – Cisco Packet Tracer project.
- `Router-Configurations.txt` – Router configuration commands.
- `topology.png` – Network topology screenshot.

## 🚀 How to Open This Project

1. Download the `.pkt` file.
2. Open Cisco Packet Tracer.
3. Load the downloaded project.
4. Explore the router configurations.
5. Use the verification commands to examine OSPF routing.

## 📚 What I Learned

Through this lab, I learned the fundamentals of OSPF dynamic routing, router interface configuration, IP addressing, OSPF neighbor relationships, and route advertisement.

---

**Lab Series:** Cisco Packet Tracer Networking Labs

**Day:** 01

**Topic:** OSPF Dynamic Routing

**Tools:** Cisco Packet Tracer

**Author:** Your Name

⭐ If you find this project useful, feel free to explore my other networking labs!
