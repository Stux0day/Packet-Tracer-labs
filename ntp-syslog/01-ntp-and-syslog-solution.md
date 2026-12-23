# NTP et syslog : l'heure et les journaux centralisés · NTP and syslog: central time and logs

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-ntp-and-syslog.pka`](01-ntp-and-syslog.pka)
- Corrigé · Solution file : [`01-ntp-and-syslog-solution.pkt`](01-ntp-and-syslog-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.2, 4.5 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

`logging host 192.168.1.10` s'affiche `logging 192.168.1.10` dans la configuration. · `logging host 192.168.1.10`
shows as `logging 192.168.1.10` in the configuration.

```
enable
configure terminal
ntp server 192.168.1.10
clock timezone CET 1
service timestamps log datetime msec
logging host 192.168.1.10
end
copy running-config startup-config
```

## SW1

```
enable
configure terminal
ntp server 192.168.1.10
clock timezone CET 1
service timestamps log datetime msec
logging host 192.168.1.10
end
copy running-config startup-config
```

Pour produire un message : sur SW1, `interface FastEthernet0/24`, `shutdown`, puis `no shutdown` ; il apparaît sur SRV,
*Services* → *SYSLOG*. · To produce a message: on SW1, `interface FastEthernet0/24`, `shutdown`, then `no shutdown`; it
shows up on SRV, *Services* → *SYSLOG*.

## Vérifier · Check

Sur R1 et SW1 · On R1 and SW1: `show ntp status` (« Clock is synchronized », au bout de deux à trois minutes · after two to
three minutes), `show clock`, `show logging` (« Logging to 192.168.1.10 ») ; sur SRV · on SRV: *Services* → *SYSLOG*

---

GARIN Théophile
