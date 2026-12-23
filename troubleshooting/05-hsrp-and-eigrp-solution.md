# Dépannage : HSRP et EIGRP, une passerelle redondante qui ne l'est plus · Troubleshooting: HSRP and EIGRP, a redundant gateway that no longer is

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`05-hsrp-and-eigrp.pka`](05-hsrp-and-eigrp.pka)
- Corrigé · Solution file : [`05-hsrp-and-eigrp-solution.pkt`](05-hsrp-and-eigrp-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.9, CCNP ENCOR (350-401 v1.2) 3.3 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| R1 n'a aucun voisin EIGRP · R1 has no EIGRP neighbor | R1 : `passive-interface default`, sans exception pour G0/1 · with no exception for G0/1 |
| R2 non plus · Neither does R2 | R3 : 10.0.23.0/30 absent d'EIGRP · missing from EIGRP |
| R1 et R2 sont tous deux actifs · R1 and R2 are both active | R2 : HSRP version 1, contre 2 sur R1 · against 2 on R1 |
| La sortie de R1 coupée, il reste actif · With its way out cut, R1 stays active | R1 : G0/1 n'est pas suivie · is not tracked |

## R1

La quatrième panne ne se voit pas tant que tout va bien : une redondance se teste en coupant ce qu'elle doit remplacer. · The fourth fault
does not show as long as all is well: redundancy is tested by cutting what it is meant to replace.

```
enable
configure terminal
router eigrp 10
no passive-interface GigabitEthernet0/1
exit
interface GigabitEthernet0/0
standby 1 track GigabitEthernet0/1
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface GigabitEthernet0/0
standby version 2
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router eigrp 10
network 10.0.23.0 0.0.0.3
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R3 · On R3: `show ip eigrp neighbors` (deux voisins · two neighbors) ; sur R1 et R2 · on R1 and R2: `show standby brief` (un `Active`, un ·
one `Standby`) ; sur PC1 · on PC1: `ping 192.168.3.10`

Puis · Then `shutdown` sur · on G0/1 de R1 : R2 devient actif et PC1 joint toujours SRV. Rétablir par `no shutdown`. · of R1: R2 becomes active
and PC1 still reaches SRV. Restore with `no shutdown`.

---

GARIN Théophile
