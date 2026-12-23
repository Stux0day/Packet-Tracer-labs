# Dépannage : deux tunnels GRE vers un siège · Troubleshooting: two GRE tunnels to headquarters

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`15-gre-hub-and-spoke.pka`](15-gre-hub-and-spoke.pka)
- Corrigé · Solution file : [`15-gre-hub-and-spoke-solution.pkt`](15-gre-hub-and-spoke-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 2.2 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| R1 et R3 ne se joignent pas par le tunnel · R1 and R3 do not reach each other through the tunnel | R1 : Tunnel2 vise 203.0.113.9, l'adresse d'ISP, au lieu de 203.0.113.10 · Tunnel2 aims at 203.0.113.9, ISP's address, instead of 203.0.113.10 |
| R1 et R2 ne se joignent pas par le tunnel · R1 and R2 do not reach each other through the tunnel | R2 : Tunnel1 part de G0/0, le LAN, au lieu de G0/1 · Tunnel1 starts from G0/0, the LAN, instead of G0/1 |
| R1 et R3 ne se joignent toujours pas · R1 and R3 still do not reach each other | R3 : 10.0.31.2 au lieu de 10.0.13.2, un autre sous-réseau que R1 · 10.0.31.2 instead of 10.0.13.2, another subnet than R1 |
| PC3 ne joint toujours personne, tunnels réparés · PC3 still reaches nobody, once the tunnels are fixed | R3 : la route vers 192.168.0.0/16 passe par ISP, qui ne connaît pas d'adresse privée · the route to 192.168.0.0/16 goes through ISP, which knows no private address |

## R1

```
enable
configure terminal
interface Tunnel2
tunnel destination 203.0.113.10
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface Tunnel1
tunnel source GigabitEthernet0/1
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
interface Tunnel2
ip address 10.0.13.2 255.255.255.252
exit
no ip route 192.168.0.0 255.255.0.0 203.0.113.9
ip route 192.168.0.0 255.255.0.0 10.0.13.1
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `ping 10.0.12.2`, `ping 10.0.13.2`, `show interfaces Tunnel2`
Sur PC2 · On PC2: `ping 192.168.3.10`, `tracert 192.168.3.10` (par le siège · through headquarters)

---

GARIN Théophile
