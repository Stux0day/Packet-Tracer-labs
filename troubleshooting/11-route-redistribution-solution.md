# Dépannage : redistribution entre EIGRP et OSPF · Troubleshooting: redistribution between EIGRP and OSPF

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`11-route-redistribution.pka`](11-route-redistribution.pka)
- Corrigé · Solution file : [`11-route-redistribution-solution.pkt`](11-route-redistribution-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.4 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| R2 et R3 ne sont pas voisins OSPF · R2 and R3 are not OSPF neighbors | R2 : `network 10.0.23.0 0.0.0.0` ne désigne que l'adresse 10.0.23.0, celle d'aucune interface · `network 10.0.23.0 0.0.0.0` only means the address 10.0.23.0, which no interface has |
| R3 n'a aucune route `O E2` · R3 has no `O E2` route | R2 : `redistribute eigrp 10` sans `subnets` ne prend que les réseaux de classe entiers · `redistribute eigrp 10` without `subnets` only takes whole classful networks |
| R1 n'a aucune route `D EX` · R1 has no `D EX` route | R2 : `redistribute ospf 1` sans métrique ; EIGRP n'annonce alors rien · `redistribute ospf 1` without a metric; EIGRP then advertises nothing |
| R1 et R2 n'ont pas de route par défaut · R1 and R2 have no default route | R3 : `default-information originate` manque · `default-information originate` is missing |

## R2

```
enable
configure terminal
router ospf 1
no network 10.0.23.0 0.0.0.0 area 0
network 10.0.23.0 0.0.0.3 area 0
redistribute eigrp 10 subnets
exit
router eigrp 10
redistribute ospf 1 metric 100000 10 255 1 1500
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router ospf 1
default-information originate
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R3 · On R3: `show ip route ospf` (`O E2` 172.16.1.0/24)
Sur R1 · On R1: `show ip route eigrp` (`D EX` 172.16.3.0/24 et la route par défaut · and the default route)
Sur PC1 · On PC1: `ping 172.16.3.10`, `ping 198.51.100.10`

---

GARIN Théophile
