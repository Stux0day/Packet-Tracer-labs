# EtherChannel : agréger deux liens avec LACP · EtherChannel: bundling two links with LACP

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-lacp-etherchannel-trunk.pka`](01-lacp-etherchannel-trunk.pka)
- Corrigé · Solution file : [`01-lacp-etherchannel-trunk-solution.pkt`](01-lacp-etherchannel-trunk-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.4 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

`channel-group 1` crée l'interface Port-channel1 ; `switchport mode trunk`, tapé sur Port-channel1, s'applique aussi à
ses deux ports, G0/1 et G0/2. · `channel-group 1` creates the Port-channel1 interface; `switchport mode trunk`, typed on
Port-channel1, also applies to its two ports, G0/1 and G0/2.

```
enable
configure terminal
interface range GigabitEthernet0/1 - 2
channel-group 1 mode active
exit
interface Port-channel1
switchport mode trunk
exit
end
copy running-config startup-config
```

## SW2

La même configuration que SW1. Au moins une extrémité doit être en mode `active` : deux extrémités `passive`
attendent chacune que l'autre négocie, et le groupe ne se forme pas. · The same configuration as SW1. At least one end
must be in `active` mode: two `passive` ends each wait for the other to negotiate, and the bundle never forms.

```
enable
configure terminal
interface range GigabitEthernet0/1 - 2
channel-group 1 mode active
exit
interface Port-channel1
switchport mode trunk
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur SW1 · On SW1: `show etherchannel summary` (`Po1(SU)`, ses deux ports marqués `(P)` · its two ports flagged `(P)`),
`show interfaces trunk` (Po1, VLAN 10 et 20 · VLANs 10 and 20) ; sur PC1 (*Desktop* → *Command Prompt*) · on PC1:
`ping 192.168.10.12` (une trentaine de secondes après la configuration · about thirty seconds after configuring)

---

GARIN Théophile
