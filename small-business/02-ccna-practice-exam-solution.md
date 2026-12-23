# Synthèse : un siège et une agence, façon examen CCNA · Capstone: headquarters and a branch, CCNA exam style

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-ccna-practice-exam.pka`](02-ccna-practice-exam.pka)
- Corrigé · Solution file : [`02-ccna-practice-exam-solution.pkt`](02-ccna-practice-exam-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1, 2.4, 2.5, 3.3, 3.4, 4.1, 4.6, 4.8, 5.6, 5.7 · synthèse · capstone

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
name GUESTS
exit
vlan 30
name SERVERS
exit
interface GigabitEthernet0/1
channel-group 1 mode active
exit
interface GigabitEthernet0/2
channel-group 1 mode active
exit
interface Port-channel1
switchport mode trunk
exit
interface FastEthernet0/24
switchport mode trunk
exit
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
spanning-tree portfast
exit
spanning-tree vlan 10,20,30 priority 4096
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
name GUESTS
exit
vlan 30
name SERVERS
exit
interface GigabitEthernet0/1
channel-group 1 mode active
exit
interface GigabitEthernet0/2
channel-group 1 mode active
exit
interface Port-channel1
switchport mode trunk
exit
interface FastEthernet0/1
switchport mode access
switchport access vlan 20
spanning-tree portfast
exit
interface FastEthernet0/2
switchport mode access
switchport access vlan 30
spanning-tree portfast
exit
interface FastEthernet0/1
switchport port-security
switchport port-security mac-address sticky
switchport port-security violation restrict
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
ip nat inside
exit
interface GigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
ip nat inside
exit
interface GigabitEthernet0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
ip nat inside
exit
interface GigabitEthernet0/0
no shutdown
exit
interface GigabitEthernet0/1
ip address 203.0.113.2 255.255.255.252
ip nat outside
no shutdown
exit
interface GigabitEthernet0/2
ip address 10.0.0.1 255.255.255.252
ip nat inside
no shutdown
exit
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool STAFF
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 192.168.30.10
exit
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool GUESTS
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 192.168.30.10
exit
ip dhcp excluded-address 192.168.40.1 192.168.40.10
ip dhcp pool BRANCH
network 192.168.40.0 255.255.255.0
default-router 192.168.40.1
dns-server 192.168.30.10
exit
router ospf 1
router-id 1.1.1.1
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
network 192.168.30.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
default-information originate
exit
ip route 0.0.0.0 0.0.0.0 203.0.113.1
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
ip access-list extended GUESTS-IN
deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
permit ip any any
exit
interface GigabitEthernet0/0.20
ip access-group GUESTS-IN in
exit
ip domain-name lab.local
username admin secret cisco
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 4
login local
transport input ssh
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface GigabitEthernet0/1
ip address 10.0.0.2 255.255.255.252
no shutdown
exit
interface GigabitEthernet0/0
ip address 192.168.40.1 255.255.255.0
ip helper-address 10.0.0.1
no shutdown
exit
router ospf 1
router-id 2.2.2.2
network 192.168.40.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
exit
end
copy running-config startup-config
```

## Vérifier · Check

SW1, SW2: `show etherchannel summary`, `show interfaces trunk`, `show spanning-tree vlan 10`
R1: `show ip ospf neighbor`, `show ip dhcp binding`, `show ip nat translations`, `show access-lists`
PC1: `ping 192.168.30.10`, `ping 198.51.100.10`, `ssh -l admin 192.168.10.1`
PC2: `ping 192.168.30.10` (échoue · fails), `ping 198.51.100.10`
PC3: `ipconfig /all` (serveur DHCP · DHCP server 10.0.0.1), `ping 198.51.100.10`

---

GARIN Théophile
