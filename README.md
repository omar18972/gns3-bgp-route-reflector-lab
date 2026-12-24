# BGP Transit AS with Route Reflector (GNS3 Lab)

A GNS3 lab with three autonomous systems. AS 2 is the transit network between AS 1 and AS 3. It uses OSPF for internal reachability, iBGP between loopbacks, a route reflector and a BGP peer group.

![Topology](images/topology.png)

## What the lab covers

| Topic | Where it is configured |
|---|---|
| eBGP over directly connected addresses | R1–R3 and R2–R4 |
| eBGP between loopbacks (`disable-connected-check`, `update-source`, static routes) | R1–R3 and R2–R4 |
| iBGP between loopbacks | R3, R4, R5 and R6, each to `Provider` |
| Route reflector | `Provider`, with R3, R4, R5 and R6 as clients |
| Peer group `Tal` | `Provider` |
| `next-hop-self` | R3 and R4 towards `Provider` |
| `network` statements | R1 (8.0.0.0/24) and R2 (10.0.0.0/24) |
| OSPF process 1, area 0 | All AS 2 routers |

## Devices

| Device | AS | Role | Loopback0 | Platform | Config |
|---|---|---|---|---|---|
| R1 | 1 | Edge router, eBGP to R3 | 29.29.29.29/32 | c3725 | [R1.cfg](configs/R1.cfg) |
| R3 | 2 | Edge router, eBGP to R1 | 30.30.30.30/32 | c3725 | [R3.cfg](configs/R3.cfg) |
| R5 | 2 | Core router, upper path | 50.50.50.50/32 | c3725 | [R5.cfg](configs/R5.cfg) |
| Provider | 2 | Route reflector, middle path | 90.90.90.90/32 | c7200 | [Provider.cfg](configs/Provider.cfg) |
| R6 | 2 | Core router, lower path | 60.60.60.60/32 | c3725 | [R6.cfg](configs/R6.cfg) |
| R4 | 2 | Edge router, eBGP to R2 | 40.40.40.40/32 | c3725 | [R4.cfg](configs/R4.cfg) |
| R2 | 3 | Edge router, eBGP to R4 | 39.39.39.39/32 | c3725 | [R2.cfg](configs/R2.cfg) |

## Links and addressing

| Side A | Side B | Subnet | A | B |
|---|---|---|---|---|
| R1 f0/0 | R3 f0/0 | 1.1.1.0/30 | .1 | .2 |
| R5 f0/0 | R3 f0/1 | 2.2.2.0/30 | .1 | .2 |
| R6 f0/0 | R3 f1/0 | 3.3.3.0/30 | .1 | .2 |
| Provider f0/0 | R3 f2/0 | 20.20.20.0/30 | .1 | .2 |
| R5 f0/1 | R4 f0/0 | 4.4.4.0/30 | .1 | .2 |
| R6 f0/1 | R4 f0/1 | 5.5.5.0/30 | .1 | .2 |
| Provider f1/0 | R4 f2/0 | 25.25.25.0/30 | .1 | .2 |
| R2 f0/0 | R4 f1/0 | 6.6.6.0/30 | .1 | .2 |
| R1 f0/1 | PC1 (via Switch1) | 8.0.0.0/24 | .1 | .2 |
| R2 f0/1 | PC2 (via Switch2) | 10.0.0.0/24 | .1 | .2 |

These are lab-only addresses. Several fall in public ranges and should not be used on a real network.

## Key configuration

Route reflector and peer group on `Provider`:

```
router bgp 2
 neighbor Tal peer-group
 neighbor Tal remote-as 2
 neighbor Tal update-source Loopback0
 neighbor Tal route-reflector-client
 neighbor Tal next-hop-self
 neighbor 30.30.30.30 peer-group Tal
 neighbor 40.40.40.40 peer-group Tal
 neighbor 50.50.50.50 peer-group Tal
 neighbor 60.60.60.60 peer-group Tal
```

eBGP and iBGP on the edge router R3 (R4 mirrors it towards AS 3):

