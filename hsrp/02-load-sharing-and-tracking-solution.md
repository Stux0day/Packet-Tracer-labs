# HSRP, niveau 2 : partager la charge et suivre la sortie · HSRP, level 2: sharing the load and tracking the way out

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-load-sharing-and-tracking.pka`](02-load-sharing-and-tracking.pka)
- Corrigé · Solution file : [`02-load-sharing-and-tracking-solution.pkt`](02-load-sharing-and-tracking-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 3.3 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

Une interface suivie qui tombe retire 10 à la priorité : 105 devient 95, sous les 100 de R2, qui prend la place grâce à
`preempt`. · A tracked interface that goes down takes 10 off the priority: 105 becomes 95, below R2's 100, and R2 takes over
thanks to `preempt`.

```
enable
configure terminal
interface GigabitEthernet0/0
standby version 2
standby 1 ip 192.168.1.254
standby 2 ip 192.168.1.253
standby 1 priority 105
standby 1 preempt
standby 1 track GigabitEthernet0/1
standby 2 preempt
exit
end
copy running-config startup-config
```

## R2

L'image de R1 : actif pour le groupe 2. · R1's mirror image: active for group 2.

```
enable
configure terminal
interface GigabitEthernet0/0
standby version 2
standby 1 ip 192.168.1.254
standby 2 ip 192.168.1.253
standby 2 priority 105
standby 2 preempt
standby 2 track GigabitEthernet0/1
standby 1 preempt
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show standby brief` (groupe 1 `Active`, groupe 2 `Standby`) ; sur PC1 · on PC1: `tracert 192.168.3.10` (par · through
192.168.1.1) ; sur PC2 · on PC2: (par · through 192.168.1.2)

Puis la panne de la sortie de R1 · Then the failure of R1's way out:

```
configure terminal
interface GigabitEthernet0/1
shutdown
end
show standby brief
```

La priorité de R1 tombe à 95, le groupe 1 passe à R2, et PC1 joint toujours SRV. Rétablir par `no shutdown`. · R1's priority drops
to 95, group 1 moves to R2, and PC1 still reaches SRV. Restore with `no shutdown`.

---

GARIN Théophile
