# Clinic VLAN Segmentation Lab

**Tier 1 — Network Security Engineering Portfolio**  
**Scenario:** Small outpatient clinic. One router, one switch. Basic segmentation from scratch.

---

## Overview

This lab builds foundational network segmentation for a single-building clinical environment using router-on-a-stick inter-VLAN routing. Three VLANs isolate clinical, administrative, and guest traffic at Layer 2. All VLANs route through a single router subinterface setup, confirming reachability before access control is introduced in later tiers.

At this stage, traffic flows freely between VLANs by design — the objective is mechanics first. Tier 2 introduces ACLs to lock down GUEST-to-CLINICAL access.

---

## Topology

```
                ┌─────────────────────┐
                │   R1  (Cisco 2911)  │
                │  G0/1.10 → VLAN 10  │
                │  G0/1.30 → VLAN 30  │
                │  G0/1.40 → VLAN 40  │
                │  G0/1.99 → NATIVE   │
                └──────────┬──────────┘
                           │ 802.1Q Trunk
                           │ Native VLAN 99
                           │ DTP Disabled
                ┌──────────┴──────────┐
                │   SW1 (Cisco 2960)  │
                └──┬────┬────┬────┬───┘
                  F0/1 F0/2 F0/3 F0/4
                  V10  V10  V30  V40
                   │    │    │    │
                  PC1  PC2  PC3  PC4
               CLINICAL  ADMIN  GUEST
```

---

## VLAN Design

| VLAN | Name     | Subnet          | Gateway      | Purpose                        |
|------|----------|-----------------|--------------|--------------------------------|
| 10   | CLINICAL | 10.10.10.0/24   | 10.10.10.1   | Patient systems, clinical data |
| 30   | ADMIN    | 10.10.30.0/24   | 10.10.30.1   | Administrative workstations    |
| 40   | GUEST    | 10.10.40.0/24   | 10.10.40.1   | Visitor/guest network          |
| 99   | NATIVE   | —               | —            | Native VLAN (no IP, no route)  |
| 999  | DEAD     | —               | —            | Unused port parking            |

---

## Security Decisions Made at Tier 1

Even at an entry level, the following hardening was applied intentionally:

**Native VLAN not VLAN 1**  
VLAN 99 is configured as the native VLAN on both the switch trunk port and the router subinterface. VLAN 1 carries no traffic. This eliminates VLAN 1 as an attack surface and removes the default native VLAN used in double-tagging (VLAN hopping) attacks.

**Native VLAN subinterface has no IP**  
`G0/1.99` exists on R1 with `encapsulation dot1Q 99 native` but `no ip address`. Untagged frames arriving on the trunk have somewhere to land but cannot be routed anywhere. They are effectively dropped.

**DTP disabled on trunk**  
`switchport nonegotiate` prevents the switch from participating in Dynamic Trunking Protocol negotiation. A rogue device cannot negotiate a trunk and gain access to all VLANs.

**Explicit allowed VLAN list**  
The trunk only carries VLANs 10, 30, 40, and 99. No implicit VLAN 1 traversal.

**Unused ports assigned to DEAD VLAN and shutdown**  
All 20 unused FastEthernet ports and the unused GigabitEthernet port are assigned to VLAN 999 and administratively shut down. VLAN 1 holds no ports.

**Access ports explicitly hardened**  
All PC-facing ports use `switchport mode access` explicitly rather than relying on the default dynamic auto mode, preventing unauthorized trunk negotiation.

---

## Lab Objectives

- [x] Create VLANs 10, 30, 40 with names
- [x] Assign access ports to correct VLANs
- [x] Configure trunk with explicit VLAN list and native VLAN 99
- [x] Configure router-on-a-stick subinterfaces
- [x] Verify inter-VLAN routing with ping
- [x] Harden unused ports with DEAD VLAN 999
- [x] Disable DTP on trunk

---

## Verification

### VLAN Table


<img width="672" height="211" alt="VLAN VERIFICATION" src="https://github.com/user-attachments/assets/b591db52-f039-4b76-9e03-1adcfd6c3991" />

### Routing Table

<img width="672" height="211" alt="SHOW SUBNETS VIA SUB INT" src="https://github.com/user-attachments/assets/46355fb7-42f0-49dc-9172-49d7ac5fdd49" />

All three subnets appear as directly connected routes via their respective subinterfaces. No static or dynamic routing required — router-on-a-stick handles inter-VLAN forwarding natively.

### Cross-VLAN Routing Proof

<img width="672" height="505" alt="ROUTING ACROSS SUBNETS" src="https://github.com/user-attachments/assets/0908d341-ffe0-45b9-822a-fda8499696fd" />

PC4 (GUEST, 10.10.40.10) pings PC1 (CLINICAL, 10.10.10.10). TTL=127 confirms the packet was routed through R1 (Windows default TTL 128, decremented by 1 hop).

### Full Topology

<img width="965" height="764" alt="TOPOLGY OVERVIEW" src="https://github.com/user-attachments/assets/e0e76cbe-d479-47a7-ad84-40220d7e2891" />

---

## Key Commands Reference

**Switch verification:**
```
show vlan brief
show interfaces trunk
show interfaces status
```

**Router verification:**
```
show ip route
show interfaces G0/1.10
show interfaces G0/1.30
show interfaces G0/1.40
```

---

## Files

```
clinic-vlan-segmentation-lab/
├── README.md
├── configs/
│   ├── SW1-config.txt
│   └── R1-config.txt
├── diagrams/
│   └── topology.txt
└── screenshots/
    ├── TOPOLOGY_OVERVIEW.png
    ├── VLAN_VERIFICATION.png
    ├── SHOW_SUBNETS_VIA_SUB_INT.png
    └── ROUTING_ACROSS_SUBNETS.png
```

---

## What I Learned

Router-on-a-stick works because the router treats each subinterface as a separate logical interface bound to a specific VLAN tag. When a frame arrives tagged VLAN 10, only `G0/1.10` processes it. The router then makes a routing decision and forwards it out the appropriate subinterface — re-tagging it for the destination VLAN before it hits the trunk.

The native VLAN concept matters more than it looks. The switch sends native VLAN traffic untagged. If the router has no subinterface configured to handle untagged frames, that traffic gets dropped or misprocessed. Creating `G0/1.99` with the `native` keyword and no IP address gives untagged traffic a landing zone that leads nowhere — a deliberate dead end.

The bigger takeaway: security decisions don't start at Tier 2. Every configuration choice has a security implication, even at entry level. VLAN 1 neutralization, DTP disablement, and explicit trunk lists are habits, not extras.

---

## What's Next — Tier 2

Tier 2 introduces ACLs to enforce segmentation. GUEST will be denied access to CLINICAL. ADMIN will retain full access. The topology stays the same — only policy changes.

---

## Tools Used

- Cisco Packet Tracer 8.x
- Cisco 2911 Router (IOS 15.1)
- Cisco 2960 Switch (IOS 15.0)

---

## Author

**Mr-Butcher** — Network Security & Platform Engineering Portfolio  
CCNA certified | Security+ in progress | RHCSA planned

*Part of a three-tier clinic network series escalating from basic segmentation to enforced access control to full security monitoring.*
