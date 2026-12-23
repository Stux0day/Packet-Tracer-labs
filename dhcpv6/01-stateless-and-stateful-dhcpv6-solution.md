# DHCPv6 : sans état et avec état · DHCPv6: stateless and stateful

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-stateless-and-stateful-dhcpv6.pka`](01-stateless-and-stateful-dhcpv6.pka)
- Corrigé · Solution file : [`01-stateless-and-stateful-dhcpv6-solution.pkt`](01-stateless-and-stateful-dhcpv6-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 4.4 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

Le pool STATEFUL s'affiche avec les durées de vie par défaut de ses adresses, en secondes :
`address prefix 2001:db8:acad:2::/64 lifetime 172800 86400` ; les adresses IPv6 du reste de la configuration, en
majuscules. · Pool STATEFUL is shown with the default lifetimes of its addresses, in seconds; the IPv6 addresses in the
rest of the configuration, in uppercase.

```
enable
configure terminal
ipv6 dhcp pool STATELESS
dns-server 2001:db8:acad:99::53
domain-name lab.local
exit
interface GigabitEthernet0/0
ipv6 nd other-config-flag
ipv6 dhcp server STATELESS
exit
ipv6 dhcp pool STATEFUL
address prefix 2001:db8:acad:2::/64
dns-server 2001:db8:acad:99::53
domain-name lab.local
exit
interface GigabitEthernet0/1
ipv6 nd managed-config-flag
ipv6 dhcp server STATEFUL
exit
end
copy running-config startup-config
```

## PC1, PC2, PC3, PC4

Dans l'invite de commandes de chaque PC (*Desktop* → *Command Prompt*) · In each PC's command prompt:

```
ipv6config /renew
ipv6config /all
```

Sans serveur DNS dans la réponse, recommencer : dans la première minute après l'ouverture du fichier, les ports des
commutateurs ne transmettent pas encore. · With no DNS server in the output, try again: during the first minute after
the file opens, the switch ports are not forwarding yet.

## Vérifier · Check

*Check Results* vérifie la configuration de R1 et le serveur DNS reçu par chaque PC : Packet Tracer n'évalue pas de ping
IPv6 dans une activité. · *Check Results* checks R1's configuration and the DNS server received by each PC: Packet Tracer
cannot assess an IPv6 ping in an activity.

`ipv6config /all` : passerelle · default gateway `FE80::1`, DNS `2001:DB8:ACAD:99::53`, suffixe · suffix `lab.local` ;
PC1 et · and PC2 : adresse formée par SLAAC à partir de leur adresse MAC · address formed by SLAAC from their MAC address
(`2001:DB8:ACAD:1:…`) ; PC3 et · and PC4 : adresse tirée du pool · address taken from the pool (`2001:DB8:ACAD:2:…`). Sur
R1 · On R1: `show ipv6 dhcp pool`, `show ipv6 dhcp binding` (les baux de PC3 et PC4 · PC3's and PC4's leases) ; sur PC1 ·
on PC1: `ping` vers l'adresse de PC3 · to PC3's address (réussit · succeeds)

---

GARIN Théophile
