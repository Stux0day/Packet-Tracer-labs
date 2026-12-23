# Dépannage : OSPF à trois zones · Troubleshooting: OSPF with three areas

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`09-multi-area-ospf.pka`](09-multi-area-ospf.pka)
- Corrigé · Solution file : [`09-multi-area-ospf-solution.pkt`](09-multi-area-ospf-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.10, CCNP ENCOR (350-401 v1.2) 3.2 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| R1 et R2 se joignent, mais ne sont pas voisins · R1 and R2 reach each other, but are not neighbors | R1 : masque 255.255.255.248 au lieu de 255.255.255.252 ; OSPF exige le même des deux côtés · mask 255.255.255.248 instead of 255.255.255.252; OSPF requires the same on both sides |
| R2 et R3 ne sont pas voisins · R2 and R3 are not neighbors | R3 : clé MD5 `AREAOKEY`, avec la lettre O, au lieu de `AREA0KEY`, avec un zéro · MD5 key `AREAOKEY`, with the letter O, instead of `AREA0KEY`, with a zero |
| R3 et R4 ne sont pas voisins · R3 and R4 are not neighbors | R4 : la zone 2 n'est pas déclarée stub, elle l'est sur R3 · area 2 is not declared as a stub, it is on R3 |
| 192.168.4.0/24 inconnu des autres routeurs, alors que R4 a son voisin · 192.168.4.0/24 unknown to the other routers, although R4 has its neighbor | R4 : son LAN est dans la zone 0, au lieu de la zone 2 · its LAN is in area 0, instead of area 2 |

## R1

```
enable
configure terminal
interface GigabitEthernet0/1
ip address 10.0.12.1 255.255.255.252
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
interface GigabitEthernet0/1
no ip ospf message-digest-key 1 md5 AREAOKEY
ip ospf message-digest-key 1 md5 AREA0KEY
exit
end
copy running-config startup-config
```

## R4

```
enable
configure terminal
router ospf 1
area 2 stub
no network 192.168.4.0 0.0.0.255 area 0
network 192.168.4.0 0.0.0.255 area 2
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R2 et R3 · On R2 and R3: `show ip ospf neighbor` (deux voisins chacun · two neighbors each, `FULL`)
Sur R4 · On R4: `show ip route ospf` (`O IA`, et la route par défaut de la zone stub · and the stub area's default route, `O*IA 0.0.0.0/0`)
Sur PC1 · On PC1: `ping 192.168.2.10`, `ping 192.168.4.10`

---

GARIN Théophile
