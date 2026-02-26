# Lab

<img width="365" height="187" alt="image" src="https://github.com/user-attachments/assets/d70e5efd-e7c0-4aa1-9d4a-3661d6543104" />

## Configuration of Router Interfaces

### Configure Interfaces on Router 1

#### 10.0.0.0/8 Network

```bash
interface FastEthernet 0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
```

#### 20.0.0.0/8 Network

```bash
interface serial 0/0/0
ip address 20.0.0.2 255.0.0.0
no shutdown
```

**Why Serial Instead of FastEthernet?**
Serial interfaces simulate a real-world WAN link between two routers, the way they'd connect across a service provider's network. They also require a clock rate to be set on one side (the DCE), which mimics the timing signal an ISP would provide — something FastEthernet doesn't replicate.

**Why is R1's Serial Interface .2 and Not .1?**
The serial link belongs to the 20.0.0.0/8 network, and R0 is assigned .1 as the DCE (clock-providing) side, while R1 gets .2 as the DTE side. This is standard convention — the provider/DCE side takes .1 and the customer/DTE side takes .2 to keep addressing consistent and organized.

**DCE (Data Communications Equipment)** — The device that provides the clock signal and controls the timing of data transmission on a serial link; in labs this is typically the router with clock rate configured, but in real life this role is filled by the ISP's equipment

**DTE (Data Terminal Equipment)** — The device that receives the clock signal from the DCE and syncs to it; this is typically the customer-side router that simply sends and receives data without controlling the timing

###  Configure Interfaces on Router 0

#### 30.0.0.0/8 Network

```bash
interface fastethernet 0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
```

#### 20.0.0.0/8 Network

```bash
interface serial 0/0/0
ip address 20.0.0.1 255.0.0.0
clock rate 64000
bandwidth 64
no shutdown
```

As mentioned above router 0 is the DCE side which provides the the clockrate c

## Configure Routing

### Router 1 

```bash
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```

This is a static route telling R1 "if you need to reach anything on the 30.0.0.0 network, send it to 20.0.0.1 (R0) as the next hop." This is necessary because R1 has no direct connection to the 30.0.0.0 network where the PCs live, so it needs to be manually told how to get there

### Router 0

```bash
ip route 50.0.0.0 255.0.0.0 20.0.0.2
```

This is also static route telling R0 "if you need to reach anything on the 50.0.0.0 network, send it to 20.0.0.2 (R1) as the next hop."

## Configure Static NAT on Router 1

### Define "Inside" and "Outside" on your NAT interfaces

`ip nat inside` marks the interface facing the **private/internal network** (in this case FastEthernet 0/0 on R1, which connects to the web server at 10.0.0.2), while `ip nat outside marks` the interface facing the **public/external network** (the serial interface connecting toward R0 and the PCs). NAT uses these designations to know which direction to translate — traffic coming from the "inside" gets its private IP swapped for a public one as it crosses to the "outside."

#### Inside 

```bash
interface fastEthernet 0/0
ip nat inside
```

#### Outside

```bash
interface serial 0/0/0
ip nat outside
```

### Create the static rule

```bash
ip nat inside source static 10.0.0.2 50.0.0.1
```

This creates a permanent one-to-one mapping that tells R1 "whenever you see traffic coming from the inside source 10.0.0.2, always translate it to the public address 50.0.0.1." This means anyone on the outside network trying to reach 50.0.0.1 will automatically be forwarded to the web server at 10.0.0.2

