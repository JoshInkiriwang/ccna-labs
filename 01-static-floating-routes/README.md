# 01 - Static and floating static routes

**Exam domain (v2.0):** IP Routing | **Tool:** Cisco Packet Tracer

### Topology
![topology](Lab01_Topology.png)

| Link | Network |
|---|---|
| R1 Gi0/0 - R2 Gi0/0 | 10.0.12.0/30 |
| R1 Gi1/0 - R3 Gi1/0 | 10.0.13.0/30 |
| R2 Gi1/0 - R3 Gi0/0 | 10.0.23.0/30 |
| R1 Gi2/0 (PC1 LAN) | 192.168.1.0/24 |
| R3 Gi2/0 (PC3 LAN) | 192.168.3.0/24 |

- R = Router
- Gi = GigabitEthernet

## Goal 
Understand how static and floating static routes behaves, and what they cannot detect.

## Experiments

### A. Two static routes, same AD
- __Prediction:__ Both routes to 192.168.3.0/24 would be installed, since neither has a different AD
- __Result:__
```
R1#show ip route static 
S    192.168.3.0/24 [1/0] via 10.0.12.2
                    [1/0] via 10.0.13.2
```

### B. Floating static route (AD 200)
- **Prediction: **
- **Result: **

### C. Failover (shut Gi0/0 on R1)
- **Prediction: **
- **Result: **

### D. Asymmetric routing and blackhole
- **Result: **
- **Cause: **
- **How I read it: **

### Mistakes I made
- **Result: **
- **Result: **

## Lessons
- **Result: **
- **Result: **
- **Result: **

Configs are in ![/configs](/01-static-floating-routes/configs) (sanitized).
