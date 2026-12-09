# Matrice de flux

Politique par défaut : tout est bloqué et journalisé. Seuls les flux ci-dessous sont autorisés.
Seul l'initiateur de la connexion est listé : les réponses sont autorisées automatiquement (pare-feu stateful).

## Flux vers fw01

| Source | Service | Justification |
|---|---|---|
| Administration | SSH (22/tcp) | Administrer le pare-feu |
| Mac hôte (192.168.64.1, WAN) | SSH (22/tcp) | Temporaire, remplacé par le VPN WireGuard en phase 3 |
| Utilisateurs, Administration | DHCP (67/udp) | Distribution des adresses par Kea |
| Zones internes | ICMP (ping) | Diagnostic |

## Flux traversant fw01

| Source | Destination | Service | Justification |
|---|---|---|---|
| Utilisateurs | ns01 (10.10.20.10) | DNS (53/udp, 53/tcp) | Résolution de noms |
| Utilisateurs | Internet | HTTP/HTTPS (80, 443/tcp) | Navigation web |
| Administration | Toutes les zones | SSH (22/tcp), ICMP | Administration des serveurs |
| Administration | Internet | HTTP/HTTPS (80, 443/tcp) | Mises à jour, documentation |
| Serveurs | Internet | HTTP/HTTPS (80, 443/tcp) | Mises à jour (apt) |
| ns01 | Internet | DNS (53/udp, 53/tcp) | Résolution des noms externes |
| DMZ | ns01 (10.10.20.10) | DNS (53/udp, 53/tcp) | Résolution de noms |
| DMZ | Internet | HTTP/HTTPS (80, 443/tcp) | Mises à jour |

## NAT
Tout le trafic sortant vers Internet prend l'adresse WAN de fw01 (masquerade).

## Prévu en phase 2
- Internet vers DMZ (web01) : HTTPS (443/tcp)
- web01 (DMZ) vers la base de données (zone serveurs) : port de la base uniquement
