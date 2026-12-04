# EVE-NG Enterprise Campus Network Lab
A three-tier hierarchical campus network built in EVE-NG, featuring redundant distribution switches, VLAN segmentation, inter-VLAN routing on multilayer switches, and DHCP.

## 1-Topology
<img width="921" height="497" alt="topology_eve-ng" src="https://github.com/user-attachments/assets/9671df88-7b4a-46cb-8e4a-e8da8f1f39fa" />

## 2-Network Design
|     Layer    |        Devices       |                        Role                         |
|--------------|----------------------|-----------------------------------------------------|
|     Core     |           R          |     Edge router, connects to the Internet (Net)     |
| Distribution |       MLS1, MLS2     | Multilayer switches, inter-VLAN routing, redundancy |
|    Access    |     SW1, SW2, SW3    |              Connect end devices (PCs)              |
|    Server    | Win (Windows Server) |    Server in VLAN 99, connected directly to MLS1    |

## 3-VLANs
| VLAN | Name | Subnet |
|------|------------|-----------------|
|  10  |     IT     | 192.168.10.0/24 |
|  20  | MANAGEMENT | 192.168.20.0/24 |
|  30  |     HR     | 192.168.30.0/24 |
|  99  |   Server   | 192.168.99.0/24 |

## 4-Point-to-Point Links
|       Link      |     Subnet    |
|-----------------|---------------|
|   R <-> MLS1    | 10.10.10.0/30 |
|   R <-> MLS2    | 10.10.10.4/30 |
| Server <-> MLS1 | 192.168.99.10/24 |

## 5-End Devices
|    Device    |VLAN|
|--------------|----|
|   PC1, PC3   | 10 |
|   PC2, PC5   | 20 |
|   PC4, PC6   | 30 |
| Win (Server) | 99 |
PCs have no static IP or gateway and get their addresses via **DHCP**.

## 6-Verification:

### 6.1-VLANs
VLAN Output:
<img width="516" height="145" alt="vlans" src="https://github.com/user-attachments/assets/276d1364-ae53-4218-bc6a-7c2223dbc6ef" />

### 6.2-DHCP + PING
DHCP + Ping Output:
<img width="419" height="123" alt="dhcp+ping" src="https://github.com/user-attachments/assets/a161544b-afaf-481d-891b-f7e9b9a98761" />

### 6.3-Routing (OSPF)
Routing Table:
<img width="458" height="184" alt="routing-table" src="https://github.com/user-attachments/assets/73b1db05-a026-4e55-8ad3-ea99f4b67175" />

### 6.4-Internet Connectivity
Internet Test:
<img width="389" height="86" alt="internet-test" src="https://github.com/user-attachments/assets/75f319a8-b807-4c61-92bf-1af0bf14c401" />

## 7-Skills Demonstrated
- Hierarchical network design (Core / Distribution / Access)
- VLAN segmentation and 802.1Q trunking
- Inter-VLAN routing using SVIs on multilayer switches
- OSPF dynamic routing between the core router and distribution switches
- Default route propagation using OSPF (`default-information originate`)
- Spanning Tree Protocol (STP) for loop prevention on redundant links
- Redundant uplinks and dual-homed distribution layer
- Windows Server deployment in a dedicated Server VLAN (VLAN 99)
- Active Directory domain configuration
- DHCP server on Windows Server with a separate scope per VLAN
- DHCP relay (`ip helper-address`) on multilayer switches
- NAT/PAT for Internet access
- Network verification and troubleshooting (`show` commands, ping tests)
