# Lab

IPv6 is the newer version of the addressing system used to identify devices on the internet. Because the older version (IPv4) only supports about 4 billion unique addresses and we've essentially run out, IPv6 uses a much longer address format that can support an astronomically larger number of devices. The addresses look different too — instead of four sets of numbers like `192.168.1.1`, you get eight groups of letters and numbers like `2620:E4:C000::1`

<img width="629" height="275" alt="image" src="https://github.com/user-attachments/assets/e2db4f34-f5b5-47e7-8133-0281d82f91ba" />

**Guidelines:**

- 2620:E4:C000::/64 assigned prefix to Champlain College
- 2001:1890:139D::/64 assigned prefix to Middlebury College
- 1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.

## Champlain Router 

### 

```bash
ipv6 unicast-routing
ipv6 general-prefix champ-pre 2620:E4:C000::/64
```

`ipv6 unicast-routing` - By default, Cisco routers won't forward IPv6 traffic between their interfaces the way they do with IPv4 — this command turns that behavior on, so the router will actually pass IPv6 packets from one network to another   
`ipv6 general-prefix champ-pre 2620:E4:C000::/64`- This saves the network prefix `2620:E4:C000::/64` under a nickname ("champ-pre") so you can reference it by that name later instead of retyping the full address
