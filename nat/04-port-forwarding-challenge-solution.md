# NAT, défi : tout publier derrière une seule adresse · NAT, challenge: publishing everything behind a single address

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`04-port-forwarding-challenge.pka`](04-port-forwarding-challenge.pka)
- Corrigé · Solution file : [`04-port-forwarding-challenge-solution.pkt`](04-port-forwarding-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.1, CCNP ENCOR (350-401 v1.2) 3.3 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
interface GigabitEthernet0/0
ip nat inside
exit
interface GigabitEthernet0/2
ip nat inside
exit
interface GigabitEthernet0/1
ip nat outside
exit
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.30.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
ip nat inside source static tcp 192.168.30.10 80 203.0.113.2 80
ip nat inside source static tcp 192.168.30.10 443 203.0.113.2 443
ip nat inside source static tcp 192.168.30.20 80 203.0.113.2 8080
end
copy running-config startup-config
```

## Vérifier · Check

Sur CLIENT · On CLIENT: `http://203.0.113.2` (WEB1), `https://203.0.113.2` (WEB1), `http://203.0.113.2:8080` (WEB2)
Sur R1 · On R1: `show ip nat translations`
Sur PC1 · On PC1: `ping 198.51.100.10`

---

GARIN Théophile
