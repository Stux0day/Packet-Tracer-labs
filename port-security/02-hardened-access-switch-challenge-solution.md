# Sécurité, défi : un commutateur d'accès durci · Security, challenge: a hardened access switch

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-hardened-access-switch-challenge.pka`](02-hardened-access-switch-challenge.pka)
- Corrigé · Solution file : [`02-hardened-access-switch-challenge-solution.pkt`](02-hardened-access-switch-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.5, 5.7 · défi · challenge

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
vlan 999
name PARKING
exit
interface GigabitEthernet0/1
switchport mode access
switchport access vlan 10
exit
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
exit
interface FastEthernet0/2
switchport mode access
switchport access vlan 10
exit
interface FastEthernet0/1
switchport port-security
switchport port-security mac-address sticky
switchport port-security violation restrict
exit
interface FastEthernet0/2
switchport port-security
switchport port-security mac-address sticky
switchport port-security violation restrict
exit
interface FastEthernet0/1
spanning-tree portfast
spanning-tree bpduguard enable
exit
interface FastEthernet0/2
spanning-tree portfast
spanning-tree bpduguard enable
exit
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
interface GigabitEthernet0/1
ip dhcp snooping trust
exit
interface FastEthernet0/1
ip dhcp snooping limit rate 5
exit
interface FastEthernet0/2
ip dhcp snooping limit rate 5
exit
interface range FastEthernet0/3 - 24
switchport mode access
switchport access vlan 999
shutdown
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur SW1 · On SW1: `show port-security`, `show ip dhcp snooping binding` (deux baux · two leases), `show interfaces status` (Fa0/3 – 24 `disabled`)
Sur PC1 · On PC1: `ipconfig /renew`, `ping 192.168.10.1`

---

GARIN Théophile
