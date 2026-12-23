# Redistribution, niveau 3 (défi) : trois domaines et Internet · Redistribution, level 3 (challenge): three domains and the Internet

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-three-domains-challenge.pka`](03-three-domains-challenge.pka)
- Corrigé · Solution file : [`03-three-domains-challenge-solution.pkt`](03-three-domains-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.4 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R2

`redistribute static` ne suffit pas pour OSPF : il n'accepte une route par défaut que par `default-information originate`. ·
`redistribute static` is not enough for OSPF: it only takes a default route through `default-information originate`.

```
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 203.0.113.1
router eigrp 10
network 10.0.12.0 0.0.0.3
no auto-summary
redistribute ospf 1 metric 100000 10 255 1 1500
redistribute static metric 100000 10 255 1 1500
exit
router ospf 1
router-id 2.2.2.2
network 10.0.23.0 0.0.0.3 area 0
redistribute eigrp 10 metric 50 metric-type 1 subnets
default-information originate
exit
end
copy running-config startup-config
```

## R3

R3 n'a pas de route par défaut à lui : il annonce dans RIP celle qu'OSPF lui a apprise. · R3 has no default route of its own: it
advertises into RIP the one OSPF has taught it.

```
enable
configure terminal
router ospf 1
router-id 3.3.3.3
network 10.0.23.0 0.0.0.3 area 0
redistribute rip metric 50 metric-type 1 subnets
exit
router rip
version 2
no auto-summary
network 172.16.0.0
redistribute ospf 1 metric 3
default-information originate
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip route` (`D EX` vers · to 192.168.4.0/24, `D*EX 0.0.0.0/0`) ; sur R4 · on R4: `show ip route` (`R` vers · to
192.168.1.0/24, `R* 0.0.0.0/0`) ; sur PC1 et PC4 · on PC1 and PC4: `ping 198.51.100.10`

---

GARIN Théophile
