# Two-Branch Network Lab (Cairo & Alexandria)

A network infrastructure lab built using Cisco Packet Tracer to simulate a network connecting two office branches: Cairo and Alexandria.

## Network Design

- Two branches, each containing a router, a switch, a server, and 3 PCs.
- Three VLANs in each branch:
  - VLAN 10: IT
  - VLAN 15: HR
  - VLAN 20: Sales
- Router-on-a-Stick configuration to enable Inter-VLAN Routing using a single physical router interface.
- Static Routing between the two branch routers.
- DHCP services to automatically assign IP configuration to client devices.
- DHCP Relay to forward DHCP requests across different networks.
- DNS configuration to resolve internal website names to IP addresses.
- Extended ACLs to isolate VLANs from each other inside each branch, allowing only DHCP, DNS, and HTTP traffic.
- Switch security configuration, including Port Security and disabling unused ports.

## IP Addressing

All LAN subnets use a /24 subnet mask (255.255.255.0).

| Branch | VLAN | Subnet | Gateway | DNS |
|---|---|---|---|---|
| Cairo | 10 - IT | 192.168.1.0/24 | 192.168.1.1 | 192.168.1.2 |
| Cairo | 15 - HR | 192.168.2.0/24 | 192.168.2.1 | 192.168.1.2 |
| Cairo | 20 - Sales | 192.168.3.0/24 | 192.168.3.1 | 192.168.1.2 |
| Alexandria | 10 - IT | 192.168.4.0/24 | 192.168.4.1 | 192.168.4.2 |
| Alexandria | 15 - HR | 192.168.5.0/24 | 192.168.5.1 | 192.168.4.2 |
| Alexandria | 20 - Sales | 192.168.6.0/24 | 192.168.6.1 | 192.168.4.2 |

### Router-to-Router Link

- Network: 192.168.20.0/24
- Router0: 192.168.20.2
- Router2: 192.168.20.1

## Testing & Verification

| Test | Expected Result | Actual Result |
|---|---|---|
| PC0 (Cairo) opens http://web.glx.com (Alexandria server) | Website loads | Passed |
| PC5 (Alexandria, HR) pings PC4 (Alexandria, IT) | Blocked by ACL | Passed (blocked) |
| PC5 (Alexandria, HR) pings PC0 (Cairo, IT) | Reply received | Passed |
| DHCP address assignment on client PCs | IP, gateway, and DNS assigned automatically | Passed |
| DNS name resolution (web.google.com, web.glx.com) | Names resolve to server IPs | Passed |

## Troubleshooting Scenario

**DNS Resolution Issue:**

The Alexandria website was initially inaccessible because its DNS A record contained an incorrect IP address.

- Incorrect IP: 192.68.4.2
- Correct IP: 192.168.4.2

Identified the typo in the DNS record and corrected it, restoring website access.

## Screenshots

### Network Topology
![Topology](screenshots/topology.png)

### Website Access via DNS (Cairo to Alexandria)
![Web Test](screenshots/web-test.png)

### ACL Test and Inter-Branch Connectivity (Alexandria HR)
![ACL Blocked](screenshots/acl-blocked.png)

- ping 192.168.1.10 (Cairo IT): succeeds, confirming inter-branch connectivity.
- ping 192.168.4.10 (Alexandria IT): blocked by the ACL on the router (Destination host unreachable).

## Repository Contents

- `two-branch-network-lab.pkt`: Packet Tracer project file (open it to explore and test).
- `configs/`: running-configs for routers and switches.
- `screenshots/`: topology and test results.

## Skills & Technologies

- Cisco Packet Tracer
- VLAN Configuration
- Access and Trunk Ports
- Router-on-a-Stick
- Inter-VLAN Routing
- Static Routing
- DHCP and DHCP Relay
- DNS Configuration
- Extended ACLs
- Switch Port Security
- Network Troubleshooting
