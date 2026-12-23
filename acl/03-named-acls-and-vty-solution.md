# ACL : listes nommées et accès à distance au routeur · ACLs: named lists and remote access to the router

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-named-acls-and-vty.pka`](03-named-acls-and-vty.pka)
- Corrigé · Solution file : [`03-named-acls-and-vty-solution.pkt`](03-named-acls-and-vty-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 5.6 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

R1 protège son mode privilégié : `enable` demande le mot de passe `class`. Taper `enable`, puis `class`, et coller le bloc
à partir de `configure terminal`. · R1 protects its privileged mode: `enable` asks for the password `class`. Type
`enable`, then `class`, and paste the block from `configure terminal` onwards.

## R1

Dans le mode d'une liste nommée, chaque ligne reçoit un numéro de séquence, 10, 20… : `no 20` y supprimerait la seule
ligne 20, `15 deny …` y insérerait une ligne entre 10 et 20. `ip access-group` filtre ce qui traverse une interface,
`access-class` les sessions Telnet ou SSH ouvertes sur R1 lui-même. · In a named list's mode, each line gets a sequence
number, 10, 20…: `no 20` there would remove line 20 alone, `15 deny …` would insert a line between 10 and 20.
`ip access-group` filters what goes through an interface, `access-class` the Telnet or SSH sessions opened on R1 itself.

```
enable
configure terminal
ip access-list extended GUEST-FILTER
deny ip 192.168.20.0 0.0.0.255 host 192.168.30.20
permit ip any any
exit
interface GigabitEthernet0/1
ip access-group GUEST-FILTER in
exit
ip access-list standard VTY-ADMIN
permit 192.168.10.0 0.0.0.255
exit
line vty 0 4
access-class VTY-ADMIN in
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur ADMIN (*Desktop* → *Command Prompt*) · On ADMIN: `telnet 192.168.10.1` (session ouverte : mot de passe `cisco`, puis
`enable` et `class` ; `exit` la ferme · session opened: password `cisco`, then `enable` and `class`; `exit` closes it),
`ping 192.168.30.20` (réussit · succeeds) ; sur GUEST · on GUEST: `telnet 192.168.20.1` (refusé · refused),
`ping 192.168.30.20` (échoue · fails), `ping 192.168.30.10` (réussit · succeeds) ; sur R1 · on R1: `show access-lists`
(numéros de séquence 10 et 20, nombre de correspondances de chaque ligne · sequence numbers 10 and 20, match count of
each line), `show ip interface GigabitEthernet0/1` (GUEST-FILTER en entrée · GUEST-FILTER inbound)

---

GARIN Théophile
