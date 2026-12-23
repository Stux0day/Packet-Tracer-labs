# Synthèse : la fusion de deux entreprises, façon CCNP · Capstone: the merger of two companies, CCNP style

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`04-merger-ccnp-practice.pka`](04-merger-ccnp-practice.pka)
- Corrigé · Solution file : [`04-merger-ccnp-practice-solution.pkt`](04-merger-ccnp-practice-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.4, 1.5, 1.9, 1.10, 1.11, CCNP ENCOR (350-401 v1.2) 3.2, 3.3 · synthèse · capstone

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
network 10.0.12.0 0.0.0.3 area 0
default-information originate
exit
interface GigabitEthernet0/1
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 MERGEKEY
exit
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 192.0.2.0 255.255.255.0 Null0
router bgp 65001
bgp router-id 1.1.1.1
neighbor 203.0.113.1 remote-as 65100
network 192.0.2.0 mask 255.255.255.0
exit
access-list 1 permit 172.16.0.0 0.0.255.255
access-list 1 permit 192.168.40.0 0.0.3.255
ip nat pool PUBLIC 192.0.2.10 192.0.2.20 netmask 255.255.255.0
ip nat inside source list 1 pool PUBLIC overload
interface GigabitEthernet0/1
ip nat inside
exit
interface GigabitEthernet0/0
ip nat outside
exit
end
copy running-config startup-config
```

## R2

Taper `area 1 range` en dernier, une fois 172.16.0.0/24 arrivé chez R1 ; dans le corrigé rouvert, Packet Tracer affiche le résumé en /24. ·
Type `area 1 range` last, once 172.16.0.0/24 has reached R1; in the reopened solution file, Packet Tracer shows the summary as a /24.

```
enable
configure terminal
router ospf 1
router-id 2.2.2.2
network 10.0.12.0 0.0.0.3 area 0
network 10.0.23.0 0.0.0.3 area 0
network 172.16.0.0 0.0.1.255 area 1
area 1 range 172.16.0.0 255.255.254.0
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/1
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 MERGEKEY
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router ospf 1
router-id 3.3.3.3
network 10.0.23.0 0.0.0.3 area 0
redistribute eigrp 100 subnets
exit
router eigrp 100
network 10.0.34.0 0.0.0.3
redistribute ospf 1 metric 100000 10 255 1 1500
exit
end
copy running-config startup-config
```

## R4

```
enable
configure terminal
router eigrp 100
network 10.0.34.0 0.0.0.3
network 192.168.40.0 0.0.3.255
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/1
ip summary-address eigrp 100 192.168.40.0 255.255.252.0
exit
end
copy running-config startup-config
```

## Vérifier · Check

R1: `show ip ospf neighbor`, `show ip route` (`O IA` 172.16.0.0/23, `O E2` 192.168.40.0/22), `show ip bgp`, `show ip nat translations`
R4: `show ip route eigrp` (`D EX` 172.16.0.0/23 et · and `D*EX` 0.0.0.0/0)
ISP: `show ip route bgp` (192.0.2.0/24)
PC4: `ping 172.16.1.1`, `ping 198.51.100.10`

---

GARIN Théophile
