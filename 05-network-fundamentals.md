# Network Fundamentals — My Notes

**Platform:** LetsDefend
**Status:** Completed, including the final quiz

## Lessons completed

- What is a Computer Network?
- Local Area Network (LAN)
- Wide Area Network (WAN)
- Network Devices
- The OSI Model
- TCP/IP Model
- Physical, Data Link, Network Layers
- IP Addressing
- MAC Addressing
- The Difference Between IP and MAC Address
- Transport Layer
- TCP
- UDP
- Application Layer
- Port Numbers
- Network Protocols
- Final quiz

## Key ideas I learned

### Network types and devices

- A computer network connects devices so they can share data and services.
- A **LAN** covers a small area such as a home or office, while a **WAN** connects networks over a large area; the internet is the largest WAN.
- Switches connect devices inside a local network, routers connect different networks, and firewalls filter traffic between them.

### OSI and TCP/IP models

- The **OSI model** splits networking into seven layers, from physical cables up to applications, which helps locate where a problem or attack sits.
- The **TCP/IP model** is the practical four-layer version used on the internet.
- For a defender, naming the layer makes alerts and packet captures much easier to read.

### Addressing

- An **IP address** identifies a device on a network and can change; a **MAC address** identifies its network hardware on the local network.
- IP addresses let routers deliver packets between networks, while MAC addresses deliver frames inside the local network.
- Unusual IP or MAC addresses in logs can be useful clues during an investigation.

### Transport and application layers

- **TCP** is connection-based and reliable: it checks delivery and resends lost data, which suits web and email traffic.
- **UDP** is connectionless and faster but does not guarantee delivery, which suits streaming and DNS lookups.
- **Port numbers** identify which service on a device traffic is meant for, and application-layer protocols are what users and attackers interact with directly.
- Knowing which ports and protocols are normal on a network helps a defender spot traffic that does not belong.

## My takeaway

Network fundamentals are the map behind every alert: addresses say who is talking, ports and protocols say what they are doing, and the layered models say where to look when something goes wrong.
