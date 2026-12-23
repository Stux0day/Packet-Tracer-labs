# Pare-feu ASA : réseau interne, DMZ et Internet · ASA firewall: inside network, DMZ and Internet

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-inside-dmz-outside.pka`](01-inside-dmz-outside.pka)
- Corrigé · Solution file : [`01-inside-dmz-outside-solution.pkt`](01-inside-dmz-outside-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA Security · Former CCNA Security (210-260) · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Pourquoi un ASA et non un routeur ? C'est un appareil dont le pare-feu est le métier : il refuse tout ce qui monte vers une zone plus
sûre, sans qu'on le lui demande. Mot de passe de `enable` : aucun, Entrée. · Why an ASA and not a router? It is a device whose job is
to be a firewall: it refuses everything that goes up to a safer zone, without being asked. `enable` password: none, press Enter.

## ASA1

Dans Packet Tracer, `exit` tapé après `nat` quitte le mode de configuration tout entier : enchaîner directement, ou retaper
`configure terminal`. · In Packet Tracer, `exit` typed after `nat` leaves configuration mode altogether: carry on directly, or type
`configure terminal` again.

```
enable
configure terminal
interface GigabitEthernet1/1
nameif outside
security-level 0
ip address 203.0.113.2 255.255.255.248
no shutdown
interface GigabitEthernet1/2
nameif inside
security-level 100
ip address 192.168.1.1 255.255.255.0
no shutdown
interface GigabitEthernet1/3
nameif dmz
security-level 50
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
route outside 0.0.0.0 0.0.0.0 203.0.113.1
object network LAN
subnet 192.168.1.0 255.255.255.0
nat (inside,outside) dynamic interface
object network WEB
host 192.168.2.10
nat (dmz,outside) static 203.0.113.3
configure terminal
access-list OUTSIDE-IN extended permit tcp any host 192.168.2.10 eq www
access-group OUTSIDE-IN in interface outside
policy-map global_policy
class inspection_default
inspect icmp
inspect http
exit
service-policy global_policy global
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 · On PC1: `ping 198.51.100.10` et · and `ping 192.168.2.10`, `http://198.51.100.10` (*Desktop* → *Web Browser*)
Sur PC2 · On PC2: `http://203.0.113.3` affiche la page de WEB · shows WEB's page ; `ping 203.0.113.3` échoue · fails
Sur ASA1 · On ASA1: `show interface ip brief`, `show route` (zones), `show xlate`, `show access-list` (compteur `hitcnt` · counter)

---

GARIN Théophile
