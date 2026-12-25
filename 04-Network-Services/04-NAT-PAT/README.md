# Lab 06: NAT (PAT)

**Goal:** Let all internal networks reach the internet using one public IP.

- Outside: R1 G0/2 (203.0.113.1/30)
- PAT overload for 192.168.0.0/16
- Default route shared through OSPF

## Topology
![Topology](topology.png)

## NAT translations
![NAT](nat-table.png)

## Ping test
![Ping](ping-test.png)