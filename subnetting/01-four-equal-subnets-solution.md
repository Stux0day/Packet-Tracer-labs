# Sous-réseaux, niveau 1 (guidé) : quatre parts égales · Subnetting, level 1 (guided): four equal parts

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-four-equal-subnets.pka`](01-four-equal-subnets.pka)
- Corrigé · Solution file : [`01-four-equal-subnets-solution.pkt`](01-four-equal-subnets-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 1.6 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Le plan · The plan:

| Sous-réseau · Subnet | Adresse de réseau · Network address | Masque · Subnet mask | Première adresse utilisable · First usable address | Dernière utilisable · Last usable | Diffusion · Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 (G0/0) | 192.168.1.0/26 | 255.255.255.192 | .1 | .62 | .63 |
| 2 (G0/1) | 192.168.1.64/26 | 255.255.255.192 | .65 | .126 | .127 |
| 3 (G0/2) | 192.168.1.128/26 | 255.255.255.192 | .129 | .190 | .191 |
| 4 (libre · free) | 192.168.1.192/26 | 255.255.255.192 | .193 | .254 | .255 |

## R1

```
enable
configure terminal
interface GigabitEthernet0/0
ip address 192.168.1.1 255.255.255.192
exit
interface GigabitEthernet0/1
ip address 192.168.1.65 255.255.255.192
exit
interface GigabitEthernet0/2
ip address 192.168.1.129 255.255.255.192
exit
end
copy running-config startup-config
```

## PC

*Desktop* → *IP Configuration* :

| PC | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- |
| PC1 | `192.168.1.62` | `255.255.255.192` | `192.168.1.1` |
| PC2 | `192.168.1.126` | `255.255.255.192` | `192.168.1.65` |
| PC3 | `192.168.1.190` | `255.255.255.192` | `192.168.1.129` |

## Vérifier · Check

Sur R1 · On R1: `show ip route connected` (trois réseaux · three networks, /26) ; sur PC1 · on PC1: `ping 192.168.1.126`,
`ping 192.168.1.190`

---

GARIN Théophile
