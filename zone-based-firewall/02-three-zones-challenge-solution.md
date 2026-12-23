# Pare-feu à zones, défi : ajouter une DMZ · Zone-based firewall, challenge: adding a DMZ

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-three-zones-challenge.pka`](02-three-zones-challenge.pka)
- Corrigé · Solution file : [`02-three-zones-challenge-solution.pkt`](02-three-zones-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA Security · Former CCNA Security (210-260) · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
zone security INSIDE
exit
zone security OUTSIDE
exit
zone security DMZ
exit
class-map type inspect match-any USERS
match protocol http
match protocol https
match protocol icmp
exit
class-map type inspect match-any PUBLIC
match protocol http
match protocol icmp
exit
policy-map type inspect IN-TO-ANY
class type inspect USERS
inspect
exit
exit
policy-map type inspect OUT-TO-DMZ
class type inspect PUBLIC
inspect
exit
exit
zone-pair security IN-OUT source INSIDE destination OUTSIDE
service-policy type inspect IN-TO-ANY
exit
zone-pair security IN-DMZ source INSIDE destination DMZ
service-policy type inspect IN-TO-ANY
exit
zone-pair security OUT-DMZ source OUTSIDE destination DMZ
service-policy type inspect OUT-TO-DMZ
exit
interface GigabitEthernet0/0
zone-member security INSIDE
exit
interface GigabitEthernet0/1
zone-member security OUTSIDE
exit
interface GigabitEthernet0/2
zone-member security DMZ
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show zone security`, `show zone-pair security`
Sur PC3 · On PC3: `http://192.168.2.10` (ouvert · open), `ping 192.168.1.10` (échoue · fails)
Sur WEB · On WEB: `ping 192.168.1.10` (échoue · fails)

---

GARIN Théophile
