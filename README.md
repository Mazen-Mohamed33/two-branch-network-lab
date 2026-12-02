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

## Troubleshooting

### Issue 1: No connectivity to the default gateway

- **Symptom:** PCs could not ping their default gateway.
- **Cause:** Cables were connected to the wrong ports.
- **Fix:** Reconnected the cables correctly and verified link status.

### Issue 2: PC4 received 0.0.0.0 as its default gateway from DHCP

- **Symptom:** PC4 obtained its address through DHCP but received 0.0.0.0 as the default gateway.
- **Cause:** The DHCP pool configuration was not set correctly (the default pool was being used).
- **Fix:** Corrected the DHCP pool settings so clients receive the proper default gateway.

### Issue 3: DHCP not working in VLAN 15 and VLAN 20

- **Symptom:** PCs in VLAN 15 (HR) and VLAN 20 (Sales) did not receive IP addresses from the DHCP server.
- **Cause:** An ACL on Router2 was blocking DHCP traffic between the router (acting as the DHCP relay) and the server, including the server's replies.
- **Fix:** Updated the ACL to permit the DHCP traffic between the relay and the server, while keeping all other inter-VLAN traffic blocked.

### Issue 4: Website not loading by name (DNS)

- **Symptom:** The Alexandria website did not open from the browser.
- **Cause:** The DNS A record contained a typo in the IP address (`192.68.4.2` instead of `192.168.4.2`).
- **Fix:** Corrected the A record, and the website became accessible.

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
