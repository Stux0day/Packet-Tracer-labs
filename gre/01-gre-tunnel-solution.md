# GRE : relier deux sites par un tunnel · GRE: connecting two sites through a tunnel

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-gre-tunnel.pka`](01-gre-tunnel.pka)
- Corrigé · Solution file : [`01-gre-tunnel-solution.pkt`](01-gre-tunnel-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 2.2 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Rien à configurer sur ISP, qui ne connaît que ses réseaux publics : le tunnel passe par-dessus. · Nothing to configure
on ISP, which only knows its public networks: the tunnel goes over it.

## R1

`show interfaces Tunnel0` : *up/up* dès que la destination, 203.0.113.1, est joignable, ici par la route par défaut vers
ISP. Sous Tunnel0, `show running-config` montre aussi `mtu 1476`, ajouté par Packet Tracer : 1500 octets moins les 24
de l'enveloppe (nouvel en-tête IP, 20 octets ; en-tête GRE, 4). · `show interfaces Tunnel0`: *up/up* as soon as the
destination, 203.0.113.1, is reachable, here through the default route to ISP. Under Tunnel0, `show running-config` also
shows `mtu 1476`, added by Packet Tracer: 1500 bytes minus the 24-byte envelope (new IP header, 20; GRE header, 4).

```
enable
configure terminal
interface Tunnel0
ip address 10.0.0.1 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.1
exit
ip route 192.168.2.0 255.255.255.0 10.0.0.2
end
copy running-config startup-config
```

## R2

La configuration de R1 en miroir : la source de l'un est la destination de l'autre, et chacun joint le LAN distant par
l'autre extrémité du tunnel. · R1's configuration mirrored: each router's source is the other's destination, and each
one reaches the remote LAN through the far end of the tunnel.

```
enable
configure terminal
interface Tunnel0
ip address 10.0.0.2 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 198.51.100.1
exit
ip route 192.168.1.0 255.255.255.0 10.0.0.1
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show interfaces Tunnel0` (*up/up*), `show ip route` (192.168.2.0/24 via 10.0.0.2, marquée · marked
`S`) ; sur R2 · on R2: `show ip route` (192.168.1.0/24 via 10.0.0.1) ; sur PC1 (*Desktop* → *Command Prompt*) · on PC1:
`ping 192.168.2.10`, `tracert 192.168.2.10` (192.168.1.1, la passerelle · the gateway, puis · then 10.0.0.2, l'autre
extrémité du tunnel · the far end of the tunnel, puis · then 192.168.2.10)

ISP n'apparaît pas dans le `tracert` : il achemine le paquet encapsulé, de 198.51.100.1 à 203.0.113.1, sans voir le
paquet d'origine, dont il ne décrémente pas le TTL. · ISP does not appear in the `tracert`: it forwards the encapsulated
packet, from 198.51.100.1 to 203.0.113.1, without seeing the original packet, whose TTL it does not decrement.

---

GARIN Théophile
