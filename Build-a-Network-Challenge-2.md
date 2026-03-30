# Lab 

Foster 202 Company's network now extends beyond its own two offices to connect with outside organizations through a pair of internet service providers. The Burlington router now sends all its internal traffic out to a Vermont-based ISP, which then passes it along to a larger Pacific ISP sitting at the center of the external network. From there, two separate company networks branch off — a Partner company and a Customer company — each with their own routers, switches, and computers. This means a device inside Foster 202's Burlington or Montreal office can now communicate with devices at either the Partner or Customer sites, all by following a chain of routers that each know which direction to forward traffic based on a routing protocol called BGP, which is designed specifically for passing route information between separately managed networks.

<img width="1170" height="531" alt="image" src="https://github.com/user-attachments/assets/b07326c8-40fa-4aea-ab0c-d0ae12ddf828" />

## BTV-Router 

### Interface facing Vermont ISP 

An ISP (Internet Service Provider) is a company that owns and operates the network infrastructure that connects other networks together, allowing traffic to pass between them. In this lab, the Vermont and Pacific ISPs act as the middlemen that sit between Foster 202 and the outside companies, forwarding traffic along the path to its destination.

```bash
interface FastEthernet0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown
```

### Default route pointing to Vermont-ISP

```bash
ip route 0.0.0.0 0.0.0.0 192.168.2.1
```

This creates a default route that tells the BTV-Router to send any traffic it doesn't have a specific route for to the Vermont-ISP at 192.168.2.1, essentially saying "if you don't know where it goes, send it there.

### Update OSPF to push default route to rest of Foster 202

```bash
router ospf 1
 default-information originate
```

### BGP config

BGP (Border Gateway Protocol) is a routing protocol used to exchange route information between separately managed networks, like between a company and its ISP or between two ISPs. Unlike OSPF which is used inside a single organization's network, BGP is designed to handle routing across the broader internet where different organizations each control their own piece of the network.

```bash
router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
end
write memory
```

`router bgp 3033` — This starts the BGP routing process and declares that this router belongs to AS (Autonomous System) number 3033, which is Foster 202 Company's assigned network identifier  
   
`neighbor 192.168.2.1 remote-as 1010` — This tells the router that it has a BGP peer at IP address 192.168.2.1 (the Vermont-ISP), and that peer belongs to AS 1010. This is how BGP routers establish a relationship with each other — they need to explicitly identify who their neighbors are and what network they belong to  
 
`redistribute ospf 1` — This takes all the routes that BTV-Router has learned through OSPF from inside the Foster 202 network (Burlington, Montreal, the VLANs, etc.) and shares them outward through BGP

## Vermont ISP 

Vermont-ISP serves as the connection point between Foster 202 Company's internal network and the rest of the external network, acting as the gateway that carries Foster 202's traffic out to the Pacific-ISP and ultimately to the Partner and Customer networks.

### Pacific ISP Facing Interface

```bash
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
```

### BTV-Router Facing Interface

```bash
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown
```

### BGP Config 

```bash
router bgp 1010
 neighbor 192.168.1.2 remote-as 2054
 neighbor 192.168.2.2 remote-as 3033
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
```

The last 2 two commands are telling the Vermont-ISP's BGP to advertise those two networks to its neighbors. The first one advertises the link between Vermont-ISP and Pacific-ISP, and the second advertises the link between Vermont-ISP and BTV-Router. Essentially, they are announcing to the rest of the BGP network "these two subnets exist here and are reachable through me," so that other routers know how to send traffic back to those networks.

## Pacific ISP

Pacific-ISP sits at the center of the external network and serves as the hub that connects all the outside organizations together, linking the Vermont-ISP, the Partner Company, and the Customer Company so that traffic can flow between any of them.

### Vermont ISP Facing Interface

```bash
interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown
```

### Partner Co Facing Interface 

```bash
interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.252
 no shutdown
```

### Customer Co Facing Interface

```bash
interface Serial0/1/0
 ip address 192.168.4.1 255.255.255.252
 no shutdown
```

### BGP Config

```bash
router bgp 2054
 neighbor 192.168.1.1 remote-as 1010
 neighbor 192.168.3.2 remote-as 34908
 neighbor 192.168.4.2 remote-as 5132
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
```

## Partner Co

Partner Co represents an external organization that has its own independent network but is connected to Foster 202 Company through the ISPs, allowing devices on both networks to communicate with each other over the shared internet infrastructure.

### Pacific ISP Facing Interface

```bash
interface FastEthernet0/0
 ip address 192.168.3.2 255.255.255.252
 no shutdown
```

### LAN Facing Interface

```bash
interface FastEthernet0/1
 ip address 10.15.6.1 255.255.255.0
 no shutdown
```

### BGP Config

```bash
router bgp 34908
 neighbor 192.168.3.1 remote-as 2054
 network 192.168.3.0 mask 255.255.255.252
 network 10.15.6.0 mask 255.255.255.0
```

## Customer Co

Customer Co represents an external organization that connects to Foster 202 Company's network through the Pacific-ISP, allowing devices on the Customer network to communicate with devices inside Foster 202's Burlington and Montreal offices.

### Pacific ISP Facing Interface

```bash
Interface Serial0/1/0 
ip address 192.168.4.2 255.255.255.252
 no shutdown2
```

### LAN Facing Interface 

```bash
Interface FastEthernet0/0
ip address 10.200.24.1 255.255.255.0
 no shutdown
```

### BPG Config

```bash
router bgp 5132
 neighbor 192.168.4.1 remote-as 2054
 network 192.168.4.0 mask 255.255.255.252
 network 10.200.24.0 mask 255.255.255.0
```