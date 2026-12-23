# Dépannage : VLAN, trunks et routage inter-VLAN · Troubleshooting: VLANs, trunks and inter-VLAN routing

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-vlans-and-trunks.pka`](01-vlans-and-trunks.pka)
- Corrigé · Solution file : [`01-vlans-and-trunks-solution.pkt`](01-vlans-and-trunks-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1, 2.2 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| PC2 ne joint pas sa passerelle · PC2 does not reach its default gateway | SW1 : Fa0/2 est dans le VLAN 10, pas dans le 20 · Fa0/2 is in VLAN 10, not 20 |
| PC4 est coupé de SW1 · PC4 is cut off from SW1 | SW2 : le trunk ne laisse passer que le VLAN 10 · the trunk only lets VLAN 10 through |
| Le VLAN 20 n'a pas de passerelle · VLAN 20 has no default gateway | R1 : G0/0.20 attend la balise 2, pas 20 · G0/0.20 expects tag 2, not 20 |
| PC3 ne sort pas de son VLAN · PC3 does not get out of its VLAN | PC3 : passerelle · default gateway 192.168.10.254, au lieu de · instead of 192.168.10.1 |

## SW1

```
enable
configure terminal
interface FastEthernet0/2
switchport access vlan 20
exit
end
copy running-config startup-config
```

## SW2

```
enable
configure terminal
interface GigabitEthernet0/1
switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config
```

## R1

```
enable
configure terminal
interface GigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
end
copy running-config startup-config
```

## PC3

*Desktop* → *IP Configuration* → *Default Gateway* : `192.168.10.1`

## Vérifier · Check

Sur SW1 · On SW1: `show vlan brief` (Fa0/2 dans · in GUESTS) ; sur SW2 · on SW2: `show interfaces trunk` (10,20)
Sur R1 · On R1: `show running-config` (`encapsulation dot1Q 20`)
Sur PC1 · On PC1: `ping 192.168.20.11`, `ping 192.168.20.12` ; sur PC3 · on PC3: `ping 192.168.20.11`

---

GARIN Théophile
