# VTP, défi : un commutateur qui transmet sans obéir · VTP, challenge: a switch that forwards without obeying

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-transparent-switch-challenge.pka`](02-transparent-switch-challenge.pka)
- Corrigé · Solution file : [`02-transparent-switch-challenge-solution.pkt`](02-transparent-switch-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA · Former CCNA (200-125), CCNA (200-301 v1.1) 2.1 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

```
enable
configure terminal
vtp domain CAMPUS
vtp password cisco
vlan 10
name STAFF
exit
vlan 20
name LAB
exit
vlan 30
name GUESTS
exit
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
exit
end
copy running-config startup-config
```

## SW2

```
enable
configure terminal
vtp domain CAMPUS
vtp password cisco
vtp mode transparent
vlan 10
name STAFF
exit
vlan 20
name LAB
exit
vlan 50
name WORKSHOP
exit
end
copy running-config startup-config
```

## SW3

```
enable
configure terminal
vtp domain CAMPUS
vtp password cisco
vtp mode client
end
copy running-config startup-config
```

## SW4

```
enable
configure terminal
vtp domain CAMPUS
vtp password cisco
vtp mode client
end
copy running-config startup-config
```

## Vérifier · Check

Sur chaque commutateur · On each switch: `show vtp status`, `show vlan brief`
Sur PC1 · On PC1: `ping 192.168.10.12`

---

GARIN Théophile
