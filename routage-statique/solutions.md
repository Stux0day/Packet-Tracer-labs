# Routage statique : solutions · Static routing: solutions

**À lire après avoir cherché · Read after trying.**

Pour chaque schéma, les commandes à taper sur chaque routeur, depuis la maquette de départ de l'activité, et le corrigé
(`routage-schemaN-corrige.pkt`) : la maquette configurée, à ouvrir dans Packet Tracer 9.0.1. Chaque bloc se colle tel
quel dans l'onglet *CLI* du routeur.

For each diagram, the commands to type on each router, from the activity's starting topology, and the solution file
(`routage-schemaN-corrige.pkt`): the configured topology, to open in Packet Tracer 9.0.1. Each block can be pasted as
is into the router's *CLI* tab.

- Un routeur vierge propose d'abord l'assistant de configuration (« Would you like to enter the initial configuration
  dialog? ») : répondre `no`. · A blank router first offers the initial configuration dialog: answer `no`.
- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.
- Explications et commandes de vérification : le cours, en français. · Explanations and verification commands: the
  lesson, in French: [Comprendre le routage statique](https://sudo.servebeer.com/blog/reseaux/routage-statique/).

## Schéma 1 : deux routeurs · Diagram 1: two routers

Corrigé · Solution file : [`routage-schema1-corrige.pkt`](routage-schema1-corrige.pkt)

R1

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

R2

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

Vérifier · Check, sur PC1 (*Desktop* → *Command Prompt*) : `ping 192.168.2.10`

## Schéma 2 : trois routeurs en ligne · Diagram 2: three routers in a line

Corrigé · Solution file : [`routage-schema2-corrige.pkt`](routage-schema2-corrige.pkt)

R1 et R2 partent de la configuration du schéma 1. R1, en bout de chaîne, remplace sa route vers `192.168.2.0/24` par une
route par défaut, par R2. · R1 and R2 start from diagram 1's configuration. R1, at the end of the chain, replaces its
route to `192.168.2.0/24` with a default route, via R2.

R1

```
enable
configure terminal
no ip route 192.168.2.0 255.255.255.0 10.0.12.2
ip route 0.0.0.0 0.0.0.0 10.0.12.2
end
copy running-config startup-config
```

R2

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

R3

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

Vérifier · Check, sur PC1 : `ping 192.168.3.10`, `tracert 192.168.3.10`

## Schéma 3 : deux sites, un lien de secours et Internet · Diagram 3: two sites, a backup link and the Internet

Corrigé · Solution file : [`routage-schema3-corrige.pkt`](routage-schema3-corrige.pkt)

FAI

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

Sur CENTRAL : vers chaque site, l'interface de sortie puis le prochain saut ; une route par défaut vers le FAI ; la
route vers `Null0` ; deux routes flottantes, de distance 200. · On CENTRAL: to each site, the exit interface then the
next hop; a default route to FAI; the route to `Null0`; two floating routes, with a distance of 200.

CENTRAL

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

SITE-A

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

SITE-B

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

Vérifier · Check, sur PC-A : `ping 172.16.2.10`, `ping 203.0.113.10`, `tracert 172.16.50.10` (une adresse inutilisée,
jetée par CENTRAL · an unused address, dropped by CENTRAL)

## Schéma 4 : exercice, quatre routeurs en anneau · Diagram 4: exercise, four routers in a ring

Corrigé · Solution file : [`routage-schema4-corrige.pkt`](routage-schema4-corrige.pkt)

Les interfaces sont déjà configurées : onze routes suffisent. R3, à deux liens de R1 des deux côtés, pourrait aussi bien
passer par R4 (route par défaut par `10.0.34.2`, route vers `10.0.2.0/24` par `10.0.23.1`) ; R1 peut remplacer sa route
résumée `/23` par deux routes `/24`, par R2. · The interfaces are already configured: eleven routes are enough. R3, two
links away from R1 on both sides, could just as well go through R4 (default route via `10.0.34.2`, route to
`10.0.2.0/24` via `10.0.23.1`); R1 can replace its `/23` summary route with two `/24` routes, via R2.

FAI

```
enable
configure terminal
ip route 10.0.0.0 255.255.0.0 198.51.100.2
end
copy running-config startup-config
```

R1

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

R2

```
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.12.1
ip route 10.0.3.0 255.255.255.0 10.0.23.2
end
copy running-config startup-config
```

R3

```
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.23.1
ip route 10.0.4.0 255.255.255.0 10.0.34.2
end
copy running-config startup-config
```

R4

```
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.14.1
ip route 10.0.3.0 255.255.255.0 10.0.34.1
end
copy running-config startup-config
```

Vérifier · Check, sur PC2 : `ping 10.0.3.10`, `ping 10.0.4.10`, `ping 203.0.113.10` ; sur PC3 · on PC3 :
`tracert 10.0.99.10` (jeté par R1 · dropped by R1)

---

GARIN Théophile
