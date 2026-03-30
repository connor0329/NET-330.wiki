# Lab 

Foster 202 Company's network now extends beyond its own two offices to connect with outside organizations through a pair of internet service providers. The Burlington router now sends all its internal traffic out to a Vermont-based ISP, which then passes it along to a larger Pacific ISP sitting at the center of the external network. From there, two separate company networks branch off — a Partner company and a Customer company — each with their own routers, switches, and computers. This means a device inside Foster 202's Burlington or Montreal office can now communicate with devices at either the Partner or Customer sites, all by following a chain of routers that each know which direction to forward traffic based on a routing protocol called BGP, which is designed specifically for passing route information between separately managed networks.

<img width="1170" height="531" alt="image" src="https://github.com/user-attachments/assets/b07326c8-40fa-4aea-ab0c-d0ae12ddf828" />

## BTV-Router 

### Interface facing Vermont ISP 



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
```

`router bgp 3033` — This starts the BGP routing process and declares that this router belongs to AS (Autonomous System) number 3033, which is Foster 202 Company's assigned network identifier  
   
`neighbor 192.168.2.1 remote-as 1010` — This tells the router that it has a BGP peer at IP address 192.168.2.1 (the Vermont-ISP), and that peer belongs to AS 1010. This is how BGP routers establish a relationship with each other — they need to explicitly identify who their neighbors are and what network they belong to  
 
`redistribute ospf 1` — This takes all the routes that BTV-Router has learned through OSPF from inside the Foster 202 network (Burlington, Montreal, the VLANs, etc.) and shares them outward through BGP