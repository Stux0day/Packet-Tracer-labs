# ACL : une liste d'accès standard · ACLs: a standard access list

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-standard-acl.pka`](01-standard-acl.pka)
- Corrigé · Solution file : [`01-standard-acl-solution.pkt`](01-standard-acl-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 5.6 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

`show access-lists` compte les correspondances de chaque ligne ; `show ip interface GigabitEthernet0/2` montre la liste
appliquée en sortie. · `show access-lists` counts the matches of each line; `show ip interface GigabitEthernet0/2` shows the
list applied outbound.

```
enable
configure terminal
access-list 10 deny 192.168.20.0 0.0.0.255
access-list 10 permit any
interface GigabitEthernet0/2
ip access-group 10 out
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur GUEST (*Desktop* → *Command Prompt*) · On GUEST: `ping 192.168.30.10` (échoue, R1 répond « Destination host unreachable » ·
fails, R1 answers “Destination host unreachable”), `ping 192.168.10.11` (réussit · succeeds) ; sur R1 · on R1: `show access-lists`

---

GARIN Théophile
