# ACL, défi : appliquer la politique d'une entreprise · ACLs, challenge: enforcing a company policy

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`04-company-policy-challenge.pka`](04-company-policy-challenge.pka)
- Corrigé · Solution file : [`04-company-policy-challenge-solution.pkt`](04-company-policy-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 5.6 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
ip access-list extended GUEST-IN
permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq www
exit
ip access-list extended GUEST-IN
deny ip 192.168.20.0 0.0.0.255 192.168.0.0 0.0.255.255
exit
ip access-list extended GUEST-IN
permit ip any any
exit
interface GigabitEthernet0/1
ip access-group GUEST-IN in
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

## R2

```
enable
configure terminal
ip access-list extended FILES-OUT
permit ip 192.168.10.0 0.0.0.255 host 192.168.30.20
exit
ip access-list extended FILES-OUT
deny ip any host 192.168.30.20
exit
ip access-list extended FILES-OUT
permit ip any any
exit
interface GigabitEthernet0/1
ip access-group FILES-OUT out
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

Sur R1 · On R1: `show access-lists` (les compteurs `matches` montrent quelle ligne a servi · the `matches` counters show which line was used)
Sur GUEST · On GUEST: `http://192.168.30.10` (ouvert · open), `ping 192.168.30.10` (refusé · denied), `ping 203.0.113.10` (réussi · successful)
Sur ADMIN · On ADMIN: `telnet 10.0.0.2` (mot de passe · password `cisco`)

---

GARIN Théophile
