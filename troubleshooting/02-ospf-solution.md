# Dépannage : OSPF entre trois routeurs · Troubleshooting: OSPF between three routers

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-ospf.pka`](02-ospf.pka)
- Corrigé · Solution file : [`02-ospf-solution.pkt`](02-ospf-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 3.4 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| PC1 ne joint pas sa passerelle · PC1 does not reach its default gateway | R1 : G0/0 est éteinte · G0/0 is shut down |
| R1 et R2 ne sont pas voisins · R1 and R2 are not neighbors | R2 : le lien est dans l'aire 1, dans la 0 sur R1 · the link is in area 1, in area 0 on R1 |
| R2 et R3 ne sont pas voisins · R2 and R3 are not neighbors | R3 : hello 10 s et dead 40 s, contre 5 s et 20 s sur R2 · hello 10 s and dead 40 s, against 5 s and 20 s on R2 |
| 192.168.3.0/24 inconnu de R1 et R2 · unknown to R1 and R2 | R3 : le réseau n'est pas annoncé · the network is not advertised |

## R1

```
enable
configure terminal
interface GigabitEthernet0/0
no shutdown
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
router ospf 1
no network 10.0.12.0 0.0.0.3 area 1
network 10.0.12.0 0.0.0.3 area 0
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
interface GigabitEthernet0/1
ip ospf hello-interval 5
ip ospf dead-interval 20
exit
router ospf 1
network 192.168.3.0 0.0.0.255 area 0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R2 · On R2: `show ip ospf neighbor` (deux voisins · two neighbors, `FULL`), `show ip route ospf` (192.168.1.0/24 et ·
and 192.168.3.0/24)
Sur R3 · On R3: `show ip ospf interface GigabitEthernet0/1` (Hello 5, Dead 20)
Sur PC1 · On PC1: `ping 192.168.2.10`, `ping 192.168.3.10`

---

GARIN Théophile
