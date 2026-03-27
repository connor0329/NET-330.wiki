# Lab

Foster 202 Company has two offices — one in Burlington and one in Montreal — connected to each other over a serial link. The Burlington side is the more complex of the two, using a multilayer switch to split local devices into two separate networks: one for regular users and one for the data center. The switch connects up to the Burlington router, which then sends traffic over the serial line to the Montreal router. Montreal is straightforward — just a router, a basic switch, and a laptop. All the routers and the multilayer switch run OSPF so they automatically share route information with each other, meaning any device on any part of the network can reach any other device without needing manually configured static routes.

<img width="583" height="381" alt="image" src="https://github.com/user-attachments/assets/b866d2d5-d23e-496b-9d20-fe272b5ecf0e" />


<img width="471" height="106" alt="image" src="https://github.com/user-attachments/assets/40686ea1-e1dd-4e57-b857-21d97d37e29a" />


## 