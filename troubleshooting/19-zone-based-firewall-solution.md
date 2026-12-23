# Dépannage : un pare-feu à trois zones · Troubleshooting: a firewall with three zones

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`19-zone-based-firewall.pka`](19-zone-based-firewall.pka)
- Corrigé · Solution file : [`19-zone-based-firewall-solution.pkt`](19-zone-based-firewall-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA Security · Former CCNA Security (210-260) · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| PC1 ne reçoit aucune réponse à ses pings · PC1 gets no answer to its pings | La classe USERS ne contient pas `icmp` · The USERS class does not contain `icmp` |
| Personne ne joint WEB · Nobody reaches WEB | G0/2 n'est membre d'aucune zone · G0/2 is a member of no zone |
| PC3 ne joint toujours pas WEB · PC3 still does not reach WEB | La paire OUT-DMZ va de DMZ vers OUTSIDE, à l'envers · The OUT-DMZ pair goes from DMZ to OUTSIDE, the wrong way round |
| Les demandes de PC3 arrivent, les réponses se perdent · PC3's requests arrive, the replies get lost | OUT-TO-DMZ : `pass` laisse passer un seul sens, `inspect` retient la connexion et admet la réponse · `pass` lets a single direction through, `inspect` keeps track of the connection and admits the reply |

## R1

```
enable
configure terminal
class-map type inspect match-any USERS
match protocol icmp
exit
interface GigabitEthernet0/2
zone-member security DMZ
exit
policy-map type inspect OUT-TO-DMZ
class type inspect PUBLIC
no pass
inspect
exit
exit
no zone-pair security OUT-DMZ source DMZ destination OUTSIDE
zone-pair security OUT-DMZ source OUTSIDE destination DMZ
service-policy type inspect OUT-TO-DMZ
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 · On PC1: `ping 203.0.113.10`, `ping 192.168.2.10` ; sur PC3 · on PC3: `ping 192.168.2.10` (réussis · successful), `ping 192.168.1.10` (échoue · fails)
Sur PC3 · On PC3: *Desktop* → *Web Browser*, `http://192.168.2.10`
Sur R1 · On R1: `show zone-pair security`

---

GARIN Théophile
