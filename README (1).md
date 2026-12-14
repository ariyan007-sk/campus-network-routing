# Campus Network with Inter-Department Routing

A Computer Networks Project Based Learning (PBL) design for Cisco Packet Tracer. Each department has its own VLAN and subnet, and one router provides controlled communication between them.

![Network topology](images/topology.png)

## Features
- VLANs with 802.1Q trunking
- Inter-VLAN routing (router-on-a-stick)
- DHCP for user departments
- Internet access using a default route and NAT/PAT
- Extended ACLs to restrict Library and Management access

## VLAN and IP plan
| VLAN | Name | Network | Gateway |
|---|---|---|---|
| 10 | CSE | 192.168.10.0/24 | 192.168.10.1 |
| 20 | ECE | 192.168.20.0/24 | 192.168.20.1 |
| 30 | ADMIN | 192.168.30.0/24 | 192.168.30.1 |
| 40 | LIBRARY | 192.168.40.0/24 | 192.168.40.1 |
| 50 | SERVERS | 192.168.50.0/24 | 192.168.50.1 |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 |
| 999 | NATIVE | unused | none |

## Devices
2 x Router 2911, 6 x Switch 2960, 9 PCs, 3 servers (Web, ERP, DNS).

## How to run
1. Place and cable the devices as described in [docs/Build_Guide.txt](docs/Build_Guide.txt).
2. Paste each file from `configs/` into the CLI of the matching device (switches first, then R1, then ISP).
3. Set the PCs to DHCP and give the servers and Mgmt-PC their static IPs.
4. Run the tests below.

## Expected test results
| Test | Expected |
|---|---|
| CSE PC pings ECE PC | Success |
| Library PC opens web server in browser | Success |
| Library PC pings Admin PC | Fails |
| Any user PC pings 8.8.8.8 | Success |
| CSE PC pings 192.168.99.11 | Fails |

The full test plan is in Section 9 of the [project report](docs/Project_Report.pdf).

## Repository structure
    configs/         device configurations
    docs/            report and build guide
    images/          topology diagram
    packet-tracer/   Packet Tracer file

## Limitations and future scope
The single router link is a bottleneck and a single point of failure. Future work: Layer-3 switch, OSPF, HSRP, EtherChannel, wireless and IPv6.

## Team
| Name | Roll |
|---|---|
| Amartya Bhattacharjee | 397 |
| Ariyan Sk | 406 |
| Vivek Kumar | 405 |
| Prem Kumar | 413 |
| Mewanlambok Syiemlieh | 417 |

B.Tech, Computer Science & Engineering, Brainware University
