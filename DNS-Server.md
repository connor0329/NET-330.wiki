# Lab

Environment:

<img width="788" height="394" alt="image" src="https://github.com/user-attachments/assets/29eb9a84-e347-4639-aee3-44d501c83d04" />

## Network Design

**This network uses a hierarchical three-layer design serving a community healthcare facility following a merger/acquisition expansion:**

* Border/Distribution Layer: Hospital Router (3560 Multilayer Switch) - handles inter-VLAN routing and serves as the network gateway
* Core Layer: Three 2960 switches (North-Core, South-Core, Data-Center-Core) - aggregation and distribution of traffic
* Edge Layer: Three 2960 switches (North Wing, South Wing, Counseling Center) - provide endpoint connectivity for users
* VLAN Segmentation

**The network uses VLANs to logically separate departments:**

* VLAN 1 (Default): Network services - hosts DHCP server (10.X.0.2) - 150 IPs
* VLAN 100 (Clinic): Doctors and nurses workstations - 300 IPs
* VLAN 110 (Visitor): Patient and guest access - 300 IPs
* VLAN 120 (Office): Administrative staff - 300 IPs

**IP Addressing Scheme**

* VLAN 1: 10.20.0.0/24 (Gateway: 10.20.0.1)
* VLAN 100: 10.20.2.0/23 (Gateway: 10.20.2.1)
* VLAN 110: 10.20.4.0/23 (Gateway: 10.20.4.1)
* VLAN 120: 10.20.6.0/23 (Gateway: 10.20.6.1)


Traffic Flow & Connectivity
Trunk Links: All inter-switch and switch-to-router connections use 802.1Q trunking to carry multiple VLANs. Trunk ports are configured on:

* Hospital Router ↔ North-Core (VLANs 1,100,110,120)
* Hospital Router ↔ South-Core (VLANs 1,100,110,120)
* Core Switches ↔ Edge Switches (VLANs 1,100,110,120)

Access Links: Edge switch ports are configured as access ports assigned to specific VLANs:

* Ports 4-10: VLAN 10 (Clinic)
* Ports 11-15: VLAN 20 (Visitor)
* Ports 16-22: VLAN 30 (Office)


## Config

> [!NOTE]
DNS server is on the 10.20.0.0/24 network

### Static Address

<img width="695" height="267" alt="image" src="https://github.com/user-attachments/assets/bcbbfaad-06d8-43b4-b195-12983d73db15" />

### Create A records

A Records (Address Records) are DNS entries that map a domain name to an IPv4 address, translating human-readable names like "ns.twenty.com" into machine-readable IP addresses like "10.20.0.3". They are the most fundamental type of DNS record, allowing users to access servers by name instead of having to remember numerical IP addresses.

#### Adding the DNS Server

<img width="558" height="247" alt="image" src="https://github.com/user-attachments/assets/14462b82-c9c0-432b-bafb-5d976bb02bcc" />


#### Adding the DHCP Server

DNS Server's IP is 10.20.0.2

<img width="563" height="221" alt="image" src="https://github.com/user-attachments/assets/9bbceb20-37e2-4de2-ab30-a80379f37959" />

## Update DNS Server to assign DNS server to clients

<img width="537" height="366" alt="image" src="https://github.com/user-attachments/assets/36244981-83f6-47bf-91a9-1a273e97b842" />

Workstation using DNS to name resolve

<img width="138" height="82" alt="image" src="https://github.com/user-attachments/assets/c159492f-e508-42da-8053-6d435858fe91" />


