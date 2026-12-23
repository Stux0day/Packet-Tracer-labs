# GRE en étoile : un siège, deux agences, et OSPF dans les tunnels · GRE hub and spoke: headquarters, two branches, and OSPF inside the tunnels

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-hub-and-spoke-with-ospf.pka`](02-hub-and-spoke-with-ospf.pka)
- Corrigé · Solution file : [`02-hub-and-spoke-with-ospf-solution.pkt`](02-hub-and-spoke-with-ospf-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 2.2, 3.2 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
interface Tunnel1
ip address 10.0.12.1 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.6
exit
interface Tunnel2
ip address 10.0.13.1 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.10
exit
router ospf 1
router-id 1.1.1.1
network 192.168.1.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
network 10.0.13.0 0.0.0.3 area 0
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface Tunnel1
ip address 10.0.12.2 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.2
exit
router ospf 1
router-id 2.2.2.2
network 192.168.2.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
passive-interface GigabitEthernet0/0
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
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.2
exit
router ospf 1
router-id 3.3.3.3
network 192.168.3.0 0.0.0.255 area 0
network 10.0.13.0 0.0.0.3 area 0
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip ospf neighbor` (R2 et R3, par les tunnels · R2 and R3, through the tunnels), `show ip route ospf`
Sur PC2 · On PC2: `tracert 192.168.3.10` (R2, 10.0.12.1, 10.0.13.2, PC3)

---

GARIN Théophile
