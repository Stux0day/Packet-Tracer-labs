# DHCP en étoile : un seul routeur sert trois sites · DHCP in a star: one router serves three sites

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`04-one-server-three-sites.pka`](04-one-server-three-sites.pka)
- Corrigé · Solution file : [`04-one-server-three-sites-solution.pkt`](04-one-server-three-sites-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.3, 4.6 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
ip dhcp excluded-address 192.168.2.1 192.168.2.20
ip dhcp excluded-address 192.168.3.1 192.168.3.20
ip dhcp pool SITE2
network 192.168.2.0 255.255.255.0
default-router 192.168.2.1
dns-server 192.168.99.10
exit
ip dhcp pool SITE3
network 192.168.3.0 255.255.255.0
default-router 192.168.3.1
dns-server 192.168.99.10
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface GigabitEthernet0/0
ip helper-address 10.0.12.1
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
interface GigabitEthernet0/0
ip helper-address 10.0.13.1
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip dhcp binding` (quatre baux, dans deux réseaux · four leases, in two networks)
Sur PC3 · On PC3: `ipconfig /renew`, `ipconfig /all`, `ping 192.168.99.10`

---

GARIN Théophile
