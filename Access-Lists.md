# Lab

<img width="1237" height="546" alt="image" src="https://github.com/user-attachments/assets/3224b52b-6446-4dd2-aa8c-b646612e27bb" />

<img width="620" height="476" alt="image" src="https://github.com/user-attachments/assets/c1b9e34e-48c0-4ec3-b0b6-7503c5ada46f" />

## ALC on R2 (Block 192.168.11.0/24 from reaching PC5)

An **Access Control List** (ACL) is a set of rules configured on a router that tells it which network traffic to allow or block based on criteria like source IP address, destination IP address, or port number. **R2** serves as the gateway router for the internal PC networks, specifically connecting the 192.168.10.0/24 subnet (PC1 and PC2) and the 192.168.11.0/24 subnet (PC3 and PC4) to the rest of the network through R1

```bash
ip access-list extended BLOCK-TO-ISP
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit any
exit
```

`ip access-list standard BLOCK-11` — This creates a new standard ACL and gives it the name "BLOCK-11." The word "standard" means this ACL can only filter traffic based on the source IP address, nothing else   

`deny 192.168.11.0 0.0.0.255` — This is the actual blocking rule. The 0.0.0.255 is a wildcard mask (the inverse of a subnet mask) that tells the router to match any address in the entire 192.168.11.0/24 range, meaning any packet coming from that network will be dropped  
 
`permit any` — This allows all other traffic through. This line is critical because Cisco routers have an invisible "deny all" at the end of    every ACL, so without this line, ALL traffic would be blocked — not just the 192.168.11.0 network

### Apply INBOUND on the serial interface facing R1

This tells the router to check every packet arriving on that interface against the ACL rules before allowing it to continue through the network

```bash
interface serial 0/0/0
ip access-group BLOCK-11 in
exit exit
write memory 
```

`ip access-group BLOCK-11 in` - This means the router checks the packet the moment it arrives on that interface, before it even decides where to send it. So the traffic gets stopped right at the door 

## Test

PC3 (`192.168.11.10`) → ping PC5 (`192.168.30.10`) → ❌ Should FAIL   
PC1 (`192.168.10.10`) → ping PC5 → ✅ Should SUCCEED

## Extended ACL on R2 (Block 192.168.10.0/24 from reaching ISP 200.200.200.1)

```bash
ip access-list extended BLOCK-TO-ISP
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any
```

`ip access-list extended BLOCK-TO-ISP` - This creates a new extended access list and gives it the name "BLOCK-TO-ISP." The word "extended" means this ACL can filter traffic based on both the source and destination address 
  
`deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1` - This tells the router to drop any IP packet that comes from any address in the 192.168.10.0/24 network and is heading specifically to 200.200.200.1   

`permit ip any any` - This rule allows everything else through

### Apply OUTBOUND on the serial interface facing R1

```bash
interface serial 0/0/0
ip access-group BLOCK-TO-ISP out
exit exit
write memory
```

`ip access-group BLOCK-TO-ISP out` - The router checks the packet as it is walking out that interface toward the internet. If you had applied it inbound instead, it would never catch PC1's traffic because PC1's packets enter R2 through a LAN interface

### Test 

PC1 → ping `200.200.200.1` → ❌ Should FAIL      
PC1 → ping `192.168.20.200` (Mail Server) → ✅ Should SUCCEED      
PC1 → ping `192.168.30.10` (PC5) → ✅ Should SUCCEED


## On R1 Block Web Access and Mail Access from PCs to Web Server 

> [!NOTE]
If you apply both BLOCK-WEB and BLOCK-MAIL on the same interface, combine them into one ACL — a router interface can only have one ACL per direction. Here's the combined version

```bash
ip access-list extended BLOCK-SERVERS

# Web Access

deny tcp 192.168.10.0 0.0.0.255 host 192.168.20.201 eq 80
deny tcp 192.168.11.0 0.0.0.255 host 192.168.20.201 eq 80
deny tcp 192.168.30.0 0.0.0.255 host 192.168.20.201 eq 80

# Mail Access

deny tcp 192.168.10.0 0.0.0.255 host 192.168.20.200 eq 25
deny tcp 192.168.11.0 0.0.0.255 host 192.168.20.200 eq 25
deny tcp 192.168.30.0 0.0.0.255 host 192.168.20.200 eq 25
permit ip any any
exit
```

### Apply OUTBOUND on the serial interface facing the servers

```bash
interface FastEthernet 0/0
ip access-group BLOCK-SERVERS out
exit exit
write memory
```


