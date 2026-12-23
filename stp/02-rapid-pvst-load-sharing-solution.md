# STP : un pont racine par VLAN (Rapid PVST+) · STP: one root bridge per VLAN (Rapid PVST+)

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-rapid-pvst-load-sharing.pka`](02-rapid-pvst-load-sharing.pka)
- Corrigé · Solution file : [`02-rapid-pvst-load-sharing-solution.pkt`](02-rapid-pvst-load-sharing-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.5 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Les trois commutateurs sont déjà en Rapid PVST+ (`spanning-tree mode rapid-pvst`, dans la configuration de départ). Rien
à configurer sur SW3, qui garde la priorité par défaut, 32768, dans les deux VLAN. · The three switches already run
Rapid PVST+ (`spanning-tree mode rapid-pvst`, in the starting configuration). Nothing to configure on SW3, which keeps
the default priority, 32768, in both VLANs.

## SW1

Racine du VLAN 10, racine de secours du VLAN 20. Dans `show spanning-tree vlan 10`, la priorité de SW1 s'affiche 4106 :
4096, plus le numéro du VLAN, 10 (*extended system ID*) ; dans le VLAN 20, 8212. · Root of VLAN 10, backup root of
VLAN 20. In `show spanning-tree vlan 10`, SW1's priority shows as 4106: 4096, plus the VLAN number, 10
(*extended system ID*); in VLAN 20, 8212.

```
enable
configure terminal
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
end
copy running-config startup-config
```

## SW2

L'inverse de SW1 : racine du VLAN 20 (priorité affichée 4116), racine de secours du VLAN 10 (8202). · The reverse of
SW1: root of VLAN 20 (priority shown as 4116), backup root of VLAN 10 (8202).

```
enable
configure terminal
spanning-tree vlan 20 priority 4096
spanning-tree vlan 10 priority 8192
end
copy running-config startup-config
```

## Vérifier · Check

Sur chaque commutateur · On each switch: `show spanning-tree summary` (« Switch is in rapid-pvst mode », dès le départ ·
from the start) ; sur SW1 · on SW1: `show spanning-tree vlan 10` (« This bridge is the root », priorité · priority
4106) ; sur SW2 · on SW2: `show spanning-tree vlan 20` (« This bridge is the root », priorité · priority 4116) ;
sur SW3 · on SW3: `show spanning-tree vlan 10` (G0/2, vers · towards SW2: `Altn BLK`) et · and
`show spanning-tree vlan 20` (G0/1, vers · towards SW1: `Altn BLK`), le port bloqué change avec le VLAN · the blocked
port depends on the VLAN ; sur PC1 · on PC1: `ping 192.168.10.12` ; sur PC3 · on PC3: `ping 192.168.20.12`

---

GARIN Théophile
