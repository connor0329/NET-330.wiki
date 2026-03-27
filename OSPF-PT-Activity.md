# Lab

OSPF is a protocol that routers use to automatically learn about all the other networks they aren't directly connected to. Instead of you manually telling every router how to reach every other network, you just turn on OSPF and the routers talk to each other, share what networks they know about, and figure out the best paths on their own. In this assignment, we have four routers that each only know about the networks plugged directly into them — for example, West-Router4 knows about the West PC network and its link to the Data Center router, but it has no idea how to reach the East PC side. By enabling OSPF on all four routers and telling each one to advertise its directly connected networks, they all share that information with each other so that every router ends up with a complete map of the whole network. That's what allows the East PC and West PC — which are on completely separate networks connected through multiple routers — to actually reach each other with a ping.

<img width="611" height="126" alt="image" src="https://github.com/user-attachments/assets/a99491b1-a2e6-4b5f-99fd-13a5db07be2e" />

<img width="742" height="490" alt="image" src="https://github.com/user-attachments/assets/2eb10a2b-80aa-4a16-b80a-e5a92d9d456c" />

## Network Assignments for PCs

**East-PC:**

* IP: `10.5.20.2` | Mask: `255.255.255.0` | Gateway: `10.5.20.1`

**West-PC:**

IP: `10.5.40.2` | Mask: `255.255.255.0` | Gateway: `10.5.40.1`

## Border-Router1

The Border Router represents the edge of the enterprise network — the point where internal traffic connects to an outside network (like the internet or another organization's network), acting as the gateway between the internal OSPF domain and the outside world.

### Interface Config

```bash
interface g0/0
 ip address 10.5.1.1 255.255.255.248
 no shutdown
```

### OSPF Routing

```bash
router ospf 1
 network 10.5.1.0 0.0.0.7 area 0
end
write memory
```

* `router ospf 1` - This command creates and enters the OSPF routing process on the router
  * The `1` is just a process ID
* `network 10.5.1.0 0.0.0.7 area 0`
   * `10.5.1.0` — the network address you want OSPF to pay attention to. OSPF will look at the router's interfaces and find any that fall within this network range.
   * `0.0.0.7` — the wildcard mask, which is the inverse of the subnet mask. Instead of telling OSPF what to match, it tells OSPF what it's allowed to ignore. A 7 in the last octet means the last 3 bits can be anything — which covers all 8 addresses in a /29 network. You flip each bit of the subnet mask to get it (255.255.255.248 → 0.0.0.7).
   * `area 0` — assigns this network to OSPF Area 0, also called the backbone area. All routers in a basic single-area OSPF setup must be in Area 0 to exchange routing information with each other.

## Data-Center3 Router 

The DataCenter-Router3 serves as the hub of the network, acting as the central router that connects all other routers (Border, East, and West) together and routes traffic between them.

### East-Router Facing Interface 

```bash
interface g0/0
 ip address 10.5.1.22 255.255.255.252
 no shutdown
```
### West-Router Facing Interface 

```bash
interface g0/1
 ip address 10.5.1.33 255.255.255.252
 no shutdown
```

### Border-Router Facing Interface

```bash
interface g0/2
 ip address 10.5.1.2 255.255.255.248
 no shutdown
```

### OSPF

```bash
router ospf 1
 network 10.5.1.0 0.0.0.7 area 0
 network 10.5.1.20 0.0.0.3 area 0
 network 10.5.1.32 0.0.0.3 area 0
end
write memory
```

## East-Router 

East-Router2 serves as the gateway for the East LAN, connecting the East-PC (and any other devices on the 10.5.20.0/24 network) to the rest of the OSPF routing domain.

### Border-Router Facing Interface

```bash
interface g0/0
 ip address 10.5.1.21 255.255.255.252
 no shutdown
```

### LAN Facing Interface 

```bash
interface g0/1
 ip address 10.5.20.1 255.255.255.0
 no shutdown
```

### OSPF

```bash
router ospf 1
 network 10.5.1.20 0.0.0.3 area 0
 network 10.5.20.0 0.0.0.255 area 0
end
write memory
```

## West-Border Router 

West-Router4 serves as the gateway for the West LAN, connecting the West-PC (and any other devices on the 10.5.40.0/24 network) to the rest of the enterprise network through DataCenter-Router3 via OSPF.

### Datacenter Facing Interface 

```bash
interface g0/0
 ip address 10.5.1.34 255.255.255.252
 no shutdown
```


### LAN Facing Interface 

```bash
interface g0/1
 ip address 10.5.40.1 255.255.255.0
 no shutdown
```


### OSPF 

```bash
router ospf 1
 network 10.5.1.32 0.0.0.3 area 0
 network 10.5.40.0 0.0.0.255 area 0
end
write memory
```



