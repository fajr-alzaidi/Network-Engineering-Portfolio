# Lab 01: VLAN Segmentation and 802.1Q Trunking

**Goal:** Separate HR and IT traffic across two switches.

- VLAN 10 (HR): 192.168.10.0/24
- VLAN 20 (IT): 192.168.20.0/24
- Trunk: SW1 Gi0/1 to SW2 Gi0/1

## Topology
![Topology](topology.png)

## Verification
![VLAN and trunk](vlan-trunk.png)

## Ping test
Same VLAN succeeds, different VLANs fail (no router).
![Ping test](ping-test.png)
