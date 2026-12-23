# RIP : RIPv2 sur trois routeurs · RIP: RIPv2 on three routers

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-ripv2.pka`](01-ripv2.pka)
- Corrigé · Solution file : [`01-ripv2-solution.pkt`](01-ripv2-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA · Former CCNA (200-125) · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
router rip
version 2
no auto-summary
network 192.168.1.0
network 10.0.0.0
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R2

R2 n'a qu'une commande `network 10.0.0.0` pour ses deux liens : RIP raisonne par réseaux de classe. · R2 has a single
`network 10.0.0.0` command for both its links: RIP works with classful networks.

```
enable
configure terminal
router rip
version 2
no auto-summary
network 192.168.2.0
network 10.0.0.0
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router rip
version 2
no auto-summary
network 192.168.3.0
network 10.0.0.0
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip route` (routes marquées · routes marked `R`, apprises en 30 secondes au plus · learned within 30
seconds), `show ip protocols` ; sur PC1 · on PC1: `ping 192.168.3.10`

---

GARIN Théophile
