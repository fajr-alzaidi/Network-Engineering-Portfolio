# Lab 05: Access Control List (ACL)

**Goal:** Block the branch network from HR while keeping access to IT.

- Extended ACL 100 applied inbound on R2 G0/0
- Deny 192.168.30.0/24 to 192.168.10.0/24
- Permit all other traffic

## Topology
![Topology](topology.png)

## ACL
![ACL](acl-config.png)

## Ping test
HR is blocked, IT is reachable.

![Ping](ping-test.png)