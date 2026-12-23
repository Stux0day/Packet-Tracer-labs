# OSPF en anneau : choisir le chemin, garder l'autre en secours · OSPF in a ring: choosing the path, keeping the other as a backup

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`07-ring-and-path-choice.pka`](07-ring-and-path-choice.pka)
- Corrigé · Solution file : [`07-ring-and-path-choice-solution.pkt`](07-ring-and-path-choice-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 3.2, 3.4 · guidé · guided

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
network 10.0.14.0 0.0.0.3 area 0
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/1
ip ospf network point-to-point
exit
interface GigabitEthernet0/2
ip ospf network point-to-point
exit
interface GigabitEthernet0/2
ip ospf cost 100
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
interface GigabitEthernet0/1
ip ospf network point-to-point
exit
interface GigabitEthernet0/2
ip ospf network point-to-point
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
network 10.0.34.0 0.0.0.3 area 0
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/1
ip ospf network point-to-point
exit
interface GigabitEthernet0/2
ip ospf network point-to-point
exit
end
copy running-config startup-config
```

## R4

```
enable
configure terminal
router ospf 1
router-id 4.4.4.4
network 192.168.4.0 0.0.0.255 area 0
network 10.0.34.0 0.0.0.3 area 0
network 10.0.14.0 0.0.0.3 area 0
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/1
ip ospf network point-to-point
exit
interface GigabitEthernet0/2
ip ospf network point-to-point
exit
interface GigabitEthernet0/2
ip ospf cost 100
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip ospf neighbor` (`FULL/ -`), `show ip route ospf` (tout par · everything through 10.0.12.2)
Sur PC1 · On PC1: `tracert 192.168.4.10` (par R2 et R3 · through R2 and R3)
Le secours · The backup: `shutdown` sur · on G0/1 de · of R1, puis · then `tracert 192.168.4.10`

---

GARIN Théophile
