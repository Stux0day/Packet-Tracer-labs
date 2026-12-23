# OSPF : annoncer la route par défaut vers Internet · OSPF: advertising the default route to the Internet

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-ospf-default-route.pka`](02-ospf-default-route.pka)
- Corrigé · Solution file : [`02-ospf-default-route-solution.pkt`](02-ospf-default-route-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 3.3, 3.4 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
router ospf 1
router-id 1.1.1.1
network 192.168.1.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R2

`default-information originate` n'annonce une route par défaut que si R2 en a une dans sa table : d'où la route
statique vers ISP. · `default-information originate` only advertises a default route if R2 has one in its table: hence
the static route to ISP.

```
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 203.0.113.1
router ospf 1
router-id 2.2.2.2
network 192.168.2.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
passive-interface GigabitEthernet0/0
default-information originate
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip route` (route par défaut apprise · learned default route: `O*E2 0.0.0.0/0`) ; sur PC1 · on PC1:
`ping 198.51.100.10`, `tracert 198.51.100.10`

---

GARIN Théophile
