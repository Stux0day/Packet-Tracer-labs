# VLAN, défi : trois commutateurs en ligne et un routeur · VLANs, challenge: three switches in a line and a router

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`06-three-switches-challenge.pka`](06-three-switches-challenge.pka)
- Corrigé · Solution file : [`06-three-switches-challenge-solution.pkt`](06-three-switches-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1, 2.2 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

```
enable
configure terminal
vlan 10
name STAFF
exit
vlan 20
name LAB
exit
vlan 99
name NATIVE
exit
interface GigabitEthernet0/1
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,99
exit
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
exit
interface FastEthernet0/2
switchport mode access
switchport access vlan 20
exit
end
copy running-config startup-config
```

## SW2

```
enable
configure terminal
vlan 10
name STAFF
exit
vlan 20
name LAB
exit
vlan 99
name NATIVE
exit
interface GigabitEthernet0/1
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,99
exit
interface GigabitEthernet0/2
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,99
exit
interface FastEthernet0/24
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,99
exit
end
copy running-config startup-config
```

## SW3

```
enable
configure terminal
vlan 10
name STAFF
exit
vlan 20
name LAB
exit
vlan 99
name NATIVE
exit
interface GigabitEthernet0/1
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,99
exit
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
exit
interface FastEthernet0/2
switchport mode access
switchport access vlan 20
exit
end
copy running-config startup-config
```

## R1

```
enable
configure terminal
interface GigabitEthernet0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
interface GigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
interface GigabitEthernet0/0
no shutdown
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur SW2 · On SW2: `show vlan brief`, `show interfaces trunk` (trois trunks · three trunks, VLAN natif · native VLAN 99)
Sur PC1 · On PC1: `ping 192.168.10.13`, `tracert 192.168.20.14` (par · through 192.168.10.1)

---

GARIN Théophile
