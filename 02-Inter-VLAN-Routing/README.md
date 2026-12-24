# Lab 02: Inter-VLAN Routing (Router-on-a-Stick)

**Goal:** Allow HR (VLAN 10) and IT (VLAN 20) to communicate through one router.

- R1 G0/0.10: 192.168.10.1/24
- R1 G0/0.20: 192.168.20.1/24
- Trunk: SW1 Gi0/2 to R1 G0/0

## Topology
![Topology](topology.png)

## Router interfaces
![Router config](router-config.png)

## Ping test
HR can now reach IT.
![Ping test](ping-test.png)
