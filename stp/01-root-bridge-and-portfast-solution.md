# STP : choisir le pont racine, protéger les ports d'accès · STP: choosing the root bridge, protecting access ports

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-root-bridge-and-portfast.pka`](01-root-bridge-and-portfast.pka)
- Corrigé · Solution file : [`01-root-bridge-and-portfast-solution.pkt`](01-root-bridge-and-portfast-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.5 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

Dans `show spanning-tree`, la priorité de SW1 s'affiche 4097 : 4096, plus le numéro du VLAN, 1
(*extended system ID*). · In `show spanning-tree`, SW1's priority shows as 4097: 4096, plus the VLAN number, 1
(*extended system ID*).

```
enable
configure terminal
spanning-tree vlan 1 priority 4096
end
copy running-config startup-config
```

## SW2

IOS avertit que PortFast ne convient qu'aux ports reliés à un poste : c'est le cas de Fa0/1, pas de G0/1 ni de G0/2,
reliés aux autres commutateurs. · IOS warns that PortFast only suits ports connected to a host: Fa0/1 is one, G0/1 and
G0/2, connected to the other switches, are not.

```
enable
configure terminal
spanning-tree vlan 1 priority 8192
interface FastEthernet0/1
spanning-tree portfast
spanning-tree bpduguard enable
exit
end
copy running-config startup-config
```

## SW3

SW3 garde la priorité par défaut, 32768 ; son port G0/2, vers SW2, se bloque. · SW3 keeps the default priority, 32768;
its G0/2 port, towards SW2, gets blocked.

```
enable
configure terminal
interface FastEthernet0/1
spanning-tree portfast
spanning-tree bpduguard enable
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur SW1 · On SW1: `show spanning-tree` (« This bridge is the root », priorité · priority 4097) ; sur SW3 · on SW3:
`show spanning-tree` (G0/2, vers · towards SW2: `Altn BLK`, le port bloqué · the blocked port) ; sur SW2 et SW3 · on SW2
and SW3: `show spanning-tree interface FastEthernet0/1 detail` ou · or `show running-config` ; sur PC1 · on PC1:
`ping 192.168.1.12`

---

GARIN Théophile
