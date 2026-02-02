# Lab


## DHCP Server Config

### VLAN 1 (DHCP Server) 

<img width="701" height="353" alt="image" src="https://github.com/user-attachments/assets/4ec5d98e-3c9f-4c3b-bbb3-a663a51c66bd" />

* Interface on 
* Default Gateway 10.5.10.1 (DHCP Server's Gateway)
* Change the Start Address to 100 in the last octet

### Create a Pool for each of your FacStaff, Student, Lab1, and Lab2 VLANs

Make sure to have the correct **Subnet Mask** and **Gateway**

Start address is up to you

#### FacStaff

<img width="689" height="378" alt="image" src="https://github.com/user-attachments/assets/f8b926e0-27b7-48d5-ba49-f0df478669e8" />

#### Student 

<img width="695" height="386" alt="image" src="https://github.com/user-attachments/assets/06f30b36-ee10-4dae-a244-a85890d28419" />

#### Lab1

<img width="685" height="377" alt="image" src="https://github.com/user-attachments/assets/cf295b6c-8386-45f3-ba25-6bfb3ef6cbf6" />

#### Lab2

<img width="697" height="391" alt="image" src="https://github.com/user-attachments/assets/76ddf4a8-0458-46a2-b36a-782cdfa83146" />


## DHCP Server Test

Add a workstation directly to East-Core-Switch on a VLAN1 interface (hint: any interface that hasn't been configured for VLANs will automatically be on VLAN 1)

<img width="1148" height="229" alt="image" src="https://github.com/user-attachments/assets/61976d35-fa50-4b99-97a5-0e235a9ebebf" />

Workstation will be able to get an IP address from the DHCP server after running `ipconfig /renew`


## Configure DHCP Relay

East-Core-Switch is the router for your VLANs. Remember - DHCP requests are broadcasts and cannot cross a router without help!
To get DHCP broadcasts from your user VLANs (100, 110, 130, 140), you need to tell the router to forward them to your DHCP server.

### VLAN 100, 110, 130, 140

```bash
interface [VLAN number]
ip helper-address 10.5.10.2
```
<img width="293" height="122" alt="image" src="https://github.com/user-attachments/assets/301e5350-3575-4e11-b64c-c1c46b6c4ddc" />

Just specify the VLAN interface and give it the IP address of the DHCP Server (10.5.10.2)


## Configure boxes to use DHCP

Go into the configuration on your Admin, Student, and Lab Workstations, Laptops and change the Gateway from static to DHCP

<img width="700" height="314" alt="image" src="https://github.com/user-attachments/assets/a1af66d5-0d22-42e0-9b47-0110691957c4" />

Do this for every machine
