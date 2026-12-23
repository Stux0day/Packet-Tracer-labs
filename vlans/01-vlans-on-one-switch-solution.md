# VLAN : un commutateur, deux VLAN · VLANs: one switch, two VLANs

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-vlans-on-one-switch.pka`](01-vlans-on-one-switch.pka)
- Corrigé · Solution file : [`01-vlans-on-one-switch-solution.pkt`](01-vlans-on-one-switch-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1 · guidé · guided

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
interface range FastEthernet0/1 - 2
switchport mode access
switchport access vlan 10
exit
interface range FastEthernet0/3 - 4
switchport mode access
switchport access vlan 20
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 (*Desktop* → *Command Prompt*) · On PC1: `ping 192.168.1.12` (réussit · succeeds), `ping 192.168.1.13`
(échoue · fails) ; sur SW1 · on SW1: `show vlan brief`

---

GARIN Théophile
