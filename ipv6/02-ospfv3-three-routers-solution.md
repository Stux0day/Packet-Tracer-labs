# IPv6 : OSPFv3 sur trois routeurs · IPv6: OSPFv3 on three routers

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-ospfv3-three-routers.pka`](02-ospfv3-three-routers.pka)
- Corrigé · Solution file : [`02-ospfv3-three-routers-solution.pkt`](02-ospfv3-three-routers-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 3.2 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
ipv6 router ospf 1
router-id 1.1.1.1
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/0
ipv6 ospf 1 area 0
exit
interface GigabitEthernet0/1
ipv6 ospf 1 area 0
exit
end
copy running-config startup-config
```

## R2

En OSPFv3, pas de commande `network` : chaque interface rejoint le processus par `ipv6 ospf 1 area 0`. · In OSPFv3, no
`network` command: each interface joins the process with `ipv6 ospf 1 area 0`.

```
enable
configure terminal
ipv6 router ospf 1
router-id 2.2.2.2
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/0
ipv6 ospf 1 area 0
exit
interface GigabitEthernet0/1
ipv6 ospf 1 area 0
exit
interface GigabitEthernet0/2
ipv6 ospf 1 area 0
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
ipv6 router ospf 1
router-id 3.3.3.3
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/0
ipv6 ospf 1 area 0
exit
interface GigabitEthernet0/1
ipv6 ospf 1 area 0
exit
end
copy running-config startup-config
```

## Vérifier · Check

*Check Results* ne vérifie que la configuration : Packet Tracer n'évalue pas de ping IPv6 dans une activité. · *Check
Results* only checks the configuration: Packet Tracer cannot assess an IPv6 ping in an activity.

Sur R2 · On R2: `show ipv6 ospf neighbor` (R1 et R3 en état FULL, identifiés par leur ID · R1 and R3 in FULL state,
identified by their ID), `show ipv6 route ospf` (routes marquées · routes marked `O`) ; sur PC1 · on PC1:
`ping 2001:db8:acad:3::10` (réussit · succeeds)

---

GARIN Théophile
