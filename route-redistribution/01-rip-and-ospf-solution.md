# Redistribution, niveau 1 (guidé) : RIP et OSPF · Redistribution, level 1 (guided): RIP and OSPF

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-rip-and-ospf.pka`](01-rip-and-ospf.pka)
- Corrigé · Solution file : [`01-rip-and-ospf-solution.pkt`](01-rip-and-ospf-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.4 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R2

Sans `subnets`, OSPF n'accepterait que les réseaux de classe entiers. Sans métrique, RIP n'annoncerait rien : il ne sait pas
convertir un coût OSPF en nombre de sauts. · Without `subnets`, OSPF would only accept whole classful networks. Without a
metric, RIP would advertise nothing: it cannot turn an OSPF cost into a number of hops.

```
enable
configure terminal
router rip
version 2
no auto-summary
network 10.0.0.0
redistribute ospf 1 metric 3
exit
router ospf 1
router-id 2.2.2.2
network 172.16.23.0 0.0.0.3 area 0
redistribute rip subnets
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip route` (192.168.3.0/24 marquée · marked `R`, `[120/3]`) ; sur R3 · on R3: `show ip route`
(192.168.1.0/24 marquée · marked `O E2`, `[110/20]`) ; sur PC1 · on PC1: `ping 192.168.3.10`

---

GARIN Théophile
