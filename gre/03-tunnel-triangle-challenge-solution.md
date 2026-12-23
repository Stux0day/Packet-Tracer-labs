# GRE, défi : trois sites, trois tunnels, aucun point de passage obligé · GRE, challenge: three sites, three tunnels, no single point of passage

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-tunnel-triangle-challenge.pka`](03-tunnel-triangle-challenge.pka)
- Corrigé · Solution file : [`03-tunnel-triangle-challenge-solution.pkt`](03-tunnel-triangle-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 2.2, CCNP ENARSI (300-410 v1.1) 1.9 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
interface Tunnel12
ip address 10.0.12.1 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.6
exit
interface Tunnel13
ip address 10.0.13.1 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.10
exit
router eigrp 10
network 192.168.1.0 0.0.0.255
network 10.0.12.0 0.0.0.3
network 10.0.13.0 0.0.0.3
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface Tunnel12
ip address 10.0.12.2 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.2
exit
interface Tunnel23
ip address 10.0.23.1 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.10
exit
router eigrp 10
network 192.168.2.0 0.0.0.255
network 10.0.12.0 0.0.0.3
network 10.0.23.0 0.0.0.3
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
interface Tunnel13
ip address 10.0.13.2 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.2
exit
interface Tunnel23
ip address 10.0.23.2 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.6
exit
router eigrp 10
network 192.168.3.0 0.0.0.255
network 10.0.13.0 0.0.0.3
network 10.0.23.0 0.0.0.3
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur chaque routeur · On each router: `show ip eigrp neighbors` (deux voisins, par les tunnels · two neighbors, through the tunnels)
Sur PC1 · On PC1: `tracert 192.168.2.10`, puis avec · then with `Tunnel12` coupé · shut down

---

GARIN Théophile
