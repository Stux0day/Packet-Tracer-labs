# OSPF : deux zones et un routeur de bordure · OSPF: two areas and an area border router

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-multi-area-ospf.pka`](03-multi-area-ospf.pka)
- Corrigé · Solution file : [`03-multi-area-ospf-solution.pkt`](03-multi-area-ospf-solution.pkt), la maquette configurée · the configured topology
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
router ospf 1
router-id 1.1.1.1
network 192.168.1.0 0.0.0.255 area 1
network 10.0.12.0 0.0.0.3 area 1
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R2

R2 est le routeur de bordure (ABR) : une interface dans chaque zone, une commande `network` par réseau, avec sa zone.
· R2 is the area border router (ABR): one interface in each area, one `network` command per network, with its area.

```
enable
configure terminal
router ospf 1
router-id 2.2.2.2
network 10.0.12.0 0.0.0.3 area 1
network 10.0.23.0 0.0.0.3 area 0
network 192.168.2.0 0.0.0.255 area 0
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
network 10.0.23.0 0.0.0.3 area 0
network 192.168.3.0 0.0.0.255 area 0
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip route` (réseaux de la zone 0 marqués · area 0 networks marked `O IA`) ; sur R2 · on R2:
`show ip ospf` (« It is an area border router »), `show ip ospf neighbor` ; sur PC1 · on PC1: `ping 192.168.3.10`

---

GARIN Théophile
