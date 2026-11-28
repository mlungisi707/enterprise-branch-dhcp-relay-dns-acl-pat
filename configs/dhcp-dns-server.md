# DHCP-DNS-Server settings

The server is configured through the Ping My Network interface, not a command line, so its settings are recorded here as tables.

## Network (static)

| Setting | Value |
|---|---|
| IP address | `192.168.20.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.20.1` |
| Switch port | Internal-Switch `G0/2` (VLAN 20) |

## DHCP service (On)

| Pool name | Default gateway | DNS server | Start IP | Subnet mask | Max users |
|---|---|---|---|---|---|
| `VLAN10-USERS` | `192.168.10.1` | `192.168.20.10` | `192.168.10.100` | `255.255.255.0` | 100 |
| `VLAN30-GUEST` | `192.168.30.1` | `192.168.20.10` | `192.168.30.100` | `255.255.255.0` | 100 |

There is no pool for VLAN 20 because the server has a fixed address.

## DNS service (On)

| Name | Type | Address |
|---|---|---|
| `core-router.lab.local` | A | `192.168.20.1` |
| `dhcp-dns-server.lab.local` | A | `192.168.20.10` |
| `internet-sim.lab.local` | A | `203.0.113.2` |
| `www.lab.local` | A | `192.168.20.10` |

## HTTP service (On)

Serves the default nginx welcome page at `http://www.lab.local`. It is the only service on the server that users are allowed to reach (see `USERS-IN` in `core-router.txt`).
