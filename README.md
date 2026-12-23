# Small Office Network Lab (Cisco Packet Tracer)

A small office network built and configured in Cisco Packet Tracer: a router, a switch, a server, and four PCs split into Staff and Guest VLANs. It covers static and DHCP addressing, DNS, VLAN segmentation, and inter-VLAN routing (router-on-a-stick), and documents the problems I ran into while building it.

## Topology

```
                  R1 (Cisco 2911)
             Gi0/1.10 = 192.168.10.1
             Gi0/1.20 = 192.168.20.1
                       |
                  Gi0/1 (trunk)
                       |
                  Fa0/1 (trunk)
              SW1 (Cisco 2960-24TT)
   Fa0/2      Fa0/3     Fa0/4     Fa0/5     Fa0/6
   Server0     PC0       PC1       PC2       PC3
   VLAN 10    VLAN 10   VLAN 10   VLAN 20   VLAN 20
```

All links are copper straight-through cables.

## Addressing plan

| Network | VLAN | Subnet | Gateway | Devices |
|---|---|---|---|---|
| Staff | 10 | `192.168.10.0/24` | `192.168.10.1` | Server0, PC0, PC1 |
| Guest | 20 | `192.168.20.0/24` | `192.168.20.1` | PC2, PC3 |

| Device | Address | How assigned |
|---|---|---|
| R1 Gi0/1.10 | `192.168.10.1/24` | Static (Staff gateway) |
| R1 Gi0/1.20 | `192.168.20.1/24` | Static (Guest gateway) |
| Server0 | `192.168.10.10/24` | Static (DNS and web server) |
| PC0, PC1 | `192.168.10.100` and up | DHCP |
| PC2, PC3 | `192.168.20.100` and up | DHCP |

## What I configured

### 1. Router interface and static addressing
Brought up the router's LAN interface and gave the server a static address and default gateway. Verified with `show ip interface brief` and a ping from the server to the gateway.

### 2. DHCP
Created two pools on R1, one per VLAN. Cisco pools work by excluding addresses, so I excluded `.1` to `.99` (router, server, and reserved space) and `.201` to `.254`, leaving `.100` to `.200` to hand out. Each pool also gives clients the default gateway and the DNS server.

```
ip dhcp excluded-address 192.168.10.1 192.168.10.99
ip dhcp excluded-address 192.168.10.201 192.168.10.254
ip dhcp excluded-address 192.168.20.1 192.168.20.99
ip dhcp excluded-address 192.168.20.201 192.168.20.254

ip dhcp pool LAN-POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.10

ip dhcp pool GUEST-POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.10.10
```

### 3. DNS
Enabled the DNS service on Server0 and added an A record mapping `intranet.lab` to `192.168.10.10`. DHCP hands every client this server as its DNS server. Verified with `ping intranet.lab`, `nslookup`, and the server's web page loading by name in a browser.

### 4. VLANs
Created VLAN 10 (STAFF) and VLAN 20 (GUEST) on the switch and assigned ports as access ports:

```
vlan 10
 name STAFF
vlan 20
 name GUEST

interface range fastEthernet 0/1 - 4
 switchport mode access
 switchport access vlan 10
interface range fastEthernet 0/5 - 6
 switchport mode access
 switchport access vlan 20
```

Before connecting the VLANs, I tested the isolation: PC2 and PC3 could reach each other but not Staff devices, even though everything shares one switch.

### 5. Inter-VLAN routing (router-on-a-stick)
Turned the switch-to-router link into a trunk, and gave the router one subinterface per VLAN, each acting as that VLAN's gateway.

Switch:
```
interface fastEthernet 0/1
 switchport mode trunk
```

Router:
```
interface gigabitEthernet 0/1
 no ip address
 no shutdown

interface gigabitEthernet 0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface gigabitEthernet 0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

## Verification

| Test | Result |
|---|---|
| Server0 pings R1 (`192.168.10.1`) | 4/4 replies |
| All four PCs receive DHCP addresses | Yes (`.100` to `.103` before VLAN split; Guest PCs re-leased from the Guest pool after inter-VLAN routing) |
| `ping intranet.lab` from a PC | Resolves to `192.168.10.10`, 4/4 replies |
| PC2 to PC3 (same VLAN, before routing) | Works |
| PC2 to PC0 (cross-VLAN, before routing) | Blocked, as expected |
| PC2 to PC0 and Server0 (after routing) | Works; first ping times out while ARP resolves, then replies |
| `tracert 192.168.10.10` from PC2 | Hop 1 `192.168.20.1`, hop 2 `192.168.10.10` |
| `ping intranet.lab` from the Guest VLAN | Resolves, 4/4 replies |

The TTL on cross-VLAN replies was 127: Windows PCs start at 128 and each router hop subtracts one, which confirms the traffic passed through exactly one router.

## Problems I ran into while building

| Problem | Cause | Fix |
|---|---|---|
| Router links showed red triangles after cabling | Router interfaces are administratively shut down by default | Configured the interface and ran `no shutdown` |
| Server was cabled to the router instead of the switch | Misread my own addressing plan | Moved it to a switch port so it shares the Staff network |
| `ip address 192.168.10.1` returned "Incomplete command" | I left off the subnet mask | Entered `ip address 192.168.10.1 255.255.255.0` |
| `ip address` command returned "Invalid input" | I typed it without `ip` and in the wrong mode | Used the correct command inside interface config mode |
| `ip dhcp excluded-address 192.168.10.1.201` was rejected | Typo: an extra octet made it five parts | Retyped as `192.168.10.201` |
| `network` command rejected | I had been dropped back to global config mode by running a global command inside the pool | Re-entered the pool with `ip dhcp pool LAN-POOL`, then ran `network` |
| `show` command rejected in config mode | `show` isn't a configuration command | Used `do show ...` or `end` first |
| Router interface showed `down` / `down` | Link not yet up, and cable on the wrong port | Verified which port the cable used and waited for the link |
| Staff subinterface showed no IP, and subinterfaces were down | The cable was on `Gi0/0`, and the Staff address was still on that physical port, so IOS rejected the same subnet on the subinterface | Moved the cable to `Gi0/1`, removed the address from `Gi0/0`, and shut it down, then added the address to `Gi0/1.10` |

## What I learned

- Read the prompt before typing. Global, interface, pool, and subinterface modes accept different commands.
- A green link light only proves the cable works, not that addressing is right.
- Cisco IOS refuses overlapping subnets on two interfaces, which makes leftover configuration easy to spot.
- `ping`, `ipconfig`, and `tracert` together narrow a problem to a layer: cable, address, gateway, or name resolution.
- Save with `copy running-config startup-config`, or a reload erases the work.

## Troubleshooting scenarios

*In progress.* Next, I'll deliberately introduce four faults (wrong subnet mask, wrong default gateway, port in the wrong VLAN, and DHCP exhaustion), then diagnose and document each one as a help desk ticket.

## Limitations

- This is a simulation, so it doesn't cover real hardware behavior, cabling faults, or performance.
- No access lists or port security, and no redundancy.
- DNS and web services are limited to Packet Tracer's built-in server features.
