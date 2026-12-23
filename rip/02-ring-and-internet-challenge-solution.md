# RIP, défi : trois routeurs en anneau et une sortie vers Internet · RIP, challenge: three routers in a ring and a way out to the Internet

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-ring-and-internet-challenge.pka`](02-ring-and-internet-challenge.pka)
- Corrigé · Solution file : [`02-ring-and-internet-challenge-solution.pkt`](02-ring-and-internet-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA · Former CCNA (200-125) · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
router rip
version 2
no auto-summary
network 10.0.0.0
network 172.16.0.0
exit
router rip
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
router rip
version 2
no auto-summary
network 10.0.0.0
network 172.16.0.0
exit
router rip
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router rip
version 2
no auto-summary
network 10.0.0.0
exit
ip route 0.0.0.0 0.0.0.0 203.0.113.1
router rip
default-information originate
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip route rip` (172.16.2.0/24, et `R*` 0.0.0.0/0 par · through 10.0.13.2)
Sur PC1 · On PC1: `tracert 198.51.100.10`, puis le lien R1 – R3 coupé · then with the R1 – R3 link shut down

---

GARIN Théophile
