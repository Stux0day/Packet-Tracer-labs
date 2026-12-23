# EIGRP : trois routeurs en triangle · EIGRP: three routers in a triangle

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-eigrp-triangle.pka`](01-eigrp-triangle.pka)
- Corrigé · Solution file : [`01-eigrp-triangle-solution.pkt`](01-eigrp-triangle-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.9 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

Le numéro de système autonome, 10, doit être le même sur les trois routeurs, sinon ils ne deviennent pas voisins. ·
The autonomous system number, 10, must be the same on all three routers, otherwise they do not become neighbors.

```
enable
configure terminal
router eigrp 10
eigrp router-id 1.1.1.1
network 192.168.1.0 0.0.0.255
network 10.0.12.0 0.0.0.3
network 10.0.13.0 0.0.0.3
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
router eigrp 10
eigrp router-id 2.2.2.2
network 192.168.2.0 0.0.0.255
network 10.0.12.0 0.0.0.3
network 10.0.23.0 0.0.0.3
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router eigrp 10
eigrp router-id 3.3.3.3
network 192.168.3.0 0.0.0.255
network 10.0.13.0 0.0.0.3
network 10.0.23.0 0.0.0.3
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip eigrp neighbors` (R2 et R3 · R2 and R3), `show ip route` (routes marquées · routes marked `D`),
`show ip eigrp topology` ; sur PC1 · on PC1: `ping 192.168.3.10`, `tracert 192.168.3.10` (par le lien direct R1–R3 ·
over the direct R1–R3 link)

---

GARIN Théophile
