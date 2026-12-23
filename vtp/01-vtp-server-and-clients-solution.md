# VTP : propager les VLAN depuis un serveur · VTP: propagating VLANs from a server

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-vtp-server-and-clients.pka`](01-vtp-server-and-clients.pka)
- Corrigé · Solution file : [`01-vtp-server-and-clients-solution.pkt`](01-vtp-server-and-clients-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA · Former CCNA (200-125) · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

Le mode serveur est le mode par défaut : rien à taper pour lui. · Server mode is the default: nothing to type for it.

```
enable
configure terminal
vtp domain LAB
vtp password cisco
vlan 10
name STAFF
exit
vlan 20
name GUESTS
exit
end
copy running-config startup-config
```

## SW2

Après `vtp mode client`, `show vlan brief` montre les VLAN reçus de SW1, STAFF et GUESTS. · After `vtp mode client`,
`show vlan brief` shows the VLANs received from SW1, STAFF and GUESTS.

```
enable
configure terminal
vtp domain LAB
vtp password cisco
vtp mode client
end
copy running-config startup-config
```

## SW3

```
enable
configure terminal
vtp domain LAB
vtp password cisco
vtp mode client
end
copy running-config startup-config
```

## Vérifier · Check

Sur chaque commutateur · On each switch: `show vtp status` (domaine LAB, mode, numéro de révision · domain LAB, mode,
revision number), `show vlan brief` (VLAN 10 STAFF et 20 GUESTS, appris par SW2 et SW3 · learned by SW2 and SW3) ; sur
PC1 · on PC1: `ping 192.168.10.13`

---

GARIN Théophile
