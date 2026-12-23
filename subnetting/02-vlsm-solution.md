# Sous-réseaux, niveau 2 (intermédiaire) : VLSM, des parts à la bonne taille · Subnetting, level 2 (intermediate): VLSM, parts of the right size

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-vlsm.pka`](02-vlsm.pka)
- Corrigé · Solution file : [`02-vlsm-solution.pkt`](02-vlsm-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 1.6 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Le plan · The plan:

| Sous-réseau · Subnet | Adresse de réseau · Network address | Masque · Subnet mask | Première adresse utilisable · First usable address | Dernière utilisable · Last usable | Diffusion · Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LAN 1 (100) | 172.16.10.0/25 | 255.255.255.128 | .1 | .126 | .127 |
| LAN 2 (50) | 172.16.10.128/26 | 255.255.255.192 | .129 | .190 | .191 |
| LAN 3 (25) | 172.16.10.192/27 | 255.255.255.224 | .193 | .222 | .223 |
| R1 – R2 (2) | 172.16.10.224/30 | 255.255.255.252 | .225 | .226 | .227 |

## R1

```
enable
configure terminal
interface GigabitEthernet0/0
ip address 172.16.10.1 255.255.255.128
exit
interface GigabitEthernet0/1
ip address 172.16.10.129 255.255.255.192
exit
interface GigabitEthernet0/2
ip address 172.16.10.225 255.255.255.252
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface GigabitEthernet0/2
ip address 172.16.10.226 255.255.255.252
exit
interface GigabitEthernet0/0
ip address 172.16.10.193 255.255.255.224
exit
end
copy running-config startup-config
```

## PC

*Desktop* → *IP Configuration* :

| PC | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- |
| PC1 | `172.16.10.126` | `255.255.255.128` | `172.16.10.1` |
| PC2 | `172.16.10.190` | `255.255.255.192` | `172.16.10.129` |
| PC3 | `172.16.10.222` | `255.255.255.224` | `172.16.10.193` |

## Vérifier · Check

Sur R1 · On R1: `show ip route` (172.16.0.0/16 `variably subnetted, … 4 masks`, 172.16.10.192/27 marqué · marked `R`) ; sur PC1 · on
PC1: `ping 172.16.10.190`, `ping 172.16.10.222`

---

GARIN Théophile
