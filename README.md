<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,100:2563EB&height=230&section=header&text=Enterprise%20Branch%20Network&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=DHCP%20Relay%20%C2%B7%20DNS%20%C2%B7%20ACL%20Policy%20%C2%B7%20NAT%20Overload&descSize=20&descAlignY=60" width="100%" alt="Enterprise Branch Network banner"/>

![Platform](https://img.shields.io/badge/Platform-Ping%20My%20Network-0A66C2?style=for-the-badge)
![DHCP](https://img.shields.io/badge/DHCP-Relay%20%2B%20Multi--VLAN%20Scopes-2EA44F?style=for-the-badge)
![DNS](https://img.shields.io/badge/DNS-lab.local%20Records-8957E5?style=for-the-badge)
![ACL](https://img.shields.io/badge/Security-Inbound%20ACLs-D73A49?style=for-the-badge)
![NAT](https://img.shields.io/badge/NAT-PAT%20Overload-F08C00?style=for-the-badge)
![Evidence](https://img.shields.io/badge/Evidence-24%20Screenshots-1F6FEB?style=for-the-badge)

**A segmented branch office where one server hands out addresses and names to three VLANs, a router enforces who can talk to whom, and NAT gives everyone internet access. Every claim below is backed by a screenshot.**

</div>

---

## 📑 Contents

1. [At a glance](#-at-a-glance)
2. [Network design](#-01--network-design)
3. [Layer 2 and Layer 3 foundation](#-02--layer-2-and-layer-3-foundation)
4. [DHCP with relay](#-03--dhcp-with-relay)
5. [DNS](#-04--dns)
6. [ACL security policy](#-05--acl-security-policy)
7. [NAT overload (PAT)](#-06--nat-overload-pat)
8. [Troubleshooting matrix](#-07--troubleshooting-matrix)
9. [Design decisions and notes](#-08--design-decisions-and-notes)
10. [Repository structure](#-repository-structure)

---

## 🎯 At a glance

| Skill | What was built | Proof |
|---|---|---|
| **VLAN segmentation and trunking** | Three VLANs, one 802.1Q trunk, router-on-a-stick subinterfaces | Figures 02, 03, 04 |
| **Centralised DHCP with relay** | One DHCP server in VLAN 20 serving the user and guest VLANs through `ip helper-address` | Figures 05, 06, 20, 21, 22 |
| **DNS** | `lab.local` records on the same server, handed to clients by DHCP | Figures 07, 08, 09, 10, 23, 24 |
| **ACL security policy** | Separate inbound ACLs for users and guests, with hit counters as proof | Figures 11, 12, 13, 14, 15 |
| **NAT overload (PAT)** | Private VLANs share one public address through the WAN interface | Figures 16, 17, 18, 19 |
| **Troubleshooting** | Relay removed and DNS stopped on purpose, then fixed | Figures 20, 21, 22, 23, 24 |

---

## 🧭 01 · Network design

![Section](https://img.shields.io/badge/VLANs%20%C2%B7%20Router--on--a--Stick%20%C2%B7%20Static%20Server-0A66C2?style=for-the-badge)

The branch has one core router, one switch, one server and three client PCs. A second router stands in for the internet. The server lives in its own VLAN so the router can control access to it.

<p align="center">
  <img src="images/01-topology.png" alt="Network topology with every port and subnet labelled" width="95%">
</p>
<p align="center"><em>Figure 01 · Full topology with port names and subnets labelled on every link.</em></p>

### Cabling

| Link | From | To | Purpose |
|---|---|---|---|
| 1 | Core-Router `G0/0` | Internet-Sim `G0/0` | WAN, `203.0.113.0/30` |
| 2 | Core-Router `G0/1` | Internal-Switch `G0/1` | 802.1Q trunk, VLANs 10, 20, 30 |
| 3 | Internal-Switch `F0/1` | PC-A1 `F0` | VLAN 10 |
| 4 | Internal-Switch `F0/2` | PC-A2 `F0` | VLAN 10 |
| 5 | Internal-Switch `G0/2` | DHCP-DNS-Server `F0` | VLAN 20 |
| 6 | Internal-Switch `F0/3` | PC-B1 `F0` | VLAN 30 |

### Addressing

| Network | Subnet | Gateway | Who lives there |
|---|---|---|---|
| WAN | `203.0.113.0/30` | Core-Router `.1`, Internet-Sim `.2` | Link to the simulated internet |
| VLAN 10 · USERS | `192.168.10.0/24` | `192.168.10.1` | PC-A1, PC-A2 (DHCP, from `.100`) |
| VLAN 20 · SERVERS | `192.168.20.0/24` | `192.168.20.1` | DHCP-DNS-Server, static `192.168.20.10` |
| VLAN 30 · GUEST | `192.168.30.0/24` | `192.168.30.1` | PC-B1 (DHCP, from `.100`) |

### Diagrams

All three diagrams are drawn from the lab in Figure 01 and the verified outputs below. Nothing in them is invented.

<p align="center">
  <img src="diagrams/physical-topology(1).svg" alt="Physical topology with every port and cable" width="95%">
</p>
<p align="center"><em>Diagram A · Physical topology: devices, ports and the six cables from the cabling table.</em></p>

<p align="center">
  <img src="diagrams/logical-topology(1).svg" alt="Logical topology with subnets, gateways and policy" width="95%">
</p>
<p align="center"><em>Diagram B · Logical topology: three VLAN subnets, their gateways, and where relay, ACLs and NAT sit.</em></p>

<p align="center">
  <img src="diagrams/data-path-animated.svg" alt="Animated data path from PC-A1 to Internet-Sim" width="95%">
</p>
<p align="center"><em>Diagram C · Data path: PC-A1 looks up <code>internet-sim.lab.local</code>, then pings it through the ACL and NAT.</em></p>

---

## 🧱 02 · Layer 2 and Layer 3 foundation

![Section](https://img.shields.io/badge/Trunk%20%C2%B7%20Subinterfaces%20%C2%B7%20Routing%20Table-0E8A6D?style=for-the-badge)

### VLANs and trunk on the switch

<p align="center">
  <img src="images/02-switch-vlans-and-trunk.png" alt="show vlan brief and show interfaces trunk" width="90%">
</p>
<p align="center"><em>Figure 02 · VLAN 10 on Fa0/1 and Fa0/2, VLAN 20 on Gi0/2, VLAN 30 on Fa0/3. Gi0/1 is trunking 802.1q with VLANs 10, 20 and 30 allowed.</em></p>

### Router interfaces and routes

<p align="center">
  <img src="images/03-router-interfaces-and-routes.png" alt="show ip interface brief and show ip route" width="90%">
</p>
<p align="center"><em>Figure 03 · WAN <code>203.0.113.1</code> on Gi0/0 and three subinterfaces (.10, .20, .30) all up. The routing table has the connected networks and a default route to <code>203.0.113.2</code>.</em></p>

### Subinterface configuration

<p align="center">
  <img src="images/04-router-subinterfaces-config.png" alt="Running config of G0/1.10 and G0/1.30" width="90%">
</p>
<p align="center"><em>Figure 04 · Each client subinterface carries its VLAN tag, gateway address, DHCP relay, inbound ACL and <code>ip nat inside</code>.</em></p>

---

## 📬 03 · DHCP with relay

![Section](https://img.shields.io/badge/ip%20helper--address%20%C2%B7%20Two%20Scopes%20%C2%B7%20One%20Server-2EA44F?style=for-the-badge)

**What it is.** DHCP gives devices an address, gateway and DNS server automatically. A client asks with a broadcast, and routers do not forward broadcasts. Here the server sits in VLAN 20 while the clients sit in VLAN 10 and VLAN 30, so Core-Router relays the request with `ip helper-address 192.168.20.10` on the two client subinterfaces. VLAN 20 has no relay because the server is already there.

### Pools and leases on the server

<p align="center">
  <img src="images/05-dhcp-pools-and-leases.png" alt="DHCP pools and leases table" width="95%">
</p>
<p align="center"><em>Figure 05 · Two pools (<code>VLAN10-USERS</code> and <code>VLAN30-GUEST</code>), each starting at <code>.100</code> with 100 users. The leases table shows PC-A2 and PC-A1 on VLAN 10 and PC-B1 on VLAN 30, each from the matching pool.</em></p>

### What a client receives

<p align="center">
  <img src="images/06-client-lease-pca1.png" alt="ipconfig /all on PC-A1" width="90%">
</p>
<p align="center"><em>Figure 06 · PC-A1 got <code>192.168.10.101/24</code>, gateway <code>192.168.10.1</code>, and both the DHCP server and the DNS server are <code>192.168.20.10</code>. The lease lasts 24 hours.</em></p>

### Proof that the relay is what makes it work

The relay was removed from VLAN 30 only. The DHCP server stayed switched on the whole time.

<p align="center">
  <img src="images/20-test-relay-removed-config.png" alt="no ip helper-address on G0/1.30" width="90%">
</p>
<p align="center"><em>Figure 20 · <code>no ip helper-address 192.168.20.10</code> entered on <code>G0/1.30</code>.</em></p>

<p align="center">
  <img src="images/21-test-relay-removed-dhcp-fails.png" alt="PC-B1 cannot renew its lease" width="90%">
</p>
<p align="center"><em>Figure 21 · PC-B1 releases its address, then the renew fails with "unable to contact your DHCP server".</em></p>

<p align="center">
  <img src="images/22-test-relay-restored-lease-returns.png" alt="PC-B1 lease returns after the relay is restored" width="90%">
</p>
<p align="center"><em>Figure 22 · Relay restored. PC-B1 gets <code>192.168.30.100</code> and gateway <code>192.168.30.1</code> again.</em></p>

---

## 🔎 04 · DNS

![Section](https://img.shields.io/badge/lab.local%20%C2%B7%20A%20Records%20%C2%B7%20Served%20Through%20DHCP-8957E5?style=for-the-badge)

**What it is.** DNS turns names into addresses so people use `www.lab.local` instead of `192.168.20.10`. The same server answers DNS, and the pools tell every client to use it, so no PC has a hand-typed DNS setting.

<p align="center">
  <img src="images/07-dns-records.png" alt="DNS records on the server" width="95%">
</p>
<p align="center"><em>Figure 07 · DNS is on with four A records: <code>core-router</code>, <code>dhcp-dns-server</code>, <code>internet-sim</code> and <code>www</code> under <code>lab.local</code>.</em></p>

<p align="center">
  <img src="images/08-dns-lookup-vlan10.png" alt="nslookup from PC-A1" width="90%">
</p>
<p align="center"><em>Figure 08 · From VLAN 10, PC-A1 resolves <code>core-router.lab.local</code> to <code>192.168.20.1</code> and <code>www.lab.local</code> to <code>192.168.20.10</code>, asking the server it learned from DHCP.</em></p>

<p align="center">
  <img src="images/09-dns-lookup-vlan30.png" alt="nslookup and ping by name from PC-B1" width="90%">
</p>
<p align="center"><em>Figure 09 · From VLAN 30, PC-B1 resolves <code>internet-sim.lab.local</code> to <code>203.0.113.2</code> and pings the server by name (4 of 4 replies).</em></p>

<p align="center">
  <img src="images/10-dns-unknown-name.png" alt="nslookup for a name that does not exist" width="90%">
</p>
<p align="center"><em>Figure 10 · A made-up name returns "Non-existent domain", so the server answers only for records that exist.</em></p>

### Test: stop DNS

<p align="center">
  <img src="images/23-test-dns-off.png" alt="DNS switched off on the server" width="90%">
</p>
<p align="center"><em>Figure 23 · DNS switched <strong>Off</strong> on the server. The records are still listed.</em></p>

<p align="center">
  <img src="images/24-test-dns-off-names-fail-ip-works.png" alt="Names fail but ping by IP works" width="90%">
</p>
<p align="center"><em>Figure 24 · With DNS off, <code>nslookup www.lab.local</code> times out, but <code>ping 203.0.113.2</code> by IP address still gets 4 of 4 replies. DNS only translates names. The network itself is fine.</em></p>

---

## 🛡️ 05 · ACL security policy

![Section](https://img.shields.io/badge/Inbound%20ACLs%20%C2%B7%20Least%20Access%20%C2%B7%20Hit%20Counters-D73A49?style=for-the-badge)

**What it is.** An access list is a set of permit and deny rules checked in order. Each client VLAN has its own list, applied **inbound** on its subinterface, so traffic is judged before it is routed.

| | VLAN 10 · `USERS-IN` | VLAN 30 · `GUEST-IN` |
|---|---|---|
| DHCP | Allowed | Allowed |
| DNS to the server | Allowed | Allowed |
| Web page on the server | Allowed | Blocked |
| Anything else in the server VLAN | Blocked | Blocked |
| Other client VLAN | Blocked | Blocked |
| Internet | Allowed | Allowed |

```text
ip access-list extended USERS-IN
 permit udp any eq bootpc any eq bootps
 permit udp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq domain
 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq www
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip any any

ip access-list extended GUEST-IN
 permit udp any eq bootpc any eq bootps
 permit udp 192.168.30.0 0.0.0.255 host 192.168.20.10 eq domain
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
```

> **Why the first line allows DHCP.** A client's first DHCP packet has no address yet (source `0.0.0.0`, UDP 68 to 67). It passes through the inbound ACL before the relay sees it. Without that first line, the ACL would block DHCP and the relay would never get a chance.

### Before and after

<p align="center">
  <img src="images/11-before-acl-vlan10-reaches-vlan30.png" alt="PC-A1 can ping PC-B1 before the ACL" width="90%">
</p>
<p align="center"><em>Figure 11 · <strong>Before the ACL</strong>, PC-A1 (users) pings PC-B1 (guest) with 4 of 4 replies. Nothing separates the VLANs yet.</em></p>

<p align="center">
  <img src="images/12-after-acl-blocked.png" alt="PC-A1 pings are blocked after the ACL" width="90%">
</p>
<p align="center"><em>Figure 12 · <strong>After the ACL</strong>, pings from PC-A1 to the server and to the guest PC get "Destination net unreachable" from <code>192.168.10.1</code>. Windows prints "0% loss" because it counts these replies, but they come from the gateway, not from the target, so the traffic was blocked.</em></p>

### What is still allowed

<p align="center">
  <img src="images/13-web-page-allowed.png" alt="PC-A1 opens the web page on the server" width="90%">
</p>
<p align="center"><em>Figure 13 · The one permitted service on the server: PC-A1 opens <code>http://www.lab.local</code> and gets the nginx welcome page. The name was resolved by DNS and the page crossed the ACL on TCP port 80.</em></p>

<p align="center">
  <img src="images/14-guest-policy-pings.png" alt="Guest PC can reach the internet but not users or servers" width="90%">
</p>
<p align="center"><em>Figure 14 · Guest policy from PC-B1: the internet address <code>203.0.113.2</code> answers, while a user PC and the server are unreachable.</em></p>

### Counters prove which rule fired

<p align="center">
  <img src="images/15-acl-hit-counters.png" alt="show access-lists with hit counters" width="90%">
</p>
<p align="center"><em>Figure 15 · <code>show access-lists</code> after the tests.</em></p>

- **DHCP lines have hits on both lists** (2 on `USERS-IN`, 3 on `GUEST-IN`), so DHCP passed through the ACLs.
- **DNS lines have hits** (4 on `USERS-IN`, 2 on `GUEST-IN`) and the web line on `USERS-IN` has 5.
- **Deny lines have hits** from the blocked pings: 9 and 4 on `USERS-IN`, 4 and 4 on `GUEST-IN`.
- **The final `permit ip any any` lines** count all internet-bound traffic (108 on `USERS-IN`, 50 on `GUEST-IN`). They equal the hits on the two lines of `NAT-USERS`, so every internet-bound packet was both allowed and translated.

---

## 🌐 06 · NAT overload (PAT)

![Section](https://img.shields.io/badge/Many%20Private%20Hosts%20%C2%B7%20One%20Public%20Address-F08C00?style=for-the-badge)

**What it is.** Private addresses cannot be routed on the internet. PAT (NAT overload) rewrites them to the router's one public address and keeps track of each conversation by its port number. Only the two client VLANs are translated, because the server has no reason to reach the internet.

```text
ip access-list standard NAT-USERS
 permit 192.168.10.0 0.0.0.255
 permit 192.168.30.0 0.0.0.255

interface GigabitEthernet0/0
 ip nat outside
interface GigabitEthernet0/1.10
 ip nat inside
interface GigabitEthernet0/1.30
 ip nat inside

ip nat inside source list NAT-USERS interface GigabitEthernet0/0 overload
```

<p align="center">
  <img src="images/16-before-nat-ping-fails.png" alt="Ping to Internet-Sim fails before NAT" width="90%">
</p>
<p align="center"><em>Figure 16 · <strong>Before NAT</strong>, PC-A1 pings <code>203.0.113.2</code> and gets 100% loss. The internet router has no way to answer a private address.</em></p>

<p align="center">
  <img src="images/17-after-nat-ping-works.png" alt="Ping to Internet-Sim works after NAT" width="90%">
</p>
<p align="center"><em>Figure 17 · <strong>After NAT</strong>, the same ping gets 4 of 4 replies.</em></p>

<p align="center">
  <img src="images/18-after-nat-ping-by-name.png" alt="Ping by name through NAT" width="90%">
</p>
<p align="center"><em>Figure 18 · End to end: DNS resolves <code>internet-sim.lab.local</code>, the ACL permits the traffic and NAT translates it. 4 of 4 replies.</em></p>

<p align="center">
  <img src="images/19-nat-translations-and-statistics.png" alt="NAT translations and statistics" width="95%">
</p>
<p align="center"><em>Figure 19 · Three PCs (<code>192.168.10.100</code>, <code>192.168.10.101</code>, <code>192.168.30.100</code>) all appear as <code>203.0.113.1</code>, each with its own port. Statistics show G0/0 as outside, 608 hits and 0 misses.</em></p>

---

## 🧰 07 · Troubleshooting matrix

![Section](https://img.shields.io/badge/Symptom%20%E2%86%92%20Cause%20%E2%86%92%20Test%20%E2%86%92%20Fix-57606A?style=for-the-badge)

| Symptom | Likely cause | How it was tested | Result | Evidence |
|---|---|---|---|---|
| Client says "unable to contact your DHCP server" | Relay missing on the client VLAN | Removed `ip helper-address` on `G0/1.30` | Renew timed out. After restoring the relay, the lease came back. | Figures 20, 21, 22 |
| Names fail, but pinging an IP works | DNS service stopped | Switched DNS off on the server | `nslookup` timed out, ping by IP still worked | Figures 23, 24 |
| Ping returns "Destination net unreachable" from the gateway | Inbound ACL deny rule | Applied `USERS-IN` and `GUEST-IN` | Replies came from `192.168.10.1`, not the target | Figures 12, 14, 15 |
| Private VLAN cannot reach the internet | NAT missing | Ping before and after enabling PAT | 100% loss before, 4 of 4 replies after | Figures 16, 17, 19 |

---

## 📝 08 · Design decisions and notes

![Section](https://img.shields.io/badge/Why%20It%20Was%20Built%20This%20Way-0969DA?style=for-the-badge)

**Design decisions**

- **DHCP and DNS on a central server, not on the router.** One place to manage scopes and names, and the router stays a router. The cost is that the router must relay for every client VLAN.
- **Relay only on client VLANs.** The server is in VLAN 20 already, so a relay there would do nothing.
- **Servers in their own VLAN.** This lets the ACLs treat the server as a protected resource instead of just another host.
- **ACLs on the client side, inbound.** Unwanted traffic is dropped at the first router interface, before it is routed anywhere.
- **NAT only for the two client VLANs.** The server VLAN has no internet access by design.

**Notes on the simulator**

- The switch rejects `switchport trunk encapsulation dot1q` because it supports 802.1Q only. The trunk works without that line (Figure 02).
- `show ip nat statistics` also lists `GigabitEthernet0/1` as an inside interface. That is the parent port of the two subinterfaces. It has no IP address and carries no traffic of its own. Only `G0/1.10` and `G0/1.30` were configured with `ip nat inside` (Figure 04).
- NAT entries age out after about a minute, so statistics can show fewer active translations than the table did a moment earlier. The "Peak translations: 3" line matches the three PCs in the table (Figure 19).

---

## 📂 Repository structure

```text
.
├── README.md
├── configs/
│   ├── core-router.txt
│   ├── internal-switch.txt
│   ├── internet-sim.txt
│   └── dhcp-dns-server.md
├── diagrams/
│   ├── physical-topology.svg
│   ├── logical-topology.svg
│   └── data-path-animated.svg
└── images/
    └── 24 numbered evidence screenshots (01 to 24)
```

The `configs/` folder holds the exact commands and settings used, so the lab can be rebuilt from scratch on Ping My Network.

---

<div align="center">

**Built and documented by [@mlungisi707](https://github.com/mlungisi707)**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,100:06B6D4&height=120&section=footer&text=Built%20and%20tested%20by%20Mlungisi&fontSize=22&fontColor=ffffff" width="100%" alt="footer banner"/>

</div>
