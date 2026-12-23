# Dépannage : BGP entre un fournisseur et trois clients · Troubleshooting: BGP between a provider and three customers

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`10-bgp.pka`](10-bgp.pka)
- Corrigé · Solution file : [`10-bgp-solution.pkt`](10-bgp-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.11, CCNP ENCOR (350-401 v1.2) 3.2 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| R1 : la session n'est jamais établie · the session never comes up | AS 65010 attendu du voisin, au lieu de 65100 · AS 65010 expected from the neighbor, instead of 65100 |
| R2 : la session n'est jamais établie · the session never comes up | voisin 203.0.113.1, l'adresse d'ISP sur le lien de R1, au lieu de 203.0.113.5 · neighbor 203.0.113.1, ISP's address on R1's link, instead of 203.0.113.5 |
| R3 : la session n'est jamais établie · the session never comes up | ISP : R3 n'est pas déclaré comme voisin · R3 is not declared as a neighbor |
| Session de R3 établie, 198.18.3.0/24 absent chez ISP · R3's session is up, 198.18.3.0/24 missing on ISP | R3 : `network 198.18.30.0`, un réseau qui n'existe pas sur le routeur ; IOS ne le signale pas · `network 198.18.30.0`, a network that does not exist on the router; IOS does not report it |

## ISP

```
enable
configure terminal
router bgp 65100
neighbor 203.0.113.10 remote-as 65003
exit
end
copy running-config startup-config
```

## R1

```
enable
configure terminal
router bgp 65001
no neighbor 203.0.113.1 remote-as 65010
neighbor 203.0.113.1 remote-as 65100
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
router bgp 65002
no neighbor 203.0.113.1 remote-as 65100
neighbor 203.0.113.5 remote-as 65100
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router bgp 65003
no network 198.18.30.0 mask 255.255.255.0
network 198.18.3.0 mask 255.255.255.0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur ISP · On ISP: `show ip bgp neighbors` (trois fois · three times `BGP state = Established`), `show ip bgp` (192.0.2.0, 198.51.100.0, 198.18.3.0)
Sur R1 · On R1: `show ip route bgp` (deux routes · two routes)
Sur PC1 · On PC1: `ping 198.51.100.10`, `ping 198.18.3.10`

---

GARIN Théophile
