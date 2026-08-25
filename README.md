# 🌐 Advanced Redundant Enterprise Network Topology (EIGRP Routing)

An enterprise-grade network simulation built using **Cisco Packet Tracer**. This project implements a robust, multi-path redundant network architecture utilizing the **EIGRP (Enhanced Interior Gateway Routing Protocol)** routing protocol to ensure high availability, load balancing, and fault tolerance across distributed segments.

---

## 📋 Project Overview

| Feature | Description |
| :--- | :--- |
| Simulation Tool | Cisco Packet Tracer |
| Routing Protocol | EIGRP (Autonomous System 100) |
| Network Scale | 10 Enterprise Routers, 2 Switches, 4 End-Devices (Laptops) |
| Topology Structure | Dual-Ring Core Architecture with redundant serial links and FastEthernet backbone |
| Primary Goal | Seamless end-to-end communication with automated path failover |

---

## 🛠️ Network Components & Device Inventory

| Device Name | Device Type | Connected Interfaces & Subnets | Role / Function |
| :--- | :--- | :--- | :--- |
| Router1 | Cisco 2811 | Fa0/0: `200.10.12.1/24`<br>Fa0/1: `192.168.1.1/24` | Left Edge / Gateway Router for LAN 1 |
| Router2 | Cisco 2811 | Fa0/0: `200.10.12.2/24`, Fa0/1: `200.10.23.1/24`<br>Se0/0/0: `200.10.25.1/24`, Se0/0/1: `200.10.20.1/24` | Core Distribution Router (Left) |
| Router3 | Cisco 2811 | Fa0/0: `200.10.23.2/24`<br>Fa0/1: `200.10.34.1/24` | Intermediate Backbone Router |
| Router4 | Cisco 2811 | Fa0/0: `200.10.34.2/24`<br>Fa0/1: `200.10.47.1/24` | Intermediate Backbone Router |
| Router5 | Cisco 2811 | Fa0/0: `200.10.47.2/24`, Fa0/1: `200.10.70.1/24`<br>Se0/0/0: `200.10.67.2/24`, Se0/0/1: `200.10.97.1/24` | Core Distribution Router (Right) |
| Router7 | Cisco 2811 | Se0/0/0: `200.10.25.2/24`<br>Fa0/0: `200.10.56.1/24` | Upper-Ring Redundant Path Node |
| Router8 | Cisco 2811 | Fa0/0: `200.10.56.2/24`<br>Se0/0/0: `200.10.67.1/24` | Upper-Ring Redundant Path Node |
| Router9 | Cisco 2811 | Se0/0/1: `200.10.20.2/24`<br>Fa0/0: `200.10.90.1/24` | Lower-Ring Redundant Path Node |
| Router18 | Cisco 2811 | Fa0/0: `200.10.90.2/24`<br>Se0/0/1: `200.10.97.2/24` | Lower-Ring Redundant Path Node |
| Router10 | Cisco 2811 | Fa0/0: `200.10.70.2/24`<br>Fa0/1: `192.168.2.1/24` | Right Edge / Gateway Router for LAN 2 |

---

## 💻 End-Device (IP Configuration) Summary

| Device Name | IP Address | Subnet Mask | Default Gateway | Connected Switch / Port |
| :--- | :--- | :--- | :--- | :--- |
| Laptop0 | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` | Switch0 (Fa0/2) |
| Laptop1 | `192.168.1.3` | `255.255.255.0` | `192.168.1.1` | Switch0 (Fa0/3) |
| Laptop2 | `192.168.2.2` | `255.255.255.0` | `192.168.2.1` | Switch1 (Fa0/2) |
| Laptop3 | `192.168.2.3` | `255.255.255.0` | `192.168.2.1` | Switch1 (Fa0/3) |

---
🧪 Verification & TestingTo ensure the network is functioning correctly, use the following CLI commands inside the routers or end devices:
| Verification Task | Command | Expected Outcome |
| :--- | :--- | :--- |
| Check EIGRP Neighbors | show ip eigrp neighbors | Lists active adjacent router neighbor IPs and interfaces. |
| View Routing Table | show ip route | Displays dynamically learned routes marked with code D (EIGRP). |
| Connectivity Test (Ping) | ping 192.168.2.3 (from Laptop0) | Successful data transmission with 0% packet loss. |

## ⚙️ Core Configuration Commands Guide

### 1. Interface Activation & IP Assignment (Example: Router1)
```text
enable
configure terminal
interface FastEthernet0/0
ip address 200.10.12.1 255.255.255.0
no shutdown
exit
interface FastEthernet0/1
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
--
