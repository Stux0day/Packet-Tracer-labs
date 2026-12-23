# Route flottante : un lien de secours entre deux sites · Floating static route: a backup link between two sites

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-backup-link.pka`](01-backup-link.pka)
- Corrigé · Solution file : [`01-backup-link-solution.pkt`](01-backup-link-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 3.3 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

Le `10` final est la distance administrative de la route : 1 par défaut pour une route statique, la plus petite l'emporte.
· The final `10` is the route's administrative distance: 1 by default for a static route, the lowest wins.

```
enable
configure terminal
ip route 192.168.2.0 255.255.255.0 10.0.12.2
ip route 192.168.2.0 255.255.255.0 10.0.21.2 10
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.1.0 255.255.255.0 10.0.21.1 10
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip route static` (une seule route, par · a single route, via 10.0.12.2, `[1/0]`), puis la panne ·
then the failure:

```
configure terminal
interface GigabitEthernet0/1
shutdown
end
show ip route static
```

La route par 10.0.21.2, `[10/0]`, a pris le relais ; sur PC1, `tracert 192.168.2.10` passe par 10.0.21.2 et
`ping 192.168.2.10` aboutit, une fois passés les premiers paquets, perdus. Rétablir le lien par `no shutdown` : la route
principale revient. · The route via 10.0.21.2, `[10/0]`, has taken over; on PC1, `tracert 192.168.2.10` goes through
10.0.21.2 and `ping 192.168.2.10` succeeds, once past the first packets, which are lost. Restore the link with
`no shutdown`: the main route comes back.

---

GARIN Théophile
