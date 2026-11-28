# Service Provider Network: BGP/MPLS L3VPN Troubleshooting

![Multi-AS BGP & MPLS L3VPN Lab](assets/banner.png)

Four Cisco router labs that build and repair multi-protocol routing, ending in a **multi-AS MPLS L3VPN** (AS 100 provider core; AS 65001 and AS 65002 customers) where customer sites in separate VRFs could not reach each other. Each lab was diagnosed with `show` commands, fixed, and verified with ping and traceroute.

## At a glance

| Lab | Scenario | Faults found and fixed | Verified |
|---|---|---|---|
| **4. MPLS L3VPN & BGP** | Customer VRFs cannot reach each other across the provider core | 3 (see below) | End-to-end VPN reachability; all BGP and OSPF sessions up and stable |
| 3. OSPF / IS-IS / BGP | Loopbacks missing; OSPF–IS-IS redistribution broken | 2 | 100% of connectivity tests passed |
| 2. OSPF / EIGRP | Multi-protocol reachability failures | 3 | Full connectivity between all routers |
| 1. OSPF path control | R1 must reach R6 via a set path; R6 must be blocked from R1's loopback and the R1–R3 network | Design task | Intended path confirmed by traceroute; filtered prefixes unreachable |

## Headline: restoring a broken MPLS L3VPN (Lab 4)

| Fault | Effect | Fix |
|---|---|---|
| PE–CE eBGP neighbor missing from the VRF on R3 | Customer routes never entered the VPN | Added the neighbor under the VRF address family |
| Route-map on R1 tagging routes with the `no-advertise` community | VPN routes were not carried over MP-BGP | Removed the route-map |
| Core OSPF adjacencies down | No LDP label distribution across the core | Restored the OSPF adjacencies so LDP could build labels |

**Result:** end-to-end VPN connectivity between customer sites, with every BGP and OSPF session established and stable.

## Other faults fixed

- **Lab 2:** OSPF area mismatch and stub misconfiguration on R4 (broke OSPF–EIGRP redistribution); OSPF blocked on R2 (no adjacency); wrong interface bandwidth inflating EIGRP metrics.
- **Lab 3:** loopbacks advertised in the wrong OSPF areas; OSPF–IS-IS redistribution configured with appropriate metrics.
- **Lab 1:** OSPF cost tuning for path selection; prefix lists and distribute-lists for route filtering; OSPF summarization.

## Troubleshooting method

1. Check adjacencies and sessions first: `show ip ospf neighbor`, `show bgp`.
2. Compare routing tables against the intended design: `show ip route`, per-VRF tables.
3. Look for the usual causes: area mismatches, missing network statements, and route filters or communities.
4. Fix one change at a time, then re-verify with ping and traceroute.

## Skills

BGP / eBGP, MP-BGP, MPLS, LDP, VRF, route-maps and BGP communities, OSPF (areas, stub, cost, summarization), EIGRP, IS-IS, route redistribution, prefix lists and distribute-lists, Cisco IOS.

## Files

| File | Contents |
|---|---|
| `LAB_1.pdf` | OSPF path control and route filtering |
| `LAB_2.pdf` | OSPF–EIGRP troubleshooting |
| `LAB_3.pdf` | OSPF–IS-IS redistribution and BGP troubleshooting |
| `Lab_4.pdf` | MPLS L3VPN and BGP fault recovery |

---
*Completed for TELE 5360, Internet Protocols and Architecture, Northeastern University (Spring 2025).*
