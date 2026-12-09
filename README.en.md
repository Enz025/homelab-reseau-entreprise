# Homelab: simulated small business network

Version française : [README.md](README.md)

## Goal
Simulate a small company network: a Debian router-firewall (nftables, default-deny policy), 4 isolated zones, DHCP (Kea) and internal DNS (Bind9).

## Environment
- MacBook Air M4, UTM (QEMU backend), Debian 13 "Trixie" arm64
- Each zone is an isolated UTM "host network" (the equivalent of a VLAN)

## Addressing plan
| Zone | fw01 interface | UTM network | Subnet | Gateway |
|---|---|---|---|---|
| WAN | enp0s1 | Shared Network | 192.168.64.0/24 (Mac DHCP) | - |
| Users | enp0s2 | Network 0 (lab-users) | 10.10.10.0/24 | 10.10.10.1 |
| Servers | enp0s3 | Network 1 (lab-servers) | 10.10.20.0/24 | 10.10.20.1 |
| Admin | enp0s4 | Network 2 (lab-admin) | 10.10.30.0/24 | 10.10.30.1 |
| DMZ | enp0s5 | Network 3 (lab-dmz) | 10.10.40.0/24 | 10.10.40.1 |

In each zone: .1 = gateway, .2 to .99 = static IPs, .100 to .199 = DHCP.

## Progress
- [x] fw01: Debian installed, 5 interfaces configured, IP forwarding enabled
- [ ] fw01: nftables firewall + NAT
- [ ] Kea DHCP (users, admin)
- [ ] Bind9 DNS (ns01)
- [ ] Phase 2: web app in the DMZ (Nginx HTTPS), database in the servers zone
- [ ] Phase 3: WireGuard VPN, key-based SSH, Zabbix monitoring
- [ ] Bonus: Ansible
