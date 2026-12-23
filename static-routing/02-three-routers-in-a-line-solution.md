# Routage statique, schéma 2 : trois routeurs en ligne · Static routing, diagram 2: three routers in a line

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-three-routers-in-a-line.pka`](02-three-routers-in-a-line.pka)
- Corrigé · Solution file : [`02-three-routers-in-a-line-solution.pkt`](02-three-routers-in-a-line-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 3.3 · guidé · guided
- Cours, en français · Lesson, in French : [Comprendre le routage statique](https://sudo.servebeer.com/blog/reseaux/routage-statique/)

Les commandes à taper sur chaque routeur, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* du routeur. · The commands to type on each router, from the activity's starting topology; each block can
be pasted as is into the router's *CLI* tab.

- Un routeur vierge propose d'abord l'assistant de configuration (« Would you like to enter the initial configuration
  dialog? ») : répondre `no`. · A blank router first offers the initial configuration dialog: answer `no`.
- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

R1 et R2 partent de la configuration du schéma 1 ; R3 est vierge. R1, en bout de chaîne, remplace sa route vers
`192.168.2.0/24` par une route par défaut, par R2. · R1 and R2 start from diagram 1's configuration; R3 is blank. R1, at
the end of the chain, replaces its route to `192.168.2.0/24` with a default route, via R2.

## R1

```
enable
configure terminal
no ip route 192.168.2.0 255.255.255.0 10.0.12.2
ip route 0.0.0.0 0.0.0.0 10.0.12.2
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface GigabitEthernet0/2
ip address 10.0.23.1 255.255.255.252
no shutdown
exit
ip route 192.168.3.0 255.255.255.0 10.0.23.2
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
hostname R3
interface GigabitEthernet0/0
ip address 192.168.3.1 255.255.255.0
no shutdown
exit
interface GigabitEthernet0/1
ip address 10.0.23.2 255.255.255.252
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.0.23.1
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 (*Desktop* → *Command Prompt*) · On PC1: `ping 192.168.3.10`, `tracert 192.168.3.10`

Sur chaque routeur · On each router: `show ip route`

---

GARIN Théophile
