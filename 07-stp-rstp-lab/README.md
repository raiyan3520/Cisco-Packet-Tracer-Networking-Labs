# Enterprise Network Redundancy and Layer 2 Security using STP and RSTP

## Project Overview

This project demonstrates the implementation of a redundant Layer 2 network using Cisco Packet Tracer. The primary objective is to compare traditional Spanning Tree Protocol (STP) with Rapid Spanning Tree Protocol (RSTP), analyze network convergence during link failures, and implement Layer 2 protection mechanisms.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco Catalyst 2960 switches
- Cisco IOS CLI
- VLANs
- IEEE 802.1Q Trunking
- PVST+
- Rapid PVST+
- PortFast
- BPDU Guard
- ICMP connectivity testing

## Network Topology

The network consists of three switches connected in a redundant triangular topology and four end devices distributed across two VLANs.

![Network Topology](screenshots/topology.png)

| Device | Function |
|---|---|
| SW1 | Primary root bridge |
| SW2 | Secondary root bridge and access switch |
| SW3 | Access switch |
| PC0–PC3 | End devices |

## VLAN Configuration

| VLAN | Department |
|---|---|
| 10 | IT |
| 20 | HR |

Both VLANs were created on all three switches. Trunk links were established between the switches to carry traffic belonging to multiple VLANs.

## Root Bridge Configuration

SW1 was configured as the primary root bridge for VLANs 10 and 20, while SW2 was configured as the secondary root bridge.

SW1:

```cisco
spanning-tree vlan 10,20 root primary
```

SW2:

```cisco
spanning-tree vlan 10,20 root secondary
```

## Traditional STP Failure Testing

Traditional STP was configured and verified using:

```cisco
spanning-tree mode pvst
show spanning-tree vlan 10
```

A continuous ICMP ping was initiated between two hosts in VLAN 10. The root port on SW3 was then manually shut down to simulate a link failure.

Before the failure, SW3 used GigabitEthernet0/1 as its root port, while GigabitEthernet0/2 was blocking.

![STP Before Failure](screenshots/stp-before-failure.png)

After the failure, GigabitEthernet0/2 transitioned to forwarding and became the new root port.

![STP After Failure](screenshots/stp-after-failure.png)

The total root path cost increased from 4 to 8.

The observed connectivity interruption was approximately 50 seconds, with eight lost ICMP packets.

![STP Ping Test](screenshots/stp-ping-test.png)

## Rapid STP Implementation

Rapid PVST+ was enabled on all three switches using:

```cisco
spanning-tree mode rapid-pvst
```

The same link failure experiment was repeated to evaluate RSTP convergence.

The alternate port successfully transitioned to the root port without any observed ICMP packet loss.

![RSTP After Failure](screenshots/rstp-after-failure.png)

![RSTP Ping Test](screenshots/rstp-ping-test.png)

## STP vs. RSTP Experimental Results

| Metric | Traditional STP | Rapid STP |
|---|---|---|
| Observed interruption | Approximately 50 seconds | No detectable interruption |
| Lost ICMP packets | 8 | 0 |
| Automatic failover | Successful | Successful |
| Root path cost before failure | 4 | 4 |
| Root path cost after failure | 8 | 8 |

The results demonstrate the faster convergence capability of RSTP within the simulated network.

The exact RSTP convergence time was not measured. Zero observed packet loss does not necessarily mean zero convergence time.

## PortFast and BPDU Guard

PortFast and BPDU Guard were configured on end-device-facing interfaces of SW2 and SW3.

```cisco
interface range fa0/1 - 2
 spanning-tree portfast
 spanning-tree bpduguard enable
```

![Security Configuration](screenshots/portfast-bpdu-guard-config.png)

PortFast allows edge ports to transition directly to forwarding, while BPDU Guard protects these ports against unexpected BPDU reception.

## BPDU Guard Failure Simulation

A temporary switch was connected to SW2's FastEthernet0/1 interface to simulate an unauthorized or accidental switch connection.

Upon receiving a BPDU, the protected interface entered an err-disabled state.

![BPDU Guard Violation](screenshots/bpdu-guard-err-disabled.png)

The remaining network interfaces continued operating normally.

## Interface Recovery

The temporary switch was removed and the original PC was reconnected. The affected interface was manually recovered using:

```cisco
interface fa0/1
 shutdown
 no shutdown
```

Connectivity was verified through ICMP testing. All four test packets were successfully received with zero packet loss.

![Successful Recovery](screenshots/bpdu-guard-recovery.png)

## Verification Commands

```cisco
show vlan brief
show interfaces trunk
show spanning-tree vlan 10
show spanning-tree vlan 20
show interfaces status
show running-config
show running-config | include spanning-tree
```

## Skills Demonstrated

- Layer 2 network design
- VLAN segmentation
- Trunk configuration
- Root bridge election
- STP and RSTP port role analysis
- Network redundancy and failover testing
- Network convergence analysis
- Layer 2 security configuration
- Err-disabled interface troubleshooting
- Network connectivity verification

## Conclusion

This project demonstrates how redundant Layer 2 networks can maintain connectivity during link failures while preventing switching loops. The experiments highlight the convergence advantages of RSTP and the importance of PortFast and BPDU Guard in protecting access-layer networks.

## Project File

The Cisco Packet Tracer project file is included in this repository for further inspection and experimentation.