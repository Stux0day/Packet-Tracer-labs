# Routage statique, schéma 1 : deux routeurs · Static routing, diagram 1: two routers

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-two-routers.pka`](01-two-routers.pka)
- Corrigé · Solution file : [`01-two-routers-solution.pkt`](01-two-routers-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 3.3 · guidé · guided
- Cours, en français · Lesson, in French : [Comprendre le routage statique](https://sudo.servebeer.com/blog/reseaux/routage-statique/)

Les commandes à taper sur chaque routeur, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* du routeur. · The commands to type on each router, from the activity's starting topology; each block can
be pasted as is into the router's *CLI* tab.

- Un routeur vierge propose d'abord l'assistant de configuration (« Would you like to enter the initial configuration
  dialog? ») : répondre `no`. · A blank router first offers the initial configuration dialog: answer `no`.
- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
hostname R1
interface GigabitEthernet0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface GigabitEthernet0/1
ip address 10.0.12.1 255.255.255.252
no shutdown
exit
ip route 192.168.2.0 255.255.255.0 10.0.12.2
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
hostname R2
interface GigabitEthernet0/0
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
interface GigabitEthernet0/1
ip address 10.0.12.2 255.255.255.252
no shutdown
exit
ip route 192.168.1.0 255.255.255.0 10.0.12.1
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 (*Desktop* → *Command Prompt*) · On PC1: `ping 192.168.2.10`

Sur chaque routeur · On each router: `show ip route`

---

GARIN Théophile
