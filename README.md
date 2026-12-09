# Homelab : réseau d'une PME simulée

English version: [README.en.md](README.en.md)

## Objectif
Simuler le réseau d'une petite entreprise : un routeur-pare-feu Debian (nftables, tout est bloqué sauf ce qui est autorisé), 4 zones isolées, DHCP (Kea) et DNS interne (Bind9).

## Environnement
- MacBook Air M4, UTM (moteur QEMU), Debian 13 « Trixie » arm64
- Chaque zone est un « host network » UTM isolé (l'équivalent d'un VLAN)

## Plan d'adressage
| Zone | Interface fw01 | Réseau UTM | Sous-réseau | Passerelle |
|---|---|---|---|---|
| WAN | enp0s1 | Shared Network | 192.168.64.0/24 (DHCP du Mac) | - |
| Utilisateurs | enp0s2 | Network 0 (lab-users) | 10.10.10.0/24 | 10.10.10.1 |
| Serveurs | enp0s3 | Network 1 (lab-servers) | 10.10.20.0/24 | 10.10.20.1 |
| Administration | enp0s4 | Network 2 (lab-admin) | 10.10.30.0/24 | 10.10.30.1 |
| DMZ | enp0s5 | Network 3 (lab-dmz) | 10.10.40.0/24 | 10.10.40.1 |

Dans chaque zone : .1 = passerelle, .2 à .99 = IP fixes, .100 à .199 = DHCP.

## Documentation
- [Matrice de flux](docs/matrice-de-flux.md)
- [Journal de bord](docs/journal.md)

## Avancement
- [x] fw01 : Debian installé, 5 interfaces configurées, routage activé
- [ ] fw01 : pare-feu nftables + NAT
- [ ] DHCP Kea (utilisateurs, administration)
- [ ] DNS Bind9 (ns01)
- [ ] Phase 2 : appli web en DMZ (Nginx HTTPS), base de données en zone serveurs
- [ ] Phase 3 : VPN WireGuard, SSH par clé, supervision Zabbix
- [ ] Bonus : Ansible
