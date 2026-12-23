# Routage statique, schéma 4 : exercice, quatre routeurs en anneau · Static routing, diagram 4: exercise, four routers in a ring

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`04-four-router-ring-exercise.pka`](04-four-router-ring-exercise.pka)
- Corrigé · Solution file : [`04-four-router-ring-exercise-solution.pkt`](04-four-router-ring-exercise-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 3.3 · défi · challenge
- Cours, en français · Lesson, in French : [Comprendre le routage statique](https://sudo.servebeer.com/blog/reseaux/routage-statique/)

Les commandes à taper sur chaque routeur, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* du routeur. · The commands to type on each router, from the activity's starting topology; each block can
be pasted as is into the router's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Les interfaces sont déjà configurées : onze routes suffisent. R3, à deux liens de R1 des deux côtés, pourrait aussi bien
passer par R4 (route par défaut par `10.0.34.2`, route vers `10.0.2.0/24` par `10.0.23.1`) ; R1 peut remplacer sa route
résumée `/23` par deux routes `/24`, par R2. · The interfaces are already configured: eleven routes are enough. R3, two
links away from R1 on both sides, could just as well go through R4 (default route via `10.0.34.2`, route to
`10.0.2.0/24` via `10.0.23.1`); R1 can replace its `/23` summary route with two `/24` routes, via R2.

## FAI

```
enable
configure terminal
ip route 10.0.0.0 255.255.0.0 198.51.100.2
end
copy running-config startup-config
```

## R1

```
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 198.51.100.1
ip route 10.0.2.0 255.255.254.0 10.0.12.2
ip route 10.0.4.0 255.255.255.0 10.0.14.2
ip route 10.0.0.0 255.255.0.0 Null0
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.12.1
ip route 10.0.3.0 255.255.255.0 10.0.23.2
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.23.1
ip route 10.0.4.0 255.255.255.0 10.0.34.2
end
copy running-config startup-config
```

## R4

```
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.14.1
ip route 10.0.3.0 255.255.255.0 10.0.34.1
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC2 (*Desktop* → *Command Prompt*) · On PC2: `ping 10.0.3.10`, `ping 10.0.4.10`, `ping 203.0.113.10` ; sur PC3 ·
on PC3: `tracert 10.0.99.10` (jeté par R1 · dropped by R1)

Sur chaque routeur · On each router: `show ip route`

---

GARIN Théophile
