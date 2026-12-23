# Pare-feu à zones sur un routeur · Zone-based firewall on a router

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-zone-based-firewall.pka`](01-zone-based-firewall.pka)
- Corrigé · Solution file : [`01-zone-based-firewall-solution.pkt`](01-zone-based-firewall-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA Security · Former CCNA Security (210-260) · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Pourquoi un 2911 avec la licence `securityk9`, déjà active ici ? Sans elle, le routeur refuse `zone security`. · Why a 2911
with the `securityk9` license, already active here? Without it, the router refuses `zone security`.

## R1

Dès qu'une interface entre dans une zone, plus rien ne passe entre elle et l'autre zone, sauf ce qu'autorise une paire de
zones : d'où les interfaces en dernier. · As soon as an interface joins a zone, nothing passes between it and the other
zone any more, except what a zone pair allows: hence the interfaces last.

```
enable
configure terminal
zone security INSIDE
exit
zone security OUTSIDE
exit
class-map type inspect match-any WEB-TRAFFIC
match protocol http
match protocol https
match protocol icmp
exit
policy-map type inspect IN-TO-OUT
class type inspect WEB-TRAFFIC
inspect
exit
exit
zone-pair security IN-OUT source INSIDE destination OUTSIDE
service-policy type inspect IN-TO-OUT
exit
interface GigabitEthernet0/0
zone-member security INSIDE
exit
interface GigabitEthernet0/1
zone-member security OUTSIDE
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 · On PC1: `ping 203.0.113.10` aboutit · succeeds ; *Desktop* → *Web Browser* → `http://203.0.113.10` affiche la page
· shows the page ; `ftp 203.0.113.10` échoue : FTP n'est pas dans la classe · fails: FTP is not in the class

Sur PC3 · On PC3: `ping 192.168.1.10` échoue · fails

Sur R1 · On R1: `show zone security`, `show policy-map type inspect zone-pair sessions`

---

GARIN Théophile
