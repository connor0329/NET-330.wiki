# Lab 

We will be adding a server directly to the East-Core-Switch on the Mgmt VLAN (vlan 1)

## Server

The Server is on Management (VLAN 1) on the 10.5.10.0/24 Network

### IP Addresses 

Default Gateway 

<img width="461" height="167" alt="image" src="https://github.com/user-attachments/assets/bc5e41bf-9111-4e82-8ac2-a15ef1098358" />

IP

<img width="674" height="266" alt="image" src="https://github.com/user-attachments/assets/085b8e61-36a0-402d-8593-bd6659d3fa0a" />

### Configure East-Core-Switch Fast Ethernet port 0/3 as an access port on VLAN 1

#### Trunking 

```bash
enable
conf t 
vlan 1
name Management 
```

#### Routing 

```bash
interface vlan 1
ip address 10.5.10.1 255.255.255.0
no shutdown
```

The VLAN 1 interface is disabled (shutdown) by default which is why we have to run the command `no shutdown`


### Successful Ping 

<img width="1470" height="603" alt="image" src="https://github.com/user-attachments/assets/8a4eebf9-bc19-4fba-b06b-6a2e9265e7f4" />

