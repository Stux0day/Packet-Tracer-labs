# Synthèse : un campus où rien ne repose sur un seul appareil · Capstone: a campus where nothing depends on a single device

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-redundant-campus.pka`](03-redundant-campus.pka)
- Corrigé · Solution file : [`03-redundant-campus-solution.pkt`](03-redundant-campus-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 1.1, 3.1, 3.2, 3.3, CCNA (200-301 v1.1) 1.2 · synthèse · capstone

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## DSW1

```
enable
configure terminal
vlan 10
name STAFF
exit
vlan 20
name LAB
exit
interface FastEthernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
exit
interface FastEthernet0/2
switchport trunk encapsulation dot1q
switchport mode trunk
exit
interface FastEthernet0/23
channel-group 1 mode active
exit
interface FastEthernet0/24
channel-group 1 mode active
exit
interface Port-channel1
switchport trunk encapsulation dot1q
switchport mode trunk
exit
ip routing
interface vlan 10
ip address 192.168.10.1 255.255.255.0
ip helper-address 10.0.0.9
standby version 2
standby 10 ip 192.168.10.254
standby 10 priority 105
standby 10 track GigabitEthernet0/1
standby 10 preempt
no shutdown
exit
interface vlan 20
ip address 192.168.20.1 255.255.255.0
ip helper-address 10.0.0.9
standby version 2
standby 20 ip 192.168.20.254
standby 20 preempt
no shutdown
exit
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
interface GigabitEthernet0/1
no switchport
ip address 10.0.0.2 255.255.255.252
no shutdown
exit
router ospf 1
router-id 1.1.1.1
network 10.0.0.0 0.0.0.3 area 0
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
passive-interface Vlan10
passive-interface Vlan20
exit
end
copy running-config startup-config
```

## DSW2

```
enable
configure terminal
vlan 10
name STAFF
exit
vlan 20
name LAB
exit
interface FastEthernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
exit
interface FastEthernet0/2
switchport trunk encapsulation dot1q
switchport mode trunk
exit
interface FastEthernet0/23
channel-group 1 mode active
exit
interface FastEthernet0/24
channel-group 1 mode active
exit
interface Port-channel1
switchport trunk encapsulation dot1q
switchport mode trunk
exit
ip routing
interface vlan 10
ip address 192.168.10.2 255.255.255.0
ip helper-address 10.0.0.9
standby version 2
standby 10 ip 192.168.10.254
standby 10 preempt
no shutdown
exit
interface vlan 20
ip address 192.168.20.2 255.255.255.0
ip helper-address 10.0.0.9
standby version 2
standby 20 ip 192.168.20.254
standby 20 priority 105
standby 20 track GigabitEthernet0/1
standby 20 preempt
no shutdown
exit
spanning-tree vlan 10 priority 8192
spanning-tree vlan 20 priority 4096
interface GigabitEthernet0/1
no switchport
ip address 10.0.0.6 255.255.255.252
no shutdown
exit
router ospf 1
router-id 2.2.2.2
network 10.0.0.4 0.0.0.3 area 0
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
passive-interface Vlan10
passive-interface Vlan20
exit
end
copy running-config startup-config
```

## R1

```
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 203.0.113.1
router ospf 1
router-id 9.9.9.9
network 10.0.0.0 0.0.0.3 area 0
network 10.0.0.4 0.0.0.3 area 0
network 10.0.0.9 0.0.0.0 area 0
default-information originate
exit
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.10.254
ip dhcp pool STAFF
network 192.168.10.0 255.255.255.0
default-router 192.168.10.254
exit
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp excluded-address 192.168.20.254
ip dhcp pool LAB
network 192.168.20.0 255.255.255.0
default-router 192.168.20.254
exit
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface GigabitEthernet0/0 overload
interface GigabitEthernet0/1
ip nat inside
exit
interface GigabitEthernet0/2
ip nat inside
exit
interface GigabitEthernet0/0
ip nat outside
exit
end
copy running-config startup-config
```

## Vérifier · Check

DSW1, DSW2: `show standby brief`, `show etherchannel summary`, `show spanning-tree vlan 10`, `show ip ospf neighbor`
R1: `show ip route ospf` (deux chemins par VLAN · two paths per VLAN), `show ip dhcp binding`, `show ip nat translations`
PC1: `ipconfig /all`, `tracert 198.51.100.10`

---

GARIN Théophile
