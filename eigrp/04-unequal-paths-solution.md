# EIGRP : se servir de deux chemins inégaux à la fois · EIGRP: using two unequal paths at once

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`04-unequal-paths.pka`](04-unequal-paths.pka)
- Corrigé · Solution file : [`04-unequal-paths-solution.pkt`](04-unequal-paths-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.9, CCNP ENCOR (350-401 v1.2) 3.2 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
router eigrp 10
network 192.168.1.0 0.0.0.255
network 10.0.12.0 0.0.0.3
network 10.0.13.0 0.0.0.3
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/2
bandwidth 50000
exit
router eigrp 10
variance 2
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
router eigrp 10
network 10.0.12.0 0.0.0.3
network 10.0.24.0 0.0.0.3
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router eigrp 10
network 10.0.13.0 0.0.0.3
network 10.0.34.0 0.0.0.3
exit
interface GigabitEthernet0/1
bandwidth 50000
exit
end
copy running-config startup-config
```

## R4

```
enable
configure terminal
router eigrp 10
network 192.168.4.0 0.0.0.255
network 10.0.24.0 0.0.0.3
network 10.0.34.0 0.0.0.3
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip route eigrp` (deux routes vers · two routes to 192.168.4.0/24, par · through 10.0.12.2 et · and 10.0.13.2, de métriques différentes · with different metrics), `show ip eigrp topology`
Sur PC1 · On PC1: `ping 192.168.4.10`

---

GARIN Théophile
