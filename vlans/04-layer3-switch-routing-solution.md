# VLAN : routage inter-VLAN par un commutateur de niveau 3 · VLANs: inter-VLAN routing with a layer 3 switch

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`04-layer3-switch-routing.pka`](04-layer3-switch-routing.pka)
- Corrigé · Solution file : [`04-layer3-switch-routing-solution.pkt`](04-layer3-switch-routing-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## MLS1

Une SVI ne passe à l'état up que si son VLAN existe et a au moins un port actif. · An SVI only comes up if its VLAN
exists and has at least one active port.

```
enable
configure terminal
ip routing
interface Vlan10
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface Vlan20
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
interface Vlan30
ip address 192.168.30.1 255.255.255.0
no shutdown
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur MLS1 · On MLS1: `show ip interface brief` (Vlan10, Vlan20, Vlan30 up/up), `show ip route` (trois réseaux `C` · three
`C` networks) ; sur PC1 · on PC1: `ping 192.168.20.12`, `ping 192.168.30.10`, `tracert 192.168.30.10` (un seul saut, MLS1 ·
a single hop, MLS1)

---

GARIN Théophile
