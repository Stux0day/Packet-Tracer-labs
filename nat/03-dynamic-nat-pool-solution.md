# NAT : NAT dynamique avec un pool d'adresses publiques · NAT: dynamic NAT with a pool of public addresses

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-dynamic-nat-pool.pka`](03-dynamic-nat-pool.pka)
- Corrigé · Solution file : [`03-dynamic-nat-pool-solution.pkt`](03-dynamic-nat-pool-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.1 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

Sans `overload`, chaque poste emprunte pour lui seul une adresse du pool, la première libre, et la garde tant que ses
traductions restent actives ; `clear ip nat translation *` les efface et rend leurs adresses au pool. · Without
`overload`, each host borrows a pool address all to itself, the first free one, and keeps it as long as its
translations stay active; `clear ip nat translation *` clears them and returns their addresses to the pool.

```
enable
configure terminal
ip nat pool PUBLIC 203.0.113.17 203.0.113.30 netmask 255.255.255.240
access-list 1 permit 192.168.1.0 0.0.0.255
interface GigabitEthernet0/0
ip nat inside
exit
interface GigabitEthernet0/1
ip nat outside
exit
ip nat inside source list 1 pool PUBLIC
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1, puis sur PC2 (*Desktop* → *Command Prompt*) · On PC1, then on PC2: `ping 198.51.100.10` ;
puis aussitôt sur R1 · then right away on R1: `show ip nat translations` (*Inside local* → *Inside global* :
192.168.1.11 → 203.0.113.17, 192.168.1.12 → 203.0.113.18), `show ip nat statistics` (le pool PUBLIC et ses adresses
allouées · the PUBLIC pool and its allocated addresses)

---

GARIN Théophile
