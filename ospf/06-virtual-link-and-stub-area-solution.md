# OSPF, niveau avancé : rattacher une zone isolée, puis alléger ses routes · OSPF, advanced level: attaching an isolated area, then trimming its routes

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`06-virtual-link-and-stub-area.pka`](06-virtual-link-and-stub-area.pka)
- Corrigé · Solution file : [`06-virtual-link-and-stub-area-solution.pkt`](06-virtual-link-and-stub-area-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.10 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Rien à configurer sur R1 ni sur PART, le routeur du partenaire. · Nothing to configure on R1 or on PART, the partner's router.

## 1. Le lien virtuel · The virtual link

R2 :

```
enable
configure terminal
router ospf 1
area 1 virtual-link 3.3.3.3
end
copy running-config startup-config
```

R3 :

```
enable
configure terminal
router ospf 1
area 1 virtual-link 2.2.2.2
end
copy running-config startup-config
```

Un lien virtuel vise l'ID de routeur du voisin, pas son adresse. Attendre qu'il soit FULL (`show ip ospf virtual-links`) avant de
continuer. · A virtual link targets the neighbor's router ID, not its address. Wait until it is FULL (`show ip ospf virtual-links`)
before going on.

## 2. La zone stub · The stub area

R3 :

```
configure terminal
router ospf 1
area 2 stub no-summary
end
copy running-config startup-config
```

R4 :

```
enable
configure terminal
router ospf 1
area 2 stub
end
copy running-config startup-config
```

`no-summary` ne se tape que sur le routeur de bordure ; R4 n'a besoin que de `stub`. La zone 1, traversée par le lien virtuel, ne
pourrait pas être stub. · `no-summary` is only typed on the area border router; R4 only needs `stub`. Area 1, crossed by the virtual
link, could not be a stub area.

Si R4 garde la route `O E2 172.30.0.0`, les deux étapes se sont mélangées : `clear ip ospf process` sur R4, réponse `yes`. · If R4 keeps
the `O E2 172.30.0.0` route, the two steps got mixed up: `clear ip ospf process` on R4, answer `yes`.

## Vérifier · Check

Sur R2 · On R2: `show ip ospf virtual-links` (`OSPF_VL0 to router 3.3.3.3 is up`, `Adjacency State FULL`)
Sur R4 · On R4: `show ip route ospf` (une seule route · a single route, `O*IA 0.0.0.0/0`) ; sur PC4 · on PC4: `ping 192.168.1.10`,
`ping 172.30.0.10`

---

GARIN Théophile
