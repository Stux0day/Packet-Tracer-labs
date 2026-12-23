# BGP, défi : quatre opérateurs en anneau · BGP, challenge: four operators in a ring

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-ring-of-as-challenge.pka`](03-ring-of-as-challenge.pka)
- Corrigé · Solution file : [`03-ring-of-as-challenge-solution.pkt`](03-ring-of-as-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 3.2, CCNP ENARSI (300-410 v1.1) 1.11 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
router bgp 65001
bgp router-id 1.1.1.1
neighbor 10.0.12.2 remote-as 65002
neighbor 10.0.14.2 remote-as 65004
exit
router bgp 65001
network 192.0.2.0 mask 255.255.255.0
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
router bgp 65002
bgp router-id 2.2.2.2
neighbor 10.0.12.1 remote-as 65001
neighbor 10.0.23.2 remote-as 65003
exit
router bgp 65002
network 198.51.100.0 mask 255.255.255.0
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router bgp 65003
bgp router-id 3.3.3.3
neighbor 10.0.23.1 remote-as 65002
neighbor 10.0.34.2 remote-as 65004
exit
router bgp 65003
network 203.0.113.0 mask 255.255.255.0
exit
end
copy running-config startup-config
```

## R4

```
enable
configure terminal
router bgp 65004
bgp router-id 4.4.4.4
neighbor 10.0.34.1 remote-as 65003
neighbor 10.0.14.1 remote-as 65001
exit
router bgp 65004
network 198.18.4.0 mask 255.255.255.0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip bgp neighbors` (deux fois · twice `BGP state = Established`), `show ip bgp` (deux chemins par réseau · two paths per network)
Le secours · The backup: `shutdown` sur · on G0/1 de · of R1, puis · then `ping 198.51.100.10` depuis · from PC1

---

GARIN Théophile
