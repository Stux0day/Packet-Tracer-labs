# TFTP : sauvegarder, restaurer et mettre à jour un routeur · TFTP: backing up, restoring and upgrading a router

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-backup-restore-upgrade.pka`](01-backup-restore-upgrade.pka)
- Corrigé · Solution file : [`01-backup-restore-upgrade-solution.pkt`](01-backup-restore-upgrade-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.9 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1 : sauvegarder · back up

```
enable
copy running-config startup-config

copy running-config tftp:
192.168.1.5
R1-confg
```

## R2 : restaurer · restore

```
enable
copy tftp: running-config
192.168.1.5
R2-confg

```

Puis allumer G0/1 et garder le résultat · Then turn G0/1 on and keep the result:

```
configure terminal
interface GigabitEthernet0/1
no shutdown
end
copy running-config startup-config

```

Une sauvegarde ne contient pas `no shutdown` : `show running-config` n'affiche que `shutdown`, sur les interfaces éteintes. Sur un
routeur neuf, où elles le sont toutes, il faut donc les rallumer. · A backup does not contain `no shutdown`: `show running-config`
only shows `shutdown`, on interfaces that are off. On a new router, where they all are, they must therefore be turned on again.

## R1 : mettre à jour · upgrade

```
show flash:
copy tftp: flash:
192.168.1.5
c2900-universalk9-mz.SPA.155-3.M4a.bin

configure terminal
boot system flash:c2900-universalk9-mz.SPA.155-3.M4a.bin
end
copy running-config startup-config

reload

```

## Vérifier · Check

Sur SRV · On SRV: *Services* → *TFTP*, `R1-confg` dans la liste · in the list ; sur PC2 · on PC2: `ping 192.168.1.5`
Sur R1, après `reload` · On R1, after `reload`: `show version` (`Version 15.5(3)M4a`, `System image file is "flash0:
c2900-universalk9-mz.SPA.155-3.M4a.bin"`)

---

GARIN Théophile
