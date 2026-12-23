# Dépannage : STP et EtherChannel, des pannes que la redondance cache · Troubleshooting: STP and EtherChannel, faults hidden by redundancy

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`04-stp-and-etherchannel.pka`](04-stp-and-etherchannel.pka)
- Corrigé · Solution file : [`04-stp-and-etherchannel-solution.pkt`](04-stp-and-etherchannel-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.4, 2.5, CCNP ENCOR (350-401 v1.2) 3.1 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| La racine STP est SW3 · The STP root is SW3 | SW1 : aucune priorité réglée, alors que SW3 a 28672 · no priority set, whereas SW3 has 28672 |
| `Po1(SD)`, ports `(I)` | SW2 : PAgP (`desirable`), alors que SW1 parle LACP · whereas SW1 speaks LACP |
| PC2 ne joint pas SRV2 · PC2 does not reach SRV2 | SW3 : VLAN 20 absent du trunk Fa0/23 · missing from the Fa0/23 trunk |
| … et aucun secours ne prend le relais · and no backup takes over | SW3 : Fa0/24 en mode accès · in access mode |

## SW1

```
enable
configure terminal
spanning-tree vlan 10,20 priority 4096
end
copy running-config startup-config
```

## SW2

On ne change pas de protocole sur un port déjà dans un groupe : le retirer d'abord (`no channel-group`). · The protocol cannot be
changed on a port that is already in a group: take it out first (`no channel-group`).

```
enable
configure terminal
interface range GigabitEthernet0/1 - 2
no channel-group
channel-group 1 mode active
exit
end
copy running-config startup-config
```

## SW3

Une seule de ces deux réparations suffit au ping de PC2 : sans regarder `show interfaces trunk`, on laisserait l'autre panne en
place. · Either of these two fixes is enough for PC2's ping: without looking at `show interfaces trunk`, the other fault would stay.

```
enable
configure terminal
interface FastEthernet0/23
switchport trunk allowed vlan 10,20
exit
interface FastEthernet0/24
switchport mode trunk
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur SW1 · On SW1: `show spanning-tree vlan 10` (`This bridge is the root`), `show etherchannel summary` (`Po1(SU)`, ports `(P)`)
Sur SW3 · On SW3: `show interfaces trunk` (Fa0/23 et · and Fa0/24, VLAN 10,20) ; sur PC2 · on PC2: `ping 192.168.20.5`

---

GARIN Théophile
