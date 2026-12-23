# NTP, défi : une hiérarchie d'horloges authentifiées · NTP, challenge: a hierarchy of authenticated clocks

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-clock-hierarchy-challenge.pka`](02-clock-hierarchy-challenge.pka)
- Corrigé · Solution file : [`02-clock-hierarchy-challenge-solution.pkt`](02-clock-hierarchy-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.2, 4.5, CCNP ENCOR (350-401 v1.2) 3.3 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
ntp master 3
ntp authenticate
ntp authentication-key 1 md5 NTPKEY
ntp trusted-key 1
clock timezone CET 1
service timestamps log datetime msec
logging host 192.168.1.10
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
ntp authenticate
ntp authentication-key 1 md5 NTPKEY
ntp trusted-key 1
ntp server 10.0.12.1 key 1
clock timezone CET 1
service timestamps log datetime msec
logging host 192.168.1.10
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
ntp authenticate
ntp authentication-key 1 md5 NTPKEY
ntp trusted-key 1
ntp server 10.0.13.1 key 1
clock timezone CET 1
service timestamps log datetime msec
logging host 192.168.1.10
end
copy running-config startup-config
```

## Vérifier · Check

Sur R2 et R3 · On R2 and R3: `show ntp status` (`Clock is synchronized, stratum 4`), au bout de quelques minutes · after a few minutes
Sur les trois · On all three: `show clock` (la même heure · the same time)
Sur SRV · On SRV: *Services* → *SYSLOG*, après un · after a `shutdown` / `no shutdown` sur un port · on a port

---

GARIN Théophile
