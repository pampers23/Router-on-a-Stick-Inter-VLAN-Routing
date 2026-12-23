# CCNA Lab: Router-on-a-Stick Inter-VLAN Routing

## Description

This lab demonstrates how to configure inter-VLAN routing using the Router-on-a-Stick method in Cisco Packet Tracer.

A single physical router interface is configured with multiple subinterfaces. Each subinterface handles traffic for a specific VLAN using IEEE 802.1Q encapsulation.

The goal is to allow devices in different VLANs and IP subnets to communicate through a router.

## Objectives

- Create and configure VLANs.
- Assign switch access ports to their respective VLANs.
- Configure an 802.1Q trunk between the switch and router.
- Configure router subinterfaces for each VLAN.
- Assign IP addresses, subnet masks, and default gateways to PCs.
- Verify inter-VLAN communication using ping tests.

## Network Topology

**Devices:**
- 1 Cisco 2911 Router (R1)
- 1 Cisco 2960 Switch (SW1)
- 4 PCs (PC-HR, PC3, PC-FIN, PC-IT)

**Connections:**
- R1 GigabitEthernet0/0 ↔ SW1 GigabitEthernet0/1 (Trunk)
- PC-HR ↔ SW1 FastEthernet0/1
- PC-FIN ↔ SW1 FastEthernet0/2
- PC-IT ↔ SW1 FastEthernet0/3
- PC3 ↔ SW1 FastEthernet0/4

## VLAN Configuration

| VLAN ID | Department | Switch Ports |
|---|---|---|
| 10 | HR | Fa0/1, Fa0/4 |
| 20 | FINANCE | Fa0/2 |
| 30 | IT | Fa0/3 |

## IP Addressing Table

| Device | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---:|---|---|---|
| PC-HR | 10 | 192.168.10.10 | 255.255.255.192 | 192.168.10.1 |
| PC3 | 10 | 192.168.10.11 | 255.255.255.192 | 192.168.10.1 |
| PC-FIN | 20 | 192.168.10.70 | 255.255.255.224 | 192.168.10.65 |
| PC-IT | 30 | 192.168.10.100 | 255.255.255.240 | 192.168.10.97 |

## Router Subinterface Configuration

| Subinterface | VLAN | IP Address | Subnet Mask |
|---|---:|---|---|
| G0/0.10 | 10 | 192.168.10.1 | 255.255.255.192 |
| G0/0.20 | 20 | 192.168.10.65 | 255.255.255.224 |
| G0/0.30 | 30 | 192.168.10.97 | 255.255.255.240 |

### R1 Configuration

```cisco
enable
configure terminal

interface gigabitEthernet 0/0
no shutdown
exit

interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.192
no shutdown
exit

interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.10.65 255.255.255.224
no shutdown
exit

interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 192.168.10.97 255.255.255.240
no shutdown
exit

end
```

## Switch Configuration

### Create VLANs

```cisco
enable
configure terminal

vlan 10
name HR
exit

vlan 20
name FINANCE
exit

vlan 30
name IT
exit
```

### Configure Access Ports

```cisco
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit

interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
exit

interface fastEthernet 0/3
switchport mode access
switchport access vlan 30
exit

interface fastEthernet 0/4
switchport mode access
switchport access vlan 10
exit
```

### Configure Trunk Port

```cisco
interface gigabitEthernet 0/1
switchport mode trunk
end
```

## Verification Commands

### Verify VLANs

```cisco
show vlan brief
```

Confirmed:
- VLAN 10: HR
- VLAN 20: FINANCE
- VLAN 30: IT

### Verify Trunk

```cisco
show interfaces trunk
```

Confirmed:
- GigabitEthernet0/1 was trunking.
- Encapsulation: 802.1Q.
- VLANs 10, 20, and 30 were active and forwarding.

### Verify Router Interfaces

```cisco
show ip interface brief
```

Confirmed all three router subinterfaces were up/up.

## Connectivity Testing

| Source | Destination | VLAN Communication | Result |
|---|---|---|---|
| PC-HR | PC-FIN | VLAN 10 → VLAN 20 | PASS |
| PC-HR | PC-IT | VLAN 10 → VLAN 30 | PASS |
| PC-FIN | PC-IT | VLAN 20 → VLAN 30 | PASS |

All three ping tests received 4 out of 4 replies with 0% packet loss.

## Key Learnings

1. VLANs logically separate devices into different broadcast domains.
2. Access ports connect end devices to a specific VLAN.
3. Trunk ports carry traffic from multiple VLANs.
4. IEEE 802.1Q identifies VLAN traffic using VLAN tags.
5. Router subinterfaces allow one physical router interface to route traffic between multiple VLANs.
6. Default gateways allow devices to communicate with destinations outside their local subnet.
7. Router-on-a-Stick enables inter-VLAN communication without requiring a separate physical router interface for every VLAN.

## Lab Result

**Successfully completed.**

Configured VLANs 10, 20, and 30 and established inter-VLAN communication through Router-on-a-Stick using a Cisco 2911 router and Cisco 2960 switch in Packet Tracer.

## Files

- `Day-16-Router-on-a-Stick-Lab.pkt` — Packet Tracer topology and configuration.
- `README.md` — Lab documentation.
