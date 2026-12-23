# BGP : relier trois systèmes autonomes · BGP: connecting three autonomous systems

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-ebgp-three-as.pka`](01-ebgp-three-as.pka)
- Corrigé · Solution file : [`01-ebgp-three-as-solution.pkt`](01-ebgp-three-as-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 3.2 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

Le numéro qui suit `router bgp` est celui de l'AS du routeur, 65001 ; celui qui suit `remote-as`, celui de l'AS du voisin,
65002 : ils diffèrent, la session est donc eBGP. · The number after `router bgp` is the router's own AS, 65001; the one
after `remote-as`, the neighbor's AS, 65002: they differ, so the session is eBGP.

Dans `show running-config`, la commande `network` s'affiche sans `mask 255.255.255.0`, masque par défaut d'un réseau de
classe C, et deux lignes par défaut, non tapées, apparaissent sous `router bgp` : `bgp log-neighbor-changes` et
`no synchronization`. · In `show running-config`, the `network` command is shown without `mask 255.255.255.0`, the
default mask of a class C network, and two default lines, not typed, appear under `router bgp`:
`bgp log-neighbor-changes` and `no synchronization`.

```
enable
configure terminal
router bgp 65001
bgp router-id 1.1.1.1
neighbor 10.0.12.2 remote-as 65002
network 192.168.1.0 mask 255.255.255.0
exit
end
copy running-config startup-config
```

## R2

R2 déclare ses deux voisins et fait transiter leurs routes sans autre commande : il annonce à chacun les meilleures routes
qu'il connaît, y compris celles apprises de l'autre, en plaçant son AS, 65002, en tête de leur chemin d'AS. · R2 declares
its two neighbors and carries their routes across with no other command: it advertises to each one the best routes it
knows, including those learned from the other, putting its own AS, 65002, at the front of their AS path.

```
enable
configure terminal
router bgp 65002
bgp router-id 2.2.2.2
neighbor 10.0.12.1 remote-as 65001
neighbor 10.0.23.2 remote-as 65003
network 192.168.2.0 mask 255.255.255.0
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router bgp 65003
bgp router-id 3.3.3.3
neighbor 10.0.23.1 remote-as 65002
network 192.168.3.0 mask 255.255.255.0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Une session BGP s'établit en quelques secondes, dès que les deux voisins se sont déclarés l'un l'autre. · A BGP session
comes up within a few seconds, once both neighbors have declared each other.

Sur R2 · On R2: `show ip bgp summary` (deux voisins · two neighbors: 10.0.12.1, AS 65001, et · and 10.0.23.2, AS 65003 ;
session établie : un nombre dans la dernière colonne, au lieu d'un état comme `Idle` ou `Active` · session up: a number
in the last column, instead of a state such as `Idle` or `Active`) ; sur R1 · on R1: `show ip bgp` (192.168.3.0/24 par · via
10.0.12.2, chemin d'AS · AS path `65002 65003`), `show ip route` (routes marquées · routes marked `B`, distance
administrative de l'eBGP · eBGP administrative distance: 20) ; sur PC1 (*Desktop* → *Command Prompt*) · on PC1:
`ping 192.168.3.10`

Un ping lancé de R1 vers PC3 échoue : il part de l'adresse de G0/1, 10.0.12.1, sur un lien que BGP n'annonce pas, et R3
n'a pas de route pour y répondre. · A ping sent from R1 to PC3 fails: it leaves from G0/1's address, 10.0.12.1, on a
link that BGP does not advertise, and R3 has no route back to it.

---

GARIN Théophile
