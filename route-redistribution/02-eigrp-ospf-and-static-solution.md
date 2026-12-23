# Redistribution, niveau 2 (intermédiaire) : EIGRP, OSPF et une route statique · Redistribution, level 2 (intermediate): EIGRP, OSPF and a static route

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-eigrp-ospf-and-static.pka`](02-eigrp-ospf-and-static.pka)
- Corrigé · Solution file : [`02-eigrp-ospf-and-static-solution.pkt`](02-eigrp-ospf-and-static-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.4 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R2

Packet Tracer range les mots de `redistribute` dans son propre ordre (`metric`, `metric-type`, `subnets`) : celui que l'on tape importe
peu. · Packet Tracer sorts the words of `redistribute` in its own order (`metric`, `metric-type`, `subnets`): the order typed does
not matter.

```
enable
configure terminal
ip route 192.168.5.0 255.255.255.0 10.0.25.2
router eigrp 10
redistribute ospf 1 metric 100000 10 255 1 1500
redistribute static metric 100000 10 255 1 1500
exit
router ospf 1
redistribute eigrp 10 metric 50 metric-type 1 subnets
redistribute static subnets
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip route eigrp` (`D EX`, distance 170) ; sur R3, puis sur R4 · on R3, then on R4: `show ip route ospf`
(192.168.1.0/24 en `O E1`, coût 51 puis 52 · cost 51 then 52 ; 192.168.5.0/24 en `O E2`, coût 20 partout · cost 20 everywhere) ; sur PC1 · on
PC1: `ping 192.168.4.10`, `ping 192.168.5.10`

---

GARIN Théophile
