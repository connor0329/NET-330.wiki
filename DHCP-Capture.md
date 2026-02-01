# Lab


## Release and renew the current DHCP lease for your network interface


### Release

```bash
sudo nmcli device disconnect eth0
```

When you run this command, your computer contacts the DHCP server and says "I'm giving back this IP address," then it removes the IP configuration from your network interface. This essentially disconnects you from the network


### Renew 

```bash
sudo nmcli device connect eth0
```

Contacts your network's DHCP server to automatically obtain and configure an IP address, subnet mask, gateway, and DNS servers for that interface


### Inspect the Wireshark Capture 

<img width="1158" height="96" alt="image" src="https://github.com/user-attachments/assets/58d894a7-c6d1-4878-9c1d-8bf859af857a" />


#### How many DHCP packets were exchanged?

There were 2 total DHCP packets exchanged, the DHCP request and DHCP ACK


#### Identify the DHCP operation in each packet

1. DHCP Request (packet 50) -  Client (0.0.0.0) broadcasting a request to renew or obtain an IP address lease
2. DHCP ACK (packet 51) - Server (10.0.17.2) acknowledging and confirming the IP address assignment (10.0.17.37) to the client


#### What is the IP address of the DHCP Server?

10.0.17.2


#### In addition to an IP address, what other configuration information did the DHCP server provide

<img width="1163" height="516" alt="image" src="https://github.com/user-attachments/assets/1e0ffa87-6be6-4d1b-b172-81c2ee124839" />




