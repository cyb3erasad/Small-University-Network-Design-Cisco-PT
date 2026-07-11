# University Campus Network Design and Implementation
### Cisco Packet Tracer Project

![Network](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-blue)
![VLANs](https://img.shields.io/badge/VLANs-6-green)
![Routing](https://img.shields.io/badge/Routing-RIPv2%20%2B%20Static-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Network Topology](#network-topology)
- [Devices Used](#devices-used)
- [IP Addressing Scheme](#ip-addressing-scheme)
- [VLAN Design](#vlan-design)
- [Configuration Summary](#configuration-summary)
- [Features Implemented](#features-implemented)
- [Testing and Verification](#testing-and-verification)
- [Troubleshooting Encountered](#troubleshooting-encountered)
- [How to Open](#how-to-open)
- [Author](#author)

---

## Project Overview

This project simulates a fully functional **University Campus Network** built using Cisco Packet Tracer. The network covers three campus buildings — Admin, Academic, and IT Lab — connected through a hierarchical 3-tier architecture with complete VLAN segmentation, inter-VLAN routing, DHCP, DNS, HTTP services, dynamic routing, and security configurations.

The project covers the following core networking topics:

- Network Topology Design
- IP Addressing and Subnetting
- VLAN Creation and Management
- Access and Trunk Port Configuration
- Inter-VLAN Routing (Router-on-a-Stick)
- DHCP Server Configuration
- DNS and HTTP Server Configuration
- Static and Dynamic Routing (RIPv2)
- Router and Switch Security
- Port Security
- Network Testing and Troubleshooting

---

## Network Topology

```
                        [ ISP-Router ]
                              |
                         Serial Link
                         10.0.0.0/30
                              |
                        [ Core-Router ]
                        /             \
                   Gi0/0            Gi0/1
                      |                |
               [ SW-Distribution ]  [ Server-Farm ]
               /        |        \    192.168.99.10
          Fa0/1       Fa0/2      Fa0/3
            |           |           |
       [SW-Admin]  [SW-Academic]  [SW-Lab]
        /     \      /      \      /     \
     PC-A1  PC-A2  PC-B1  PC-B2  PC-C1  PC-C2
    VLAN10 VLAN10 VLAN30 VLAN30 VLAN50 VLAN50
```

### Architecture

The network follows a **3-tier hierarchical model**:

| Tier | Device | Role |
|------|--------|------|
| Core | Core-Router, ISP-Router | Routing, WAN connectivity, DHCP, Security |
| Distribution | SW-Distribution | VLAN aggregation, trunk uplink to core |
| Access | SW-Admin, SW-Academic, SW-Lab | End device connectivity, port security |

---

## Devices Used

| Device | Hostname | Model |
|--------|----------|-------|
| Router 1 | Core-Router | Cisco 2911 |
| Router 2 | ISP-Router | Cisco 2911 |
| Switch 1 | SW-Distribution | Cisco 2960 |
| Switch 2 | SW-Admin | Cisco 2960 |
| Switch 3 | SW-Academic | Cisco 2960 |
| Switch 4 | SW-Lab | Cisco 2960 |
| Server | Server-Farm | Server-PT |
| PCs | PC-A1, PC-A2, PC-B1, PC-B2, PC-C1, PC-C2 | PC-PT |

---

## IP Addressing Scheme

### VLAN Subnets

| VLAN | Name | Network | Subnet Mask | Gateway | DHCP Range |
|------|------|---------|-------------|---------|------------|
| 10 | Admin | 192.168.10.0 | 255.255.255.0 | 192.168.10.1 | .10 – .254 |
| 20 | Management | 192.168.20.0 | 255.255.255.0 | 192.168.20.1 | .10 – .254 |
| 30 | Students | 192.168.30.0 | 255.255.255.0 | 192.168.30.1 | .10 – .254 |
| 40 | Faculty | 192.168.40.0 | 255.255.255.0 | 192.168.40.1 | .10 – .254 |
| 50 | IT Lab | 192.168.50.0 | 255.255.255.0 | 192.168.50.1 | .10 – .254 |
| 99 | Native | 192.168.99.0 | 255.255.255.0 | 192.168.99.1 | Static only |

### Static IP Assignments

| Device | Interface | IP Address | Purpose |
|--------|-----------|------------|---------|
| Core-Router | Gi0/0.10 | 192.168.10.1 | VLAN 10 gateway |
| Core-Router | Gi0/0.20 | 192.168.20.1 | VLAN 20 gateway |
| Core-Router | Gi0/0.30 | 192.168.30.1 | VLAN 30 gateway |
| Core-Router | Gi0/0.40 | 192.168.40.1 | VLAN 40 gateway |
| Core-Router | Gi0/0.50 | 192.168.50.1 | VLAN 50 gateway |
| Core-Router | Gi0/1 | 192.168.99.1 | Server farm gateway |
| Core-Router | Se0/3/0 | 10.0.0.1 | WAN link |
| ISP-Router | Se0/3/0 | 10.0.0.2 | WAN link |
| ISP-Router | Loopback0 | 8.8.8.8 | Simulated internet |
| Server-Farm | Fa0 | 192.168.99.10 | DHCP / DNS / HTTP |
| SW-Distribution | VLAN 99 | 192.168.99.5 | Management |
| SW-Admin | VLAN 99 | 192.168.99.2 | Management |
| SW-Academic | VLAN 99 | 192.168.99.3 | Management |
| SW-Lab | VLAN 99 | 192.168.99.4 | Management |

---

## VLAN Design

### VLAN to Port Mapping

**SW-Admin (Building A)**

| Port | Mode | VLAN | Connected To |
|------|------|------|--------------|
| Fa0/1 | Access | VLAN 10 | PC-A1 |
| Fa0/2 | Access | VLAN 10 | PC-A2 |
| Fa0/3 | Access | VLAN 20 | PC-A3 |
| Gi0/1 | Trunk | 10,20,99 | SW-Distribution Fa0/1 |

**SW-Academic (Building B)**

| Port | Mode | VLAN | Connected To |
|------|------|------|--------------|
| Fa0/1 | Access | VLAN 30 | PC-B1 |
| Fa0/2 | Access | VLAN 30 | PC-B2 |
| Fa0/3 | Access | VLAN 40 | PC-B3 |
| Gi0/1 | Trunk | 30,40,99 | SW-Distribution Fa0/2 |

**SW-Lab (Building C)**

| Port | Mode | VLAN | Connected To |
|------|------|------|--------------|
| Fa0/1 | Access | VLAN 50 | PC-C1 |
| Fa0/2 | Access | VLAN 50 | PC-C2 |
| Gi0/1 | Trunk | 50,99 | SW-Distribution Fa0/3 |

**SW-Distribution (Core)**

| Port | Mode | VLANs Allowed | Connected To |
|------|------|---------------|--------------|
| Gi0/1 | Trunk | 10,20,30,40,50,99 | Core-Router Gi0/0 |
| Fa0/1 | Trunk | 10,20,99 | SW-Admin Gi0/1 |
| Fa0/2 | Trunk | 30,40,99 | SW-Academic Gi0/1 |
| Fa0/3 | Trunk | 50,99 | SW-Lab Gi0/1 |

---

## Configuration Summary

### Inter-VLAN Routing — Router-on-a-Stick

Core-Router uses sub-interfaces on Gi0/0 to route between all VLANs:

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0

! (repeated for VLANs 20, 40, 50, 99)
```

### DHCP Configuration

Core-Router acts as DHCP server for all VLANs:

```
ip dhcp excluded-address 192.168.10.1 192.168.10.9

ip dhcp pool VLAN10-Admin
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.99.10

! (repeated for all VLANs)
```

### RIPv2 Dynamic Routing

```
router rip
 version 2
 no auto-summary
 network 192.168.10.0
 network 192.168.20.0
 network 192.168.30.0
 network 192.168.40.0
 network 192.168.50.0
 network 192.168.99.0
 network 10.0.0.0
 default-information originate
```

### Static Default Route

```
ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

### Router Security

```
enable secret Cisco123
service password-encryption
ip domain-name university.local
crypto key generate rsa
ip ssh version 2
username admin secret Admin123
line vty 0 4
 transport input ssh
 login local
banner motd #Authorized Access Only#
```

### Port Security (SW-Lab)

```
interface FastEthernet0/1
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```

---

## Features Implemented

| Feature | Description | Status |
|---------|-------------|--------|
| VLAN Segmentation | 6 VLANs separating departments | ✅ |
| 802.1Q Trunking | Tagged VLAN traffic across all uplinks | ✅ |
| Router-on-a-Stick | Inter-VLAN routing via sub-interfaces | ✅ |
| DHCP Server | Automatic IP assignment per VLAN | ✅ |
| DNS Server | Domain name resolution for university.local | ✅ |
| HTTP Server | University web portal accessible from all PCs | ✅ |
| RIPv2 | Dynamic routing between Core and ISP routers | ✅ |
| Static Routing | Default route toward ISP | ✅ |
| SSH | Secure remote management on Core-Router | ✅ |
| Router Security | Passwords, encryption, banner | ✅ |
| Switch Security | Console and VTY passwords on all switches | ✅ |
| Port Security | Sticky MAC address on SW-Lab ports | ✅ |
| Native VLAN | VLAN 99 set as native on all trunks | ✅ |
| PortFast | Enabled on all access ports | ✅ |

---

## Testing and Verification

### Connectivity Tests Passed

| Test | Command | Result |
|------|---------|--------|
| Same VLAN ping | ping 192.168.10.11 | ✅ Success |
| Inter-VLAN ping | ping 192.168.30.1 from VLAN 10 | ✅ Success |
| Server ping | ping 192.168.99.10 | ✅ Success |
| Internet ping | ping 8.8.8.8 | ✅ Success |
| Web browser | http://192.168.99.10 | ✅ Page loads |
| Cross-building | PC-B1 ping PC-C1 | ✅ Success |

### Verification Commands Used

```
show ip interface brief          ! verify all interfaces up
show ip route                    ! verify routing table
show ip dhcp binding             ! verify PCs got IPs
show ip protocols                ! verify RIPv2 running
show vlan brief                  ! verify VLANs on switches
show interfaces trunk            ! verify trunk links
show port-security               ! verify port security
```

---

## Troubleshooting Encountered

Real issues faced and resolved during this project:

| Problem | Cause | Solution |
|---------|-------|----------|
| Native VLAN mismatch CDP error | Native VLAN not set on building switches | Added `switchport trunk native vlan 99` on all trunk ports |
| VLANs not active on trunk | VLANs not created on SW-Distribution | Created all VLANs on SW-Distribution first |
| DHCP request failing | Trunk ports in auto mode | Forced trunk with `switchport mode trunk` and `switchport nonegotiate` |
| Ping request timeout | Cable plugged into wrong router port | Moved cable from Gi0/1 to correct Gi0/0 on Core-Router |
| Wrong IP on Gi0/1 | Misconfiguration during setup | Corrected from 192.168.1.1 to 192.168.99.1 |
| SW-Distribution not in trunk list | Gi0/1 on SW-Distribution never set to trunk | Configured `switchport mode trunk` on Gi0/1 |

---

## How to Open

1. Download and install **Cisco Packet Tracer** (free from Cisco NetAcad)
2. Clone or download this repository
3. Open the `.pkt` file in Packet Tracer
4. Click any device → CLI tab to view configurations
5. Test connectivity using PC → Desktop → Command Prompt

```bash
git clone https://github.com/yourusername/university-campus-network
cd university-campus-network
# Open the .pkt file in Cisco Packet Tracer
```

---

## Author

**Asad Nadeem**
Networking Student
Computer Networks Lab Project

---

## License

This project is for educational purposes.
Feel free to use it as a reference for your own Packet Tracer labs.
