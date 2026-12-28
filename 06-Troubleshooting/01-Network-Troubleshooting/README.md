# Lab 10: Network Troubleshooting

Three simulated tickets: problem, diagnosis and fix.

## Ticket 1: IT user cannot reach department resources

**Cause:** Fa0/2 was assigned to VLAN 10.  
**Fix:** Moved it back to VLAN 20.

![Problem](t1-problem.png)
![Diagnosis](t1-diagnosis.png)
![Fix](t1-fix.png)

## Ticket 2: IT has no connectivity, HR works

**Cause:** VLAN 20 was not allowed on the trunk to R1.  
**Fix:** Added VLAN 20.

![Problem](t2-problem.png)
![Diagnosis](t2-diagnosis.png)
![Fix](t2-fix.png)

## Ticket 3: Branch is unreachable

**Cause:** Branch network missing from OSPF on R2.  
**Fix:** Added the network statement.

![Problem](t3-problem.png)
![Diagnosis](t3-diagnosis.png)
![Fix](t3-fix.png)