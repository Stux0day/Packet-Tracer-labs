# BGP, niveau 2 : une entreprise, deux fournisseurs · BGP, level 2: one company, two providers

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-dual-homed-company.pka`](02-dual-homed-company.pka)
- Corrigé · Solution file : [`02-dual-homed-company-solution.pkt`](02-dual-homed-company-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.11 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Rien à configurer sur ISP1, ISP2 ni R1. · Nothing to configure on ISP1, ISP2 or R1.

## R2

`network` n'annonce qu'un réseau présent dans la table de routage, exactement avec ce masque : ici, R2 l'a appris de R1 par OSPF.
Dans la réalité, R2 filtrerait aussi ce qu'il annonce, pour ne pas faire transiter le trafic d'un fournisseur vers l'autre ; Packet
Tracer ne le permet pas. · `network` only advertises a network that is in the routing table, with exactly this mask: here, R2 has
learned it from R1 through OSPF. In real life, R2 would also filter what it advertises, so as not to carry traffic from one provider
to the other; Packet Tracer does not allow it.

```
enable
configure terminal
router bgp 65001
bgp router-id 2.2.2.2
neighbor 203.0.113.1 remote-as 65100
neighbor 203.0.113.5 remote-as 65200
network 192.0.2.0 mask 255.255.255.0
exit
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 0.0.0.0 0.0.0.0 203.0.113.5 10
router ospf 1
default-information originate
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R2 · On R2: `show ip bgp` (deux chemins vers · two paths to 198.51.100.0/24 : `65100`, le meilleur · the best one, `>`, et · and
`65200 65100`) ; sur PC1 · on PC1: `ping 198.51.100.10`

Puis la panne d'ISP1 · Then ISP1's failure:

```
configure terminal
interface GigabitEthernet0/1
shutdown
end
show ip bgp
```

Il ne reste que le chemin `65200 65100`, et PC1 joint toujours WEB, par ISP2. Rétablir par `no shutdown`. · Only the `65200 65100` path is
left, and PC1 still reaches WEB, through ISP2. Restore with `no shutdown`.

---

GARIN Théophile
