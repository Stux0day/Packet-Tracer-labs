# IPv6, défi : deux protocoles, une sortie vers Internet · IPv6, challenge: two protocols, one way out to the Internet

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`05-ipv6-routing-challenge.pka`](05-ipv6-routing-challenge.pka)
- Corrigé · Solution file : [`05-ipv6-routing-challenge-solution.pkt`](05-ipv6-routing-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.4, 1.9 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R2

`redistribute eigrp` emporte aussi la route par défaut qu'EIGRP a apprise de R3 : R1 n'a besoin de rien d'autre. · `redistribute eigrp` also
carries the default route that EIGRP has learned from R3: R1 needs nothing else.

```
enable
configure terminal
ipv6 router rip LAB
redistribute eigrp 10 metric 3
exit
interface GigabitEthernet0/1
ipv6 rip LAB enable
exit
ipv6 router eigrp 10
eigrp router-id 2.2.2.2
no shutdown
redistribute rip LAB metric 100000 10 255 1 1500
exit
interface GigabitEthernet0/2
ipv6 eigrp 10
exit
end
copy running-config startup-config
```

## R3

Le lien vers ISP n'est pas dans EIGRP : on n'échange pas ses routes avec le fournisseur. · The link to ISP is not in EIGRP: routes are not
exchanged with the provider.

```
enable
configure terminal
ipv6 route ::/0 2001:db8:ffff::1
ipv6 router eigrp 10
eigrp router-id 3.3.3.3
no shutdown
passive-interface GigabitEthernet0/0
redistribute static metric 100000 10 255 1 1500
exit
interface GigabitEthernet0/0
ipv6 eigrp 10
exit
interface GigabitEthernet0/1
ipv6 eigrp 10
exit
end
copy running-config startup-config
```

## Vérifier · Check

*Check Results* ne vérifie que la configuration : Packet Tracer n'évalue pas de ping IPv6 dans une activité. · *Check
Results* only checks the configuration: Packet Tracer cannot assess an IPv6 ping in an activity.

Sur R1 · On R1: `show ipv6 route` (`R ::/0 [120/3]`, `R 2001:DB8:ACAD:3::/64`) ; sur R3 · on R3: `show ipv6 route` (`EX 2001:DB8:ACAD:1::/64`
`[170/…]`) ; sur PC1 · on PC1: `ping 2001:db8:acad:3::10`, `ping 2001:db8:99::10`

---

GARIN Théophile
