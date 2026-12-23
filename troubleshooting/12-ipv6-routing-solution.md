# Dépannage : routage IPv6, statique et OSPFv3 · Troubleshooting: IPv6 routing, static and OSPFv3

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`12-ipv6-routing.pka`](12-ipv6-routing.pka)
- Corrigé · Solution file : [`12-ipv6-routing-solution.pkt`](12-ipv6-routing-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 1.8, 3.3, CCNP ENCOR (350-401 v1.2) 3.2 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| PC1 joint sa passerelle, rien au-delà · PC1 reaches its default gateway, nothing beyond | R1 : `ipv6 unicast-routing` manque ; il se comporte comme un poste, pas comme un routeur · `ipv6 unicast-routing` is missing; it behaves like a host, not like a router |
| Rien ne revient vers PC1 · Nothing comes back to PC1 | R2 : route vers 2001:db8:acad:11::/64, au lieu de 2001:db8:acad:1::/64 · route to 2001:db8:acad:11::/64, instead of 2001:db8:acad:1::/64 |
| R2 et R3 ne sont pas voisins · R2 and R3 are not neighbors | R3 : le lien est dans la zone 1, dans la 0 sur R2 · the link is in area 1, in area 0 on R2 |
| 2001:db8:acad:3::/64 inconnu de R2, une fois voisins · 2001:db8:acad:3::/64 unknown to R2, once they are neighbors | R3 : `ipv6 ospf 1 area 0` manque sur G0/0, l'interface passive est déclarée mais n'est pas dans OSPFv3 · `ipv6 ospf 1 area 0` is missing on G0/0, the interface is declared passive but is not in OSPFv3 |

## R1

```
enable
configure terminal
ipv6 unicast-routing
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
no ipv6 route 2001:db8:acad:11::/64 GigabitEthernet0/1 fe80::1
ipv6 route 2001:db8:acad:1::/64 GigabitEthernet0/1 fe80::1
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
interface GigabitEthernet0/1
ipv6 ospf 1 area 0
exit
interface GigabitEthernet0/0
ipv6 ospf 1 area 0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R2 · On R2: `show ipv6 ospf neighbor` (R3, `FULL`), `show ipv6 route` (`S` 2001:DB8:ACAD:1::/64, `O` 2001:DB8:ACAD:3::/64)
Sur R3 · On R3: `show ipv6 route` (`OE2` 2001:DB8:ACAD:1::/64)
Sur PC1 · On PC1: `ping 2001:db8:acad:2::10`, `ping 2001:db8:acad:3::10`

---

GARIN Théophile
