# Network Protocols — My Notes

**Platform:** LetsDefend
**Status:** 100% complete on December 22, 2026, including the final quiz

## Lessons completed

- Introduction to Network Protocols
- Transmission Control Protocol (TCP) — parts 1 and 2
- User Datagram Protocol (UDP)
- Domain Name System (DNS) — parts 1 and 2
- Telnet
- Final quiz

## Key ideas I learned

### TCP

- Connection-oriented: it sets up a connection first with the three-way handshake (SYN, SYN-ACK, ACK).
- Reliable and ordered: lost packets are resent, and data arrives in order.
- Used where correctness matters, for example web (HTTP/HTTPS), email, and file transfer.
- For a defender, unusual ports, repeated connection attempts, and scanning patterns in TCP traffic are important signals.

### UDP

- Connectionless: no handshake, packets are just sent.
- Fast but not guaranteed: no resending and no ordering.
- Used where speed matters more than perfection, for example DNS queries, streaming, and voice.
- For a defender, DNS over UDP is a common place to hide data exfiltration and command-and-control traffic, so query patterns matter.

### DNS

- Translates domain names into IP addresses, like a phone book for the internet.
- Common record types: A (IPv4 address), AAAA (IPv6 address), CNAME (alias), MX (mail server), TXT (text data).
- For a defender, newly registered domains, very long subdomains, and high volumes of TXT queries can be signs of tunneling or malware communication.

### Telnet

- An old remote-login protocol that sends everything, including passwords, in plain text.
- Because it is not encrypted, SSH replaced it for secure remote access.
- Seeing Telnet traffic on a modern network is a red flag worth investigating.

## My takeaway

Protocols are not just theory. Every alert about traffic, DNS, or a strange port makes more sense when I know how the protocol is supposed to behave normally.
