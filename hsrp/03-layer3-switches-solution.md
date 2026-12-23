# HSRP et STP d'accord, sur deux commutateurs de distribution · HSRP and STP in agreement, on two distribution switches

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-layer3-switches.pka`](03-layer3-switches.pka)
- Corrigé · Solution file : [`03-layer3-switches-solution.pkt`](03-layer3-switches-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 1.1, 3.1, 3.3 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## DSW1

```
enable
configure terminal
interface vlan 10
standby version 2
standby 10 ip 192.168.10.254
standby 10 priority 105
standby 10 preempt
exit
interface vlan 20
standby version 2
standby 20 ip 192.168.20.254
standby 20 preempt
exit
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
end
copy running-config startup-config
```

## DSW2

```
enable
configure terminal
interface vlan 10
standby version 2
standby 10 ip 192.168.10.254
standby 10 preempt
exit
interface vlan 20
standby version 2
standby 20 ip 192.168.20.254
standby 20 priority 105
standby 20 preempt
exit
spanning-tree vlan 20 priority 4096
spanning-tree vlan 10 priority 8192
end
copy running-config startup-config
```

## Vérifier · Check

Sur DSW1 et DSW2 · On DSW1 and DSW2: `show standby brief` (`Active` pour un VLAN, `Standby` pour l'autre · for one VLAN, `Standby` for the other), `show spanning-tree vlan 10` (`This bridge is the root`, sur DSW1 · on DSW1)
Sur PC1 · On PC1: `tracert 192.168.99.10` (192.168.10.1, puis · then CORE)

---

GARIN Théophile
