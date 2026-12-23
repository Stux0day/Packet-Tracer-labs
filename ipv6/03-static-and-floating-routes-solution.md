# IPv6 : routes statiques, par défaut et de secours · IPv6: static, default and backup routes

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-static-and-floating-routes.pka`](03-static-and-floating-routes.pka)
- Corrigé · Solution file : [`03-static-and-floating-routes-solution.pkt`](03-static-and-floating-routes-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 3.3 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

Une adresse link-local existe sur chaque lien : fe80::2 seule ne dirait pas lequel prendre, d'où l'interface. · A link-local address exists on
every link: fe80::2 alone would not say which one to take, hence the interface.

```
enable
configure terminal
ipv6 route ::/0 GigabitEthernet0/1 fe80::2
ipv6 route ::/0 GigabitEthernet0/2 fe80::2 10
end
copy running-config startup-config
```

## R2

Pourquoi nommer l'interface, même ici ? Avec une adresse globale seule, R2 croirait encore joindre R1 par sa route par défaut une fois
le lien coupé, et le secours ne servirait jamais. · Why name the interface here too? With a global address alone, R2 would still think
it reaches R1 through its default route once the link is cut, and the backup would never be used.

```
enable
configure terminal
ipv6 route 2001:db8:acad:1::/64 GigabitEthernet0/1 fe80::1
ipv6 route 2001:db8:acad:1::/64 GigabitEthernet0/2 fe80::1 10
ipv6 route ::/0 2001:db8:ffff::1
end
copy running-config startup-config
```

## Vérifier · Check

*Check Results* ne vérifie que la configuration : Packet Tracer n'évalue pas de ping IPv6 dans une activité. · *Check
Results* only checks the configuration: Packet Tracer cannot assess an IPv6 ping in an activity.

Sur R1 · On R1: `show ipv6 route` (`S ::/0 [1/0]`, par · via FE80::2, G0/1) ; sur PC1 · on PC1: `ping 2001:db8:99::10`, `tracert 2001:db8:99::10`

Puis · Then `shutdown` sur · on G0/1 de R1 : la route par G0/2 (`[10/0]`) prend le relais, le ping aussi · of R1: the route over G0/2 (`[10/0]`)
takes over, and so does the ping. `no shutdown` pour rétablir · to restore.

---

GARIN Théophile