```
router bgp 2
 neighbor 1.1.1.1 remote-as 1
 neighbor 29.29.29.29 remote-as 1
 neighbor 29.29.29.29 disable-connected-check
 neighbor 29.29.29.29 update-source Loopback0
 neighbor 90.90.90.90 remote-as 2
 neighbor 90.90.90.90 update-source Loopback0
 neighbor 90.90.90.90 next-hop-self
!
ip route 29.29.29.29 255.255.255.255 1.1.1.1
```

## Why it is designed this way

- **Route reflector:** a router does not normally pass a route learned from one iBGP peer to another iBGP peer, so iBGP needs a full mesh. With a reflector, each of the four clients needs only one iBGP session.
- **`next-hop-self` on R3 and R4:** iBGP keeps the eBGP next hop by default. The links to AS 1 and AS 3 are not in OSPF, so the edge routers advertise their own loopbacks, which are.
- **OSPF in AS 2:** it gives the iBGP peers routes to each other's loopbacks. R3 and R4 have three parallel paths between them (R5, Provider and R6).
- **BGP on R5 and R6:** they forward transit traffic, so they need the AS 1 and AS 3 routes too.

## Notes

- `Provider` is the only route reflector. If it fails, R3 and R4 stop exchanging AS 1 and AS 3 routes even though R5 and R6 still connect them. A second reflector would remove this single point of failure.
- The diagram marks AS 1 and AS 3 as `ospf`, but the saved configurations of R1 and R2 use only BGP and a static route. It also labels the R3–R5 link `2.2.2.2/30`; the network is `2.2.2.0/30`.

## Test results

### On GNS3 with Cisco IOS

Run on 24 December 2026 with GNS3 2.2.54 and the IOS images listed in [Running the lab](#running-the-lab).

| Test | Run on | Result |
|---|---|---|
| `show ip ospf neighbor` | Provider | R3 and R4 are FULL |
| `show ip bgp summary` | Provider | Four sessions established: R3, R4, R5 and R6 |
| `clear ip bgp *` | Provider | All four sessions came back within about 10 seconds |
| `show ip bgp 10.0.0.0/24` | R3 | Next hop 40.40.40.40, Originator 40.40.40.40, Cluster list 90.90.90.90 |
| `show ip bgp` | R1 | 10.0.0.0/24 is valid and best (`*>`) |
| `ping 10.0.0.2` | PC1 | Passed |
| `ping 8.0.0.2` | PC2 | Passed |

Router failures were not tested on GNS3.

### In an FRRouting emulation

The router configurations were also translated to FRRouting and run in an emulated copy of this topology. This checks the design and addressing, not Cisco IOS itself.

| Test | Result |
|---|---|
| eBGP and iBGP sessions | Established |
| 10.0.0.0/24 on R3 | Next hop 40.40.40.40, reflected by 90.90.90.90 |
| PC1 to PC2 ping | Passed |
| Same ping with R5 down | Passed |
| Same ping with R5 and R6 down | Passed |
| Same ping with Provider down | Failed, as described in [Notes](#notes) |

## Repository layout

| Path | Contents |
|---|---|
| `configs/` | Startup configuration of each router, named by hostname |
| `gns3/` | GNS3 project, with the same configurations in the folders GNS3 expects |
| `images/` | Topology diagram |

## Running the lab

1. Install GNS3 (the project was saved with 2.2.54).
2. Add your own licensed copies of `c3725-adventerprisek9-mz.124-15.T14` and `c7200-adventerprisek9-mz.124-24.T5`. IOS images are not included.
3. Clone this repository and open `gns3/bgp-route-reflector.gns3`.

If a router starts without its configuration, paste it from `configs/`.

## Verification commands

| Command | Run on | What to check |
|---|---|---|
| `show ip ospf neighbor` | AS 2 routers | Adjacencies are FULL |
| `show ip bgp summary` | All routers | Sessions are established |
| `show ip bgp peer-group Tal` | Provider | The four clients are members |
| `show ip bgp 10.0.0.0/24` | R3 | Next hop is 40.40.40.40, with Originator and Cluster list shown |
| `show ip bgp` | R1, R2 | The other AS's LAN is valid and best (`*>`) |
| `ping 10.0.0.2` | PC1 | End-to-end reachability from AS 1 to AS 3 |
