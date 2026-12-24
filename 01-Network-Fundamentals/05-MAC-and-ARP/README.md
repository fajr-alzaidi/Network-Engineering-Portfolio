# MAC Address and ARP

**Goal:** Understand how devices use MAC addresses and ARP to communicate within a local network.

## Key Information

- MAC Address: A physical address assigned to a network interface.
- MAC Address: 48 bits, usually written in hexadecimal format.
- ARP (Address Resolution Protocol): Maps an IPv4 address to a MAC address.
- ARP Table: Stores learned IP-to-MAC address mappings.
- Switches use MAC addresses to forward Ethernet frames.
- Routers use ARP to identify the MAC address of a next-hop device on a local network.

## Practical Example

When PC1 communicates with PC2 on the same LAN:

- PC1 checks its ARP table for PC2's MAC address.
- If the entry is missing, PC1 sends an ARP Request.
- PC2 replies with its MAC address.
- PC1 stores the mapping in its ARP table.
- PC1 sends Ethernet frames to PC2.

## Verification

- Command: `arp -a`
- Displays learned IP-to-MAC address mappings.