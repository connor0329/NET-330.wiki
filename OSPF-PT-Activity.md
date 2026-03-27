# Lab

OSPF is a protocol that routers use to automatically learn about all the other networks they aren't directly connected to. Instead of you manually telling every router how to reach every other network, you just turn on OSPF and the routers talk to each other, share what networks they know about, and figure out the best paths on their own. In this assignment, we have four routers that each only know about the networks plugged directly into them — for example, West-Router4 knows about the West PC network and its link to the Data Center router, but it has no idea how to reach the East PC side. By enabling OSPF on all four routers and telling each one to advertise its directly connected networks, they all share that information with each other so that every router ends up with a complete map of the whole network. That's what allows the East PC and West PC — which are on completely separate networks connected through multiple routers — to actually reach each other with a ping.

<img width="611" height="126" alt="image" src="https://github.com/user-attachments/assets/a99491b1-a2e6-4b5f-99fd-13a5db07be2e" />

<img width="742" height="490" alt="image" src="https://github.com/user-attachments/assets/2eb10a2b-80aa-4a16-b80a-e5a92d9d456c" />

# Network Assignments for PCs

**East-PC:**

* IP: `10.5.20.2` | Mask: `255.255.255.0` | Gateway: `10.5.20.1`

**West-PC:**

IP: `10.5.40.2` | Mask: `255.255.255.0` | Gateway: `10.5.40.1`

