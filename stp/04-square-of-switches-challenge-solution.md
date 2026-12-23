# STP, défi : quatre commutateurs en carré · STP, challenge: four switches in a square

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`04-square-of-switches-challenge.pka`](04-square-of-switches-challenge.pka)
- Corrigé · Solution file : [`04-square-of-switches-challenge-solution.pkt`](04-square-of-switches-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.5, CCNP ENCOR (350-401 v1.2) 3.1 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

```
enable
configure terminal
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
end
copy running-config startup-config
```

## SW3

```
enable
configure terminal
spanning-tree vlan 20 priority 4096
spanning-tree vlan 10 priority 8192
end
copy running-config startup-config
```

## SW2

```
enable
configure terminal
interface FastEthernet0/1
spanning-tree portfast
exit
interface FastEthernet0/1
spanning-tree bpduguard enable
exit
interface FastEthernet0/2
spanning-tree portfast
exit
interface FastEthernet0/2
spanning-tree bpduguard enable
exit
end
copy running-config startup-config
```

## SW4

```
enable
configure terminal
interface FastEthernet0/1
spanning-tree portfast
exit
interface FastEthernet0/1
spanning-tree bpduguard enable
exit
interface FastEthernet0/2
spanning-tree portfast
exit
interface FastEthernet0/2
spanning-tree bpduguard enable
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur SW1 · On SW1: `show spanning-tree vlan 10` (`This bridge is the root`), puis · then `vlan 20` (un port · one port `Altn BLK`)
Sur SW3 · On SW3: `show spanning-tree vlan 20` (`This bridge is the root`), puis · then `vlan 10` (un port · one port `Altn BLK`)

---

GARIN Théophile
