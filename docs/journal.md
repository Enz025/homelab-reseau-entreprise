# Journal de bord

## 2026-12-09
- Création du dépôt et de la structure du projet
- UTM : 4 « host networks » créés. Dans les réglages d'une VM, UTM les affiche par numéro : Network 0 = lab-users, 1 = lab-servers, 2 = lab-admin, 3 = lab-dmz
- fw01 : adresses MAC fixées à la main (52:54:00:f0:01:XX, XX = numéro de zone) pour reconnaître chaque interface
- Debian 13 arm64 installé en console série (l'installeur ARM s'affiche sur la console série)
- Partitionnement guidé en échec au premier essai (« Unable to satisfy all constraints »), réussi au second
- Réseau configuré dans /etc/network/interfaces (ifupdown) : WAN en DHCP, zones en IP fixe .1/24
- Routage activé dans /etc/sysctl.d/99-routage.conf : sur Debian 13, /etc/sysctl.conf n'est plus lu
- « sysctl: command not found » sans sudo : /usr/sbin n'est pas dans le PATH d'un utilisateur normal
- Accès GitHub par clé SSH (ed25519) depuis le Mac
