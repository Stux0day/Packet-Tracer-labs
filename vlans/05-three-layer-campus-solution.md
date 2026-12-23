# VLAN : un réseau en couches, accès, distribution et cœur · VLANs: a layered network, access, distribution and core

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`05-three-layer-campus.pka`](05-three-layer-campus.pka)
- Corrigé · Solution file : [`05-three-layer-campus-solution.pkt`](05-three-layer-campus-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 1.2, 2.1, 3.4 · guidé · guided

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
vlan 30
name GUESTS
exit
interface FastEthernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
exit
interface FastEthernet0/2
switchport trunk encapsulation dot1q
switchport mode trunk
exit
ip routing
interface vlan 10
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface vlan 20
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
interface vlan 30
ip address 192.168.30.1 255.255.255.0
no shutdown
exit
interface GigabitEthernet0/1
no switchport
ip address 10.0.0.2 255.255.255.252
no shutdown
exit
router ospf 1
router-id 2.2.2.2
network 10.0.0.0 0.0.0.3 area 0
network 192.168.0.0 0.0.255.255 area 0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur DSW1 · On DSW1: `show interfaces trunk`, `show ip route` (trois · three `C` 192.168.x.0, un · one `O` 192.168.99.0), `show ip ospf neighbor`
Sur PC1 · On PC1: `tracert 192.168.99.10` (DSW1, CORE, SRV)

---

GARIN Théophile
