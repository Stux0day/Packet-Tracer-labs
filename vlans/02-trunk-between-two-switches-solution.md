# VLAN : deux commutateurs reliés par un trunk · VLANs: two switches linked by a trunk

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-trunk-between-two-switches.pka`](02-trunk-between-two-switches.pka)
- Corrigé · Solution file : [`02-trunk-between-two-switches-solution.pkt`](02-trunk-between-two-switches-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1, 2.2 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

```
enable
configure terminal
hostname SW1
vlan 10
name ADMIN
exit
vlan 20
name LAB
exit
vlan 99
name NATIVE
exit
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
exit
interface FastEthernet0/2
switchport mode access
switchport access vlan 20
exit
interface GigabitEthernet0/1
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,99
exit
end
copy running-config startup-config
```

## SW2

```
enable
configure terminal
hostname SW2
vlan 10
name ADMIN
exit
vlan 20
name LAB
exit
vlan 99
name NATIVE
exit
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
exit
interface FastEthernet0/2
switchport mode access
switchport access vlan 20
exit
interface GigabitEthernet0/1
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,99
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 (*Desktop* → *Command Prompt*) · On PC1: `ping 192.168.10.13` ; sur SW1 · on SW1: `show interfaces trunk`,
`show vlan brief`

---

GARIN Théophile
