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
- __Cause:__ Same prefix and same AD (1), so IOS installs both and splits traffic between them.

### B. Floating static route (AD 200)
- __Prediction:__ Only the route via 10.0.12.2 would appear. The AD 200 route would stay hidden
- __Result:__
  ```
  R1#show ip route static 
  S    192.168.3.0/24 [1/0] via 10.0.12.2
  ```
- __Cause:__ The floating route has a higher AD, so it is only installed if the primary route disappears.

### C. Failover (shut Gi0/0 on R1)
- __Prediction:__ With the primary link down, the AD 200 route via 10.0.13.2 would be installed.
- __Result:__
  ```
  R1#show ip route static 
  S    192.168.3.0/24 [200/0] via 10.0.13.2
  ```
- __Cause:__ When the next hop of the AD 1 route became unreachable, IOS removed it from the table and the floating static route took over. After `no shutdown`, the floating route disappeared again.
  
### D. Asymmetric routing and blackhole
- __Setup:__ R1 and R3 each use R2 as the primary path (AD 1), and the direct R1-R3 link as a floating backup (AD 200). R2 has static routes to both LANs. Gi0/0 on R1 is shutdown.

  __D1. R3 with two routes of equal AD (no floating route)__
- __Prediction:__
- __Result:__ Ping from PC1 to PC3 alternated between replies and timeouts:
```
Reply from 192.168.3.2: bytes=32 time<1ms TTL=126
Request timed out.
Reply from 192.168.3.2: bytes=32 time<1ms TTL=126
Request timed out.
```
- __Cause:__ R3 had two AD 1 routes back to 192.168.1.0/24 and split replies between them. The replies sent through R2 were dropped because R2 had lost its route to R1

### Mistakes I made
- **Result: **
- **Result: **

## Lessons
- **Result: **
- **Result: **
- **Result: **

Configs are in ![/configs](/01-static-floating-routes/configs) (sanitized).
