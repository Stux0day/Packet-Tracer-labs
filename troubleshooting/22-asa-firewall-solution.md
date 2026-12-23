# Dépannage : un pare-feu ASA et sa DMZ · Troubleshooting: an ASA firewall and its DMZ

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`22-asa-firewall.pka`](22-asa-firewall.pka)
- Corrigé · Solution file : [`22-asa-firewall-solution.pkt`](22-asa-firewall-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA Security · Former CCNA Security (210-260) · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| PC1 ne joint pas WEB, mais WEB joint PC1 · PC1 does not reach WEB, but WEB reaches PC1 | `security-level 10` sur inside, au lieu de 100 : la DMZ, à 50, passe pour plus sûre · `security-level 10` on inside, instead of 100: the DMZ, at 50, is considered safer |
| ASA1 ne joint rien au-delà d'ISP · ASA1 reaches nothing beyond ISP | La route par défaut vise 203.0.113.4, au lieu de 203.0.113.1 · The default route aims at 203.0.113.4, instead of 203.0.113.1 |
| PC1 ne joint toujours pas PC2 · PC1 still does not reach PC2 | L'objet LAN n'a pas de règle `nat` : ISP ne sait pas répondre à 192.168.1.10 · The LAN object has no `nat` rule: ISP cannot answer 192.168.1.10 |
| PC2 n'ouvre pas la page de WEB, à http://203.0.113.3 · PC2 cannot open the page of WEB, at http://203.0.113.3 | La liste OUTSIDE-IN n'est appliquée à aucune interface · The OUTSIDE-IN list is applied to no interface |

## ASA1

Les deux dernières lignes remettent en route l'inspection, que Packet Tracer fige quand on l'applique : sans elles, après le changement de niveau,
les réponses aux pings restent bloquées. · The last two lines restart inspection, which Packet Tracer freezes when it is applied: without them,
after the level change, the replies to pings stay blocked.

```
enable
configure terminal
interface GigabitEthernet1/2
security-level 100
exit
no route outside 0.0.0.0 0.0.0.0 203.0.113.4
route outside 0.0.0.0 0.0.0.0 203.0.113.1
object network LAN
nat (inside,outside) dynamic interface
configure terminal
access-group OUTSIDE-IN in interface outside
no service-policy global_policy global
service-policy global_policy global
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 · On PC1: `ping 198.51.100.10`, `ping 192.168.2.10`
Sur WEB · On WEB: `ping 192.168.1.10` (échoue · fails)
Sur PC2 · On PC2: *Desktop* → *Web Browser*, `http://203.0.113.3`

---

GARIN Théophile
