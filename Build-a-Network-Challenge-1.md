# Lab

Foster 202 Company has two offices — one in Burlington and one in Montreal — connected to each other over a serial link. The Burlington side is the more complex of the two, using a multilayer switch to split local devices into two separate networks: one for regular users and one for the data center. The switch connects up to the Burlington router, which then sends traffic over the serial line to the Montreal router. Montreal is straightforward — just a router, a basic switch, and a laptop. All the routers and the multilayer switch run OSPF so they automatically share route information with each other, meaning any device on any part of the network can reach any other device without needing manually configured static routes.

<img width="583" height="381" alt="image" src="https://github.com/user-attachments/assets/b866d2d5-d23e-496b-9d20-fe272b5ecf0e" />


<img width="471" height="106" alt="image" src="https://github.com/user-attachments/assets/40686ea1-e1dd-4e57-b857-21d97d37e29a" />


## MTL-Router 

MTL-Router serves as the gateway for the Montreal office, connecting the local Montreal network to the rest of the Foster 202 Company through the serial link back to Burlington. It is the single point of entry and exit for all traffic going to and from the Montreal side of the network.

### BT-Router Facing interface 

```bash
interface Serial0/1/0
 ip address 172.16.0.2 255.255.255.252
 no shutdown
```

### LAN facing interface

```bash
interface FastEthernet0/0
 ip address 172.16.20.1 255.255.255.0
 no shutdown
```

### OSPF 

```bash
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.20.0 0.0.0.255 area 0
end
write memory
```

## BTV-Router

BTV-Router serves as the central gateway for the Burlington office, connecting the internal network (through the multilayer switch) to the Montreal office over the serial link. It also participates in OSPF so that routes to and from all networks — including Montreal — are shared across the entire company.

### MTL-Router Facing Interface

```bash
interface Serial0/0
 ip address 172.16.0.1 255.255.255.252
 no shutdown
```

### LAN Facing Interface

```bash
interface FastEthernet0/0
 ip address 172.16.10.1 255.255.255.0
 no shutdown
```

### OSPF

```bash
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.10.0 0.0.0.255 area 0
end
write memory
```

## BTV-MultiLayerSwitch

The BTV-Dist-MultiLayerSwitch serves as the distribution layer for the Burlington office, acting as both a switch and a router. It connects the User and Data Center VLANs to the rest of the network by routing traffic between them and passing it up to the BTV-Router.

### Enable Layer 3 Routing

```bash
ip routing
```

### Users VLAN

```bash
vlan 5
 name Users
interface vlan 5
 ip address 172.16.5.1 255.255.255.0
 no shutdown
```

### DataCenter VLAN

```bash
vlan 6
 name DataCenter
interface vlan 6
 ip address 172.16.6.1 255.255.255.0
 no shutdown
```

### Core VLAN


```bash
vlan 10
 name Core
interface vlan 10
 ip address 172.16.10.2 255.255.255.0
 no shutdown
```

### Assign interface facing BTV-Router to VLAN 10

```bash
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
```

### Assign interface facing User-Laptop to VLAN 5

```bash
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 5
```

### Assign interface facing DataCenter-Station to VLAN 6

```bash
interface FastEthernet0/6
 switchport mode access
 switchport access vlan 6
```

### OSPF 

```bash
router ospf 1
 network 172.16.5.0 0.0.0.255 area 0
 network 172.16.6.0 0.0.0.255 area 0
 network 172.16.10.0 0.0.0.255 area 0 
```


