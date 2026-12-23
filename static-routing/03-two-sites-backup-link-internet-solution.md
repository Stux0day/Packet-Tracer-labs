# Routage statique, schéma 3 : deux sites, un lien de secours et Internet · Static routing, diagram 3: two sites, a backup link and the Internet

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-two-sites-backup-link-internet.pka`](03-two-sites-backup-link-internet.pka)
- Corrigé · Solution file : [`03-two-sites-backup-link-internet-solution.pkt`](03-two-sites-backup-link-internet-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 3.3 · guidé · guided
- Cours, en français · Lesson, in French : [Comprendre le routage statique](https://sudo.servebeer.com/blog/reseaux/routage-statique/)

Les commandes à taper sur chaque routeur, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* du routeur. · The commands to type on each router, from the activity's starting topology; each block can
be pasted as is into the router's *CLI* tab.

- Un routeur vierge propose d'abord l'assistant de configuration (« Would you like to enter the initial configuration
  dialog? ») : répondre `no`. · A blank router first offers the initial configuration dialog: answer `no`.
- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## FAI

```
enable
configure terminal
hostname FAI
interface GigabitEthernet0/0
ip address 198.51.100.1 255.255.255.252
no shutdown
exit
interface Loopback0
ip address 203.0.113.10 255.255.255.255
exit
ip route 172.16.0.0 255.255.0.0 198.51.100.2
end
copy running-config startup-config
```

## CENTRAL

Vers chaque site, l'interface de sortie puis le prochain saut ; une route par défaut vers le FAI ; la route vers
`Null0` ; deux routes flottantes, de distance 200. · To each site, the exit interface then the next hop; a default
route to FAI; the route to `Null0`; two floating routes, with a distance of 200.

```
enable
configure terminal
hostname CENTRAL
interface GigabitEthernet0/0
ip address 198.51.100.2 255.255.255.252
no shutdown
exit
interface GigabitEthernet0/1
ip address 172.16.101.1 255.255.255.252
no shutdown
exit
interface GigabitEthernet0/2
ip address 172.16.102.1 255.255.255.252
no shutdown
exit
ip route 172.16.1.0 255.255.255.0 GigabitEthernet0/1 172.16.101.2
ip route 172.16.2.0 255.255.255.0 GigabitEthernet0/2 172.16.102.2
ip route 0.0.0.0 0.0.0.0 198.51.100.1
ip route 172.16.0.0 255.255.0.0 Null0
ip route 172.16.1.0 255.255.255.0 172.16.102.2 200
ip route 172.16.2.0 255.255.255.0 172.16.101.2 200
end
copy running-config startup-config
```

## SITE-A

```
enable
configure terminal
hostname SITE-A
interface GigabitEthernet0/0
ip address 172.16.1.1 255.255.255.0
no shutdown
exit
interface GigabitEthernet0/1
ip address 172.16.101.2 255.255.255.252
no shutdown
exit
interface GigabitEthernet0/2
ip address 172.16.103.1 255.255.255.252
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 172.16.101.1
ip route 172.16.2.0 255.255.255.0 172.16.103.2
ip route 0.0.0.0 0.0.0.0 172.16.103.2 200
end
copy running-config startup-config
```

## SITE-B

```
enable
configure terminal
hostname SITE-B
interface GigabitEthernet0/0
ip address 172.16.2.1 255.255.255.0
no shutdown
exit
interface GigabitEthernet0/1
ip address 172.16.102.2 255.255.255.252
no shutdown
exit
interface GigabitEthernet0/2
ip address 172.16.103.2 255.255.255.252
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 172.16.102.1
ip route 172.16.1.0 255.255.255.0 172.16.103.1
ip route 0.0.0.0 0.0.0.0 172.16.103.1 200
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC-A (*Desktop* → *Command Prompt*) · On PC-A: `ping 172.16.2.10`, `ping 203.0.113.10`, `tracert 172.16.50.10`
(une adresse inutilisée, jetée par CENTRAL · an unused address, dropped by CENTRAL)

Sur chaque routeur · On each router: `show ip route`

---

GARIN Théophile
