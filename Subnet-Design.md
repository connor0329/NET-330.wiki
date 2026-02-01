# Lab

## Design a Network for 10.5.0.0/16 for the table below

[NET 330 Week 2 Subnetting.pptx](https://github.com/user-attachments/files/24840298/NET.330.Week.2.Subnetting.pptx)

<img width="337" height="162" alt="image" src="https://github.com/user-attachments/assets/0e4cc870-4606-4eaf-9206-72329b0e1966" />

### Completed Network

<img width="776" height="178" alt="image" src="https://github.com/user-attachments/assets/ebb0b70f-d6b6-400c-a90d-b2e6e105d6ba" />


## Configure the Network in Packet Tracer

### Switch (Edge) Configuration 

* Add vlans to the vlan database

All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 

<img width="706" height="399" alt="image" src="https://github.com/user-attachments/assets/67b82928-06ae-47dd-92dd-8c23fe6f0ff9" />

<img width="311" height="56" alt="image" src="https://github.com/user-attachments/assets/ca513c46-dbf6-4ee6-8b8d-4222117f51f8" />

All edge switches assigned VLAN 110 (Student) on ports 13-20

<img width="698" height="361" alt="image" src="https://github.com/user-attachments/assets/57b55d45-a7ba-447d-ab9d-83b414edc537" />

<img width="295" height="22" alt="image" src="https://github.com/user-attachments/assets/3cb6b4a4-c3e9-47ac-9b17-26b654d3e3d6" />

East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24

<img width="183" height="20" alt="image" src="https://github.com/user-attachments/assets/905292a4-59d8-45d7-85a1-b49860d65e91" />

<img width="285" height="60" alt="image" src="https://github.com/user-attachments/assets/6ceb01bd-9dd5-47fb-96f6-ca1eb15aa1b4" />

West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24

<img width="187" height="21" alt="image" src="https://github.com/user-attachments/assets/a58f0a17-ff97-4264-8851-4ed996aea0ae" />

<img width="285" height="23" alt="image" src="https://github.com/user-attachments/assets/8a5a3122-4e1a-45e6-8fb3-d3b6ed87f98a" />

### Configure End User Devices (PCs and Laptops)

Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)

<img width="697" height="310" alt="image" src="https://github.com/user-attachments/assets/f0074ff8-2ae9-4256-9fc1-f00ec9ed179c" />

<img width="496" height="350" alt="image" src="https://github.com/user-attachments/assets/a890632a-ac53-4408-8a18-198e89d47bd4" />

Assign Student PC's IP's from VLAN 110

<img width="703" height="309" alt="image" src="https://github.com/user-attachments/assets/22c17e41-c45e-438a-9256-dc669291cf8e" />

<img width="544" height="244" alt="image" src="https://github.com/user-attachments/assets/4bf297b5-32cb-463c-938c-729f12d8849e" />

Assign Lab PC's appropriate IP's

* Lab1

<img width="498" height="236" alt="image" src="https://github.com/user-attachments/assets/5fc8dd6e-5e46-454f-ba29-403aed8aa46f" />

<img width="526" height="119" alt="image" src="https://github.com/user-attachments/assets/d660cac7-c05e-4c3f-aed2-f6bef9b63ab0" />

* Lab2

<img width="496" height="241" alt="image" src="https://github.com/user-attachments/assets/bfb853f8-d3cd-41f7-bfa1-c4d63a9ab3e7" />

<img width="508" height="245" alt="image" src="https://github.com/user-attachments/assets/432a715e-ac69-4d54-8529-da7c676e797c" />


### Connect Devices to Edge Switch

* Use Copper Straight Through Wire 
* Connect the FacStaff PCs to FastEthernet ports 4-12 (VLAN 100)
* Connect the Student PCs to FastEthernet ports 13-20 (VLAN 110)
* Assign the Lab PCs to FastEthernet ports 21-24 on the East (VLAN 130) and West Edge Switches (VLAN 140)
   * Lab1 VLAN 130
   * Lab2 VLAN 140

<img width="1396" height="476" alt="image" src="https://github.com/user-attachments/assets/7935f568-f54a-40dd-8f22-7cc2c12c4937" />


### Configure Trunking

Add vlans 100, 110, 130, and 140 to the vlan database on Core Switches

<img width="324" height="139" alt="image" src="https://github.com/user-attachments/assets/10865b95-5a7d-4cf3-8b4b-eaf8489927d9" />

Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate vlans

<img width="373" height="34" alt="image" src="https://github.com/user-attachments/assets/f20dd0d3-2558-43e1-9b4d-5d370a64f57f" />

Configure trunk ports for Edge switches

* Each switch must allow the respective VLANS
   * If the East Edge switch is connected to the Student (VLAN 110) and FacStaff (VLAN 100) PCs both VLAN 100 and 110 most be allowed via the FastEthernet 0/1 interface
   * If a Lab1 (VLAN 130) or Lab2 (VLAN 140) PC is also connected to said switch the respective VLANs must also be allowed 

### Connect Edge Switches to Core

* Use Copper Crossover cables for the connection between the "Edge Switches" and "Core Switches"
* Use the FastEthernet 0/1 interface on each "Edge Switches" to connect to either FastEthernet 0/1 or 0/2 on the "Core Switches"
   * FastEthernet 0/1 on the "Edge Switches" are the interfaces that use trunking to combine specific VLANs
   * FastEthernet 0/1 or 0/2 on the "Core Switches" are the interfaces that use trunking to combine all the VLANs

<img width="1260" height="462" alt="image" src="https://github.com/user-attachments/assets/0cfc18d9-a9b4-4810-8de6-d3f6d3b71f65" />

### Enable routing on the the East-Core Switch

Assign the router addresses from the table in [Step 1](#completed-network)

VLAN 100

```bash
enable
conf t
ip routing 
interface vlan 100
ip address 10.5.11.1 255.255.255.0
```

VLAN 110

```bash
interface vlan 110
ip address 10.5.8.1 255.255.254.0
```

VLAN 130

```bash
interface vlan 130 
ip address 10.5.12.1 255.255.255.192
```

VLAN 140

```bash
interface vlan 140
ip address 10.5.12.65 255.255.255.192
```

### Configure Gigabit Ethernet 0/1 on both East and West core switches as trunk ports for defined vlans

<img width="337" height="48" alt="image" src="https://github.com/user-attachments/assets/708af586-557d-4b5a-8b64-c664905f8169" />

* Connect them using Copper Crossover cables 

