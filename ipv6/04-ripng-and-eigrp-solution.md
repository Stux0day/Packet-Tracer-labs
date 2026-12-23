# IPv6 : RIPng et EIGRP côte à côte · IPv6: RIPng and EIGRP side by side

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`04-ripng-and-eigrp.pka`](04-ripng-and-eigrp.pka)
- Corrigé · Solution file : [`04-ripng-and-eigrp-solution.pkt`](04-ripng-and-eigrp-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.9 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
ipv6 router rip LAB
exit
interface GigabitEthernet0/0
ipv6 rip LAB enable
exit
interface GigabitEthernet0/1
ipv6 rip LAB enable
exit
end
copy running-config startup-config
```

## R2

Comme OSPFv3, RIPng et EIGRP pour IPv6 n'ont pas de commande `network` : ce sont les interfaces qui rejoignent le protocole. · Like OSPFv3,
RIPng and EIGRP for IPv6 have no `network` command: the interfaces join the protocol.

```
enable
configure terminal
ipv6 router rip LAB
exit
interface GigabitEthernet0/0
ipv6 rip LAB enable
exit
interface GigabitEthernet0/1
ipv6 rip LAB enable
exit
ipv6 router eigrp 10
eigrp router-id 2.2.2.2
no shutdown
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/0
ipv6 eigrp 10
exit
interface GigabitEthernet0/2
ipv6 eigrp 10
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
ipv6 router eigrp 10
eigrp router-id 3.3.3.3
no shutdown
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/0
ipv6 eigrp 10
exit
interface GigabitEthernet0/1
ipv6 eigrp 10
exit
end
copy running-config startup-config
```

## Vérifier · Check

*Check Results* ne vérifie que la configuration : Packet Tracer n'évalue pas de ping IPv6 dans une activité. · *Check
Results* only checks the configuration: Packet Tracer cannot assess an IPv6 ping in an activity.

Sur R1 · On R1: `show ipv6 route` (`R 2001:DB8:ACAD:2::/64`) ; sur R3 · on R3: `show ipv6 eigrp neighbors`,
`show ipv6 route` (`D 2001:DB8:ACAD:2::/64`) ; sur PC2 · on PC2: `ping 2001:db8:acad:1::10`, `ping 2001:db8:acad:3::10`

De PC1 vers PC3, le ping échoue : R2 ne transmet pas les routes d'un protocole à l'autre. · From PC1 to PC3, the ping fails: R2 does not pass
routes from one protocol to the other.

---

GARIN Théophile
