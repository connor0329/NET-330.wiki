# Lab

<img width="415" height="237" alt="image" src="https://github.com/user-attachments/assets/63038668-ee17-47ef-8507-9dd01ba3400f" />

PAT (Port Address Translation) is a type of NAT that allows multiple devices on a private network to share a single public IP address by differentiating their connections using unique port numbers. So instead of needing one public IP per private device like standard NAT, PAT tracks each connection by assigning it a different port number (up to 64,000), meaning all your PCs can simultaneously access the internet appearing as the same public IP — in this lab that's 30.0.0.120

## Prior Configs

Refer to [[NAT Configuration (Static)]]

### Router Interfaces

**On Router 1:** FE 0/0 192.168.0.1/24 and Serial 0/0/0 30.0.0.1/8

**On Router 2:** FE 0/0 20.0.0.1/8 and Serial 0/0/0 30.0.0.2/8

### Routing

`ip route 0.0.0.0 0.0.0.0 30.0.0.2`

Sets a default route (gateway of last resort) that tells Router 1 to send any traffic it doesn't have a specific route for to Router 2 at 30.0.0.2

## Configure PAT on Router 1

### Inside and Outside interfaces

```bash
interface fastEthernet 0/0
ip nat inside
interface serial 0/0/0
ip nat outside
```

### Create Address Pool named "test" for the Public IP addresses that 192.168 clients can use

```bash
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

This command creates a NAT pool named "test" that defines the range of public IP addresses available for translation — in this case the range starts and ends at 30.0.0.120, meaning there is only one IP in the pool. The netmask 255.0.0.0 defines the subnet that public IP belongs to, and the pool name "test" is just a label used to reference it later when you tie it to the access list.

### Create an access-list

```bash
access-list 1 permit 192.168.0.0 0.0.0.255
```

This defines which internal IP's can use the Public IP pool test

* `0.0.0.255` is a wildcard mask (the inverse of a subnet mask) that essentially says "the first three octets must match 192.168.0, but the last octet can be anything."

### Assign pool and access rule to interface with nat statement

```bash
ip nat inside source list 1 pool test overload
```

This ties everything together — it tells Router 1 "take any traffic from inside sources that match **access-list 1** (the 192.168.0.0 devices) and translate their IP to an address from the **pool named test** (30.0.0.120) when going outside." The `overload` keyword is what makes it PAT specifically, allowing all those devices to share that single public IP by tracking each connection with a unique port number instead of needing a dedicated public IP per device.


