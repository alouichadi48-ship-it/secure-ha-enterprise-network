# Secure & High Availability Enterprise Network

![Topologie](captures/01-topologie.png)

Projet Cisco Packet Tracer : le réseau d'une petite clinique (fictive). Le but est que le réseau continue de fonctionner quand un équipement tombe, et que chaque service n'accède qu'à ce dont il a besoin.

Mohamed Chedi Aloui - L3 RSI, ISET Radès

## Ouvrir le projet

Ouvrir `clinique-pilote.pkt` avec Cisco Packet Tracer 9.0.1, puis attendre une à deux minutes : le temps que HSRP, OSPF et le Spanning Tree démarrent.

Mots de passe de démonstration, uniquement pour ce labo :

| Accès | Valeur |
|---|---|
| Utilisateur | `admin` / `Demo-Admin1` |
| Mode enable | `Demo-Enable1` |
| Clé OSPF | `DemoOspf1` |
| Communauté SNMP (lecture) | `demo-ro` |

À essayer : éteindre EDGE1 pendant un `ping -t 198.51.100.10` depuis PC-MED1, ou taper `show standby brief` sur DSW1.

## Matériel

- 2 routeurs 2911 en sortie (EDGE1, EDGE2) : NAT, OSPF, filtrage entrant
- 2 switches 3650 au coeur (DSW1, DSW2) : HSRP, OSPF, DHCP, EtherChannel LACP
- 3 switches 2960 en accès, chacun relié aux deux coeurs
- 1 serveur Syslog/NTP, 1 serveur Web/DNS, 8 PC et 2 équipements médicaux

## Adressage

| VLAN | Service | Réseau | Passerelle | HSRP actif |
|---|---|---|---|---|
| 10 | Médical | 10.20.10.0/24 | 10.20.10.1 | DSW1 |
| 20 | Administration | 10.20.20.0/24 | 10.20.20.1 | DSW2 |
| 30 | IT | 10.20.30.0/24 | 10.20.30.1 | DSW1 |
| 40 | Visiteurs | 10.20.40.0/24 | 10.20.40.1 | DSW2 |
| 50 | Serveurs | 10.20.50.0/24 | 10.20.50.1 | DSW1 |
| 60 | IoMT | 10.20.60.0/24 | 10.20.60.1 | DSW2 |
| 99 | Gestion | 10.20.99.0/24 | 10.20.99.1 | DSW1 |

Les VLAN 10, 20, 30 et 50 ont aussi de l'IPv6 (2001:DB8:20:VLAN::/64).

## Tests

**Pannes**

| Panne | Résultat |
|---|---|
| EDGE1 éteint pendant un ping vers Internet | aucun ping perdu, EDGE2 prend le relais |
| Un lien de l'EtherChannel coupé | le Port-channel reste actif |
| DSW1 éteint | DSW2 reprend les passerelles, environ 42 s de coupure |

Pour DSW1, HSRP bascule vite. Le reste du temps vient du Spanning Tree : dans Packet Tracer, les ports des PC repassent en Learning malgré PortFast.

![Panne EDGE1](captures/02-panne-edge1.png)

**Sécurité**

| Test | Résultat |
|---|---|
| Faux serveur DHCP chez les visiteurs | sans DHCP Snooping le PC prend la passerelle du pirate, avec il garde la bonne |
| PC inconnu branché à la place d'un PC médical | bloqué par Port Security |
| Visiteur vers Internet / vers les serveurs | autorisé / refusé |
| IoMT vers le serveur / vers Internet | autorisé / refusé |
| Administration vers le VLAN de gestion | refusé |
| SSH depuis l'IT / depuis un PC médical | autorisé / refusé |

## Captures

- [HSRP et EtherChannel sur DSW1](captures/03-dsw1-hsrp-etherchannel.png)
- [Port Security et DHCP Snooping sur ASW1](captures/04-asw1-port-security-dhcp-snooping.png)
- [Ping IPv4 et IPv6](captures/05-pc-med1-ping-ipv4-ipv6.png)
- [Accès visiteur](captures/06-pc-visit1-internet-seulement.png)
- [Journaux Syslog](captures/07-srv-supervision-syslog.png)

## Limites

- Dynamic ARP Inspection est configuré, mais Packet Tracer ne bloque pas réellement les postes concernés.
- SNMP est configuré mais pas testé.
- En IPv6, les adresses des postes sont fixes et il n'y a pas de passerelle de secours.

Les configurations sont dans `configs/`. Les mots de passe sont remplacés par `<NOM_DU_SECRET>`.
