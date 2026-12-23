# Dépannage : routes statiques · Troubleshooting: static routes

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`06-static-routing.pka`](06-static-routing.pka)
- Corrigé · Solution file : [`06-static-routing-solution.pkt`](06-static-routing-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 3.1, 3.3 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| R1 : `show ip route` n'a pas de route par défaut · no default route in `show ip route` | prochain saut 10.0.21.2 au lieu de 10.0.12.2 : injoignable, la route n'est pas installée · next hop 10.0.21.2 instead of 10.0.12.2: unreachable, so the route is not installed |
| PC3 : `tracert 192.168.4.10` passe et repasse par R2 et R3 · `tracert 192.168.4.10` goes back and forth between R2 and R3 | la route par défaut de R2 pointe vers R3, qui renvoie vers R2 : une boucle · R2's default route points to R3, which sends back to R2: a loop |
| PC3 injoignable depuis R2, une fois la boucle réparée · PC3 unreachable from R2, once the loop is fixed | R2 : masque 255.255.255.128, qui s'arrête à 192.168.3.127 ; la mauvaise route par défaut cachait cette panne · mask 255.255.255.128, which stops at 192.168.3.127; the wrong default route was hiding this fault |
| PC3 vers SRV : rien ne revient · PC3 to SRV: nothing comes back | R4 n'a pas de route vers 192.168.3.0/24 · R4 has no route to 192.168.3.0/24 |

## R1

```
enable
configure terminal
no ip route 0.0.0.0 0.0.0.0 10.0.21.2
ip route 0.0.0.0 0.0.0.0 10.0.12.2
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
no ip route 0.0.0.0 0.0.0.0 10.0.23.2
ip route 0.0.0.0 0.0.0.0 10.0.24.2
no ip route 192.168.3.0 255.255.255.128 10.0.23.2
ip route 192.168.3.0 255.255.255.0 10.0.23.2
end
copy running-config startup-config
```

## R4

```
enable
configure terminal
ip route 192.168.3.0 255.255.255.0 10.0.24.1
end
copy running-config startup-config
```

## Vérifier · Check

Sur R2 · On R2: `show ip route static` (trois routes · three routes : 192.168.1.0/24, 192.168.3.0/24, 0.0.0.0/0 via 10.0.24.2)
Sur PC3 · On PC3: `tracert 192.168.4.10` (R3, R2, R4, SRV)
Sur PC1 · On PC1: `ping 192.168.3.200`, `ping 192.168.4.10`

---

GARIN Théophile
