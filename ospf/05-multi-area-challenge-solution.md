# OSPF, défi : zones, résumé et choix du chemin · OSPF, challenge: areas, summary and path selection

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`05-multi-area-challenge.pka`](05-multi-area-challenge.pka)
- Corrigé · Solution file : [`05-multi-area-challenge-solution.pkt`](05-multi-area-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 3.2 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

`area 1 range` se tape sur le routeur de bordure, le seul à voir les deux zones, et en dernier, une fois les routes échangées : tapé
d'un bloc avec le reste, et dans le corrigé rouvert, Packet Tracer affiche le résumé en /24. · `area 1 range` is typed on the area
border router, the only one that sees both areas, and last, once the routes have been exchanged: typed in one go with the rest, and in
the reopened solution file, Packet Tracer shows the summary as a /24.

```
enable
configure terminal
router ospf 1
router-id 1.1.1.1
network 10.0.12.0 0.0.0.3 area 0
network 10.0.13.0 0.0.0.3 area 0
network 172.16.0.0 0.0.1.255 area 1
area 1 range 172.16.0.0 255.255.254.0
auto-cost reference-bandwidth 10000
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/2
ip ospf cost 100
exit
end
copy running-config startup-config
```

## R2

`auto-cost` avertit que la référence doit être la même partout : d'où les trois routeurs. · `auto-cost` warns that the reference must be
the same everywhere: hence the three routers.

```
enable
configure terminal
router ospf 1
router-id 2.2.2.2
network 10.0.12.0 0.0.0.3 area 0
network 10.0.23.0 0.0.0.3 area 0
auto-cost reference-bandwidth 10000
exit
end
copy running-config startup-config
```

## R3

Le coût se règle des deux côtés du lien : chaque routeur ne calcule que ce qui sort de chez lui. · The cost is set on both sides of the
link: each router only counts what leaves through its own interfaces.

```
enable
configure terminal
router ospf 1
router-id 3.3.3.3
network 10.0.13.0 0.0.0.3 area 0
network 10.0.23.0 0.0.0.3 area 0
network 192.168.3.0 0.0.0.255 area 3
auto-cost reference-bandwidth 10000
passive-interface GigabitEthernet0/0
exit
interface GigabitEthernet0/1
ip ospf cost 100
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R3 · On R3: `show ip route ospf` (une seule route · a single route, `O IA 172.16.0.0/23`, par · via 10.0.23.1), `show ip ospf interface
GigabitEthernet0/2` (`Cost: 10`) ; sur PC1 · on PC1: `tracert 192.168.3.10` (par R2 · through R2, 10.0.12.2)

Puis · Then `shutdown` sur · on G0/1 de R1 : le lien direct prend le relais · of R1: the direct link takes over.

---

GARIN Théophile
