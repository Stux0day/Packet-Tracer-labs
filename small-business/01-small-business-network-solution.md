# Synthèse : le réseau d'une petite entreprise · Capstone: a small business network

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-small-business-network.pka`](01-small-business-network.pka)
- Corrigé · Solution file : [`01-small-business-network-solution.pkt`](01-small-business-network-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1, 3.4, 4.1, 5.6 · synthèse · capstone

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Rien à configurer sur ISP, ni sur SRV et WEB, déjà adressés. · Nothing to configure on ISP, nor on SRV and WEB, already
addressed.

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
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
exit
interface FastEthernet0/2
switchport mode access
switchport access vlan 20
exit
interface FastEthernet0/3
switchport mode access
switchport access vlan 10
exit
interface GigabitEthernet0/1
switchport mode trunk
exit
end
copy running-config startup-config
```

## R1

Les demandes DHCP des invités passent l'ACL 100 : elles partent de 0.0.0.0, que seule la seconde ligne concerne. · The
guests' DHCP requests pass ACL 100: they come from 0.0.0.0, which only the second line matches.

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
interface GigabitEthernet0/1
ip address 10.0.0.1 255.255.255.252
no shutdown
exit
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool STAFF
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
exit
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool GUESTS
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
exit
router ospf 1
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
exit
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 permit ip any any
interface GigabitEthernet0/0.20
ip access-group 100 in
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface GigabitEthernet0/0
ip address 10.0.0.2 255.255.255.252
ip nat inside
no shutdown
exit
interface GigabitEthernet0/1
ip address 203.0.113.2 255.255.255.252
ip nat outside
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 203.0.113.1
router ospf 1
network 10.0.0.0 0.0.0.3 area 0
default-information originate
exit
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
end
copy running-config startup-config
```

## PC1, PC2

Redemander une adresse (*Desktop* → *Command Prompt*) · Ask for an address:

```
ipconfig /renew
```

## Vérifier · Check

Sur PC1 · On PC1: `ipconfig` (192.168.10.11 ou plus · or above), `ping 198.51.100.10`, `ping 192.168.10.5`
Sur PC2 · On PC2: `ipconfig` (192.168.20.11 ou plus · or above), `ping 198.51.100.10`, `ping 192.168.10.5` (refusé par
l'ACL · denied by the ACL: « Destination host unreachable »)
Sur SW1 · On SW1: `show vlan brief`, `show interfaces trunk`
Sur R1 · On R1: `show ip dhcp binding`, `show ip route ospf` (`O*E2 0.0.0.0/0`, la route par défaut de R2 · R2's default
route), `show access-lists`
Sur R2 · On R2: `show ip ospf neighbor` (`FULL`), `show ip nat translations`, juste après un ping · right after a ping

---

GARIN Théophile
