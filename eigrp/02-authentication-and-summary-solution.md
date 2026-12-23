# EIGRP, niveau 2 : authentifier les voisins et résumer les routes · EIGRP, level 2: authenticating neighbors and summarizing routes

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-authentication-and-summary.pka`](02-authentication-and-summary.pka)
- Corrigé · Solution file : [`02-authentication-and-summary-solution.pkt`](02-authentication-and-summary-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.5, 1.9 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Rien à configurer sur R3 : il profite du résumé fait par R1. · Nothing to configure on R3: it benefits from the summary made by R1.

## R1

Le résumé crée aussi, sur R1, une route vers Null0 : elle jette les paquets destinés à une partie du /22 qui n'existerait pas, au
lieu de les faire tourner en rond. · The summary also creates a route to Null0 on R1: it drops the packets meant for a part of the
/22 that would not exist, instead of letting them loop.

```
enable
configure terminal
key chain EIGRP-KEYS
key 1
key-string LABKEY
exit
exit
interface GigabitEthernet0/1
ip authentication mode eigrp 10 md5
ip authentication key-chain eigrp 10 EIGRP-KEYS
ip summary-address eigrp 10 172.16.0.0 255.255.252.0
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
key chain EIGRP-KEYS
key 1
key-string LABKEY
exit
exit
interface GigabitEthernet0/1
ip authentication mode eigrp 10 md5
ip authentication key-chain eigrp 10 EIGRP-KEYS
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R2 · On R2: `show ip eigrp neighbors` (R1 et R3 · R1 and R3) ; sur R3 · on R3: `show ip route eigrp` (une seule route · a single
route, `172.16.0.0/22`) ; sur R1 · on R1: `show ip route eigrp` (`172.16.0.0/22 is a summary, Null0`) ; sur PC1 · on PC1:
`ping 192.168.3.10`

---

GARIN Théophile
