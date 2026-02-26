# Lab

<img width="365" height="187" alt="image" src="https://github.com/user-attachments/assets/d70e5efd-e7c0-4aa1-9d4a-3661d6543104" />

## Configure Interfaces on Router 1

### 10.0.0.0 Network

```bash
interface FastEthernet 0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
```

### 20.0.0.0 Network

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