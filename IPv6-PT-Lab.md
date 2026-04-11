# Lab

IPv6 is the newer version of the addressing system used to identify devices on the internet. Because the older version (IPv4) only supports about 4 billion unique addresses and we've essentially run out, IPv6 uses a much longer address format that can support an astronomically larger number of devices. The addresses look different too — instead of four sets of numbers like `192.168.1.1`, you get eight groups of letters and numbers like `2620:E4:C000::1`

<img width="629" height="275" alt="image" src="https://github.com/user-attachments/assets/e2db4f34-f5b5-47e7-8133-0281d82f91ba" />

**Guidelines:**

- 2620:E4:C000::/64 assigned prefix to Champlain College
- 2001:1890:139D::/64 assigned prefix to Middlebury College
- 1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.

## Champlain Router (CC-R)

### Defining IPv6 and Giving it a name

```bash
ipv6 unicast-routing
ipv6 general-prefix champ-pre 2620:E4:C000::/64
```

`ipv6 unicast-routing` - By default, Cisco routers won't forward IPv6 traffic between their interfaces the way they do with IPv4 — this command turns that behavior on, so the router will actually pass IPv6 packets from one network to another   

`ipv6 general-prefix champ-pre 2620:E4:C000::/64`- This saves the network prefix `2620:E4:C000::/64` under a nickname ("champ-pre") so you can reference it by that name later instead of retyping the full address

### LAN facing interface

```bash
interface fastethernet0/1
 ipv6 address 2620:E4:C000::1/64
 no shutdown
 ipv6 rip process1 enable
```

`ipv6 address 2620:E4:C000::1/64` - This manually assigns a specific IPv6 address to the router interface you're currently configuring. The `/64` tells the router that the first 64 bits (`2620:E4:C000`) are the network portion, and the remaining 64 bits (`::1`) are the host portion  

`ipv6 rip process1 enable` - Turns on RIP routing on this interface, which makes the router automatically share its known networks with neighboring routers  

### VTEL Switch facing Interface

VTEL acts as the ISP connecting the Champlain and Middlebury networks together. Without it, the two sites would have no path to reach each other

```bash
interface fastethernet0/0
 ipv6 address autoconfig
 no shutdown
 ipv6 rip process1 enable
```

`ipv6 address autoconfig` - This tells the router interface to automatically obtain an IPv6 address from a neighboring router's advertisement, rather than you manually typing one in, in this case, Champlain and Middlebury's F0/0 interfaces use it to pick up an address on the VTEL network (`1800:2200:185::/64`)


## Middlebury Router (MC-R)

### Defining IPv6 and Giving it a name

```bash
ipv6 unicast-routing
ipv6 general-prefix midd-pre 2001:1890:139D::/64
```

### LAN facing Interface

```bash
interface fastethernet0/1
 ipv6 address 2001:1890:139D::1/64
 no shutdown
 ipv6 rip process1 enable
```

### VTEL Switch facing Interface

```bash
interface fastethernet0/0
 ipv6 address autoconfig
 no shutdown
 ipv6 rip process1 enable
```

## VTEL Router

VTEL is the ISP connecting the two separate networks (Champlain and Middlebury), serving as the middleman that passes traffic between the two sites. It also advertises its prefix onto the WAN link, which is how the Champlain and Middlebury routers automatically obtain their WAN-facing IPv6 addresses. Without it, the two campus routers would have no way to reach each other

### Defining IPv6

```bash
ipv6 unicast-routing
```

### VTEL Switch facing Interface

```bash
interface fastethernet0/0
 ipv6 address 1800:2200:185::/64 eui-64
 no shutdown
 ipv6 rip process1 enable
```

`ipv6 address 1800:2200:185::/64 eui-64` - This command assigns an IPv6 address to the interface using the **EUI-64** method. You provide the network prefix (`1800:2200:185::/64`) and the router automatically generates the host portion of the address by using the interface's MAC address — it splits the MAC in half, inserts `FF:FE` in the middle, and flips a bit to create a unique 64-bit host ID. The result is a full 128-bit IPv6 address that is guaranteed to be unique on the network without you having to manually type the host portion

