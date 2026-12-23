# Sous-réseaux, niveau 3 (défi) : le plan d'adressage de trois sites · Subnetting, level 3 (challenge): the address plan of three sites

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-address-plan-challenge.pka`](03-address-plan-challenge.pka)
- Corrigé · Solution file : [`03-address-plan-challenge-solution.pkt`](03-address-plan-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 1.6 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Le plan · The plan:

| Sous-réseau · Subnet | Adresse de réseau · Network address | Masque · Subnet mask | Première adresse utilisable · First usable address | Dernière utilisable · Last usable | Diffusion · Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Siège · Head office (400) | 10.20.0.0/23 | 255.255.254.0 | 10.20.0.1 | 10.20.1.254 | 10.20.1.255 |
| R2 (180) | 10.20.2.0/24 | 255.255.255.0 | 10.20.2.1 | 10.20.2.254 | 10.20.2.255 |
| R3 G0/0 (90) | 10.20.3.0/25 | 255.255.255.128 | 10.20.3.1 | 10.20.3.126 | 10.20.3.127 |
| R3 G0/1 (45) | 10.20.3.128/26 | 255.255.255.192 | 10.20.3.129 | 10.20.3.190 | 10.20.3.191 |
| R1 – R2 | 10.20.3.192/30 | 255.255.255.252 | 10.20.3.193 | 10.20.3.194 | 10.20.3.195 |
| R1 – R3 | 10.20.3.196/30 | 255.255.255.252 | 10.20.3.197 | 10.20.3.198 | 10.20.3.199 |

## R1

```
enable
configure terminal
interface GigabitEthernet0/0
ip address 10.20.0.1 255.255.254.0
exit
interface GigabitEthernet0/1
ip address 10.20.3.193 255.255.255.252
exit
interface GigabitEthernet0/2
ip address 10.20.3.197 255.255.255.252
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface GigabitEthernet0/1
ip address 10.20.3.194 255.255.255.252
exit
interface GigabitEthernet0/0
ip address 10.20.2.1 255.255.255.0
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
interface GigabitEthernet0/2
ip address 10.20.3.198 255.255.255.252
exit
interface GigabitEthernet0/0
ip address 10.20.3.1 255.255.255.128
exit
interface GigabitEthernet0/1
ip address 10.20.3.129 255.255.255.192
exit
end
copy running-config startup-config
```

## PC

*Desktop* → *IP Configuration* :

| PC | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- |
| PC1 | `10.20.1.254` | `255.255.254.0` | `10.20.0.1` |
| PC2 | `10.20.2.254` | `255.255.255.0` | `10.20.2.1` |
| PC3 | `10.20.3.126` | `255.255.255.128` | `10.20.3.1` |
| PC4 | `10.20.3.190` | `255.255.255.192` | `10.20.3.129` |

Dans un /23, 10.20.0.255 et 10.20.1.0 sont des adresses utilisables comme les autres. · In a /23, 10.20.0.255 and 10.20.1.0 are
usable addresses like any others.

## Vérifier · Check

Sur R1 · On R1: `show ip route` (cinq masques différents · five different masks) ; sur PC1 · on PC1: `ping 10.20.2.254`,
`ping 10.20.3.126`, `ping 10.20.3.190`

---

GARIN Théophile
