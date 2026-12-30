# Enterprise Network Project

**Version 1.0**

A small company network with a head office, a branch and a guest Wi-Fi, built in Cisco Packet Tracer.

| Network | Subnet | Gateway |
|---|---|---|
| HR (VLAN 10) | 192.168.10.0/24 | 192.168.10.1 |
| IT (VLAN 20) | 192.168.20.0/24 | 192.168.20.1 |
| Guest (VLAN 40) | 192.168.40.0/24 | 192.168.40.1 |
| Servers (VLAN 50) | 192.168.50.0/24 | 192.168.50.1 |
| Voice (VLAN 60) | 192.168.60.0/24 | 192.168.60.1 |
| Branch | 192.168.30.0/24 | 192.168.30.1 |

## Features
- VLANs, trunking and inter-VLAN routing
- DHCP, OSPF and NAT (PAT)
- Internal web server with DNS
- Guest Wi-Fi isolated by ACL
- Branch blocked from HR by ACL
- IP phones on a local voice VLAN
- Network printer
- SSH, port security, STP and EtherChannel

## Topology
![Topology](topology.png)

## Test results

### Guest Wi-Fi
![Guest](wifi-guest.png)

### Intranet
![Intranet](intranet.png)

### VoIP call
![VoIP](voip-call.png)

### Printer
![Printer](printer.png)

### Port security
![Security](security.png)

### EtherChannel
![EtherChannel](etherchannel.png)

### SSH
![SSH](ssh.png)

## Planned for Version 2
- Gateway redundancy using HSRP