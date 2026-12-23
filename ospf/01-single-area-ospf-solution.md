# OSPF : une zone, trois routeurs · OSPF: single area, three routers

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-single-area-ospf.pka`](01-single-area-ospf.pka)
- Corrigé · Solution file : [`01-single-area-ospf-solution.pkt`](01-single-area-ospf-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 3.4 · guidé · guided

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

```
enable
configure terminal
router ospf 1
router-id 2.2.2.2
network 192.168.2.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
network 10.0.23.0 0.0.0.3 area 0
passive-interface GigabitEthernet0/0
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
network 192.168.3.0 0.0.0.255 area 0
network 10.0.23.0 0.0.0.3 area 0
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R2 · On R2: `show ip ospf neighbor` (R1 et R3 en état FULL · R1 and R3 in FULL state), `show ip route`
(routes marquées · routes marked `O`) ; sur PC1 · on PC1: `ping 192.168.3.10`

---

GARIN Théophile
