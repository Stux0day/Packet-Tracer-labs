# EIGRP, défi : un siège, deux agences et Internet · EIGRP, challenge: headquarters, two branches and the Internet

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-headquarters-challenge.pka`](03-headquarters-challenge.pka)
- Corrigé · Solution file : [`03-headquarters-challenge-solution.pkt`](03-headquarters-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.4, 1.5, 1.9 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
router eigrp 100
network 10.0.12.0 0.0.0.3
network 10.0.13.0 0.0.0.3
eigrp router-id 1.1.1.1
exit
ip route 0.0.0.0 0.0.0.0 203.0.113.1
router eigrp 100
redistribute static metric 100000 10 255 1 1500
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
router eigrp 100
network 10.0.12.0 0.0.0.3
network 192.168.2.0 0.0.0.255
eigrp router-id 2.2.2.2
exit
router eigrp 100
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router eigrp 100
network 10.0.13.0 0.0.0.3
network 192.168.3.0 0.0.0.255
network 172.20.0.0 0.0.3.255
eigrp router-id 3.3.3.3
exit
router eigrp 100
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/1
ip summary-address eigrp 100 172.20.0.0 255.255.252.0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R2 · On R2: `show ip route eigrp` (`D` 172.20.0.0/22, `D*EX` 0.0.0.0/0)
Sur R3 · On R3: `show ip route` (`D` 172.20.0.0/22 vers · to `Null0`)
Sur PC2 · On PC2: `ping 172.20.3.1`, `ping 198.51.100.10`

---

GARIN Théophile
