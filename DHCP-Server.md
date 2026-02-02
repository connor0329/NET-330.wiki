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

Add a workstation directly to East-Core-Switch on VLAN1

<img width="1148" height="229" alt="image" src="https://github.com/user-attachments/assets/61976d35-fa50-4b99-97a5-0e235a9ebebf" />

Workstation will be able to get an IP address from the DHCP server after running `ipconfig /renew`
