# Subnetting

**Goal:** Divide a network into smaller subnets to improve network organization and IP address management.

## Key Information

- Subnetting divides a large network into smaller networks.
- Subnet Mask identifies the network and host portions.
- CIDR notation represents the network prefix (e.g., /24, /26).
- Each subnet has a Network Address and Broadcast Address.
- Usable host addresses are assigned to devices.

## Practical Example

Original Network: 192.168.10.0/24

Divided into 4 subnets:

- Subnet 1: 192.168.10.0/26
- Subnet 2: 192.168.10.64/26
- Subnet 3: 192.168.10.128/26
- Subnet 4: 192.168.10.192/26

## Subnet Details

- Subnet Mask: 255.255.255.192
- Total Addresses per Subnet: 64
- Usable Host Addresses: 62