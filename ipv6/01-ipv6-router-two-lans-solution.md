# IPv6 : adresser un routeur entre deux LAN · IPv6: addressing a router between two LANs

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-ipv6-router-two-lans.pka`](01-ipv6-router-two-lans.pka)
- Corrigé · Solution file : [`01-ipv6-router-two-lans-solution.pkt`](01-ipv6-router-two-lans-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 1.8, 1.9 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- Un routeur vierge propose d'abord l'assistant de configuration (« Would you like to enter the initial configuration
  dialog? ») : répondre `no`. · A blank router first offers the initial configuration dialog: answer `no`.
- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

IOS affiche les adresses IPv6 en majuscules : `2001:DB8:ACAD:1::1/64`. · IOS displays IPv6 addresses in uppercase.

```
enable
configure terminal
ipv6 unicast-routing
interface GigabitEthernet0/0
ipv6 address 2001:db8:acad:1::1/64
ipv6 address fe80::1 link-local
no shutdown
exit
interface GigabitEthernet0/1
ipv6 address 2001:db8:acad:2::1/64
ipv6 address fe80::1 link-local
no shutdown
exit
end
copy running-config startup-config
```

## Vérifier · Check

*Check Results* ne vérifie que la configuration : Packet Tracer n'évalue pas de ping IPv6 dans une activité. · *Check
Results* only checks the configuration: Packet Tracer cannot assess an IPv6 ping in an activity.

Sur R1 · On R1: `show ipv6 interface brief` (deux adresses par interface, link-local et globale · two addresses per
interface, link-local and global), `show ipv6 route` ; sur PC1 · on PC1: `ipv6config`, `ping 2001:db8:acad:2::10` (réussit ·
succeeds)

---

GARIN Théophile
