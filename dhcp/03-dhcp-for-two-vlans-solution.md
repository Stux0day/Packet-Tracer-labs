# DHCP : un pool par VLAN · DHCP: one pool per VLAN

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-dhcp-for-two-vlans.pka`](03-dhcp-for-two-vlans.pka)
- Corrigé · Solution file : [`03-dhcp-for-two-vlans-solution.pkt`](03-dhcp-for-two-vlans-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1, 4.3 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

Un pool par VLAN : R1 prend celui dont le réseau contient l'adresse de la sous-interface qui reçoit la demande, sans
relais ; les exclusions avant les pools. · One pool per VLAN: R1 picks the one whose network contains the address of the
subinterface that receives the request, with no relay; the exclusions before the pools.

```
enable
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool STAFF
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 198.51.100.53
exit
ip dhcp pool GUESTS
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 198.51.100.53
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur chaque PC (*Desktop* → *Command Prompt*) · On each PC: `ipconfig /renew`, puis · then `ipconfig /all`. PC1 et · and
PC2 (VLAN 10) : adresse à partir de · address from 192.168.10.11, passerelle · gateway 192.168.10.1 ; PC3 et · and PC4
(VLAN 20) : à partir de · from 192.168.20.11, passerelle · gateway 192.168.20.1 ; DNS 198.51.100.53. Sur PC1 · On PC1:
`ping` vers l'adresse reçue par PC3 · to the address PC3 received ; sur R1 · on R1: `show ip dhcp binding` (quatre baux ·
four leases, two per VLAN · deux par VLAN), `show ip dhcp pool`

Un `ipconfig /renew` tapé moins d'une minute après l'ouverture du fichier peut échouer (« DHCP request failed ») : les ports
du commutateur ne transmettent pas encore. Les PC du corrigé redemandent d'eux-mêmes leur adresse à l'ouverture. · An
`ipconfig /renew` typed less than a minute after opening the file may fail: the switch ports are not forwarding yet. The
PCs in the solution file request their address by themselves when it opens.

---

GARIN Théophile
