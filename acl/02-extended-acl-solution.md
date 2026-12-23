# ACL : une liste d'accès étendue · ACLs: an extended access list

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-extended-acl.pka`](02-extended-acl.pka)
- Corrigé · Solution file : [`02-extended-acl-solution.pkt`](02-extended-acl-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 5.6 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

L'ordre compte : une liste se lit de haut en bas, et la première ligne qui correspond décide. Saisi `eq 80`, le port
s'affiche `eq www`. · Order matters: a list is read from top to bottom, and the first matching line decides. Typed
`eq 80`, the port shows as `eq www`.

```
enable
configure terminal
access-list 100 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq www
access-list 100 permit icmp 192.168.20.0 0.0.0.255 host 192.168.30.10
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
access-list 100 permit ip any any
interface GigabitEthernet0/1
ip access-group 100 in
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur GUEST · On GUEST: `ping 192.168.30.10` (réussit · succeeds), `ping 192.168.30.20` (échoue · fails) ; *Desktop* → *Web
Browser* : `http://192.168.30.10` (s'affiche · loads), `http://192.168.30.20` (refusé · denied) ; sur R1 · on R1:
`show access-lists`

---

GARIN Théophile
