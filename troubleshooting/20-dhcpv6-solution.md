# Dépannage : DHCPv6 sans état et avec état · Troubleshooting: stateless and stateful DHCPv6

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`20-dhcpv6.pka`](20-dhcpv6.pka)
- Corrigé · Solution file : [`20-dhcpv6-solution.pkt`](20-dhcpv6-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 4.4, CCNA (200-301 v1.1) 1.8 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| PC1 et PC2 n'ont pas de serveur DNS · PC1 and PC2 have no DNS server | G0/0 : `ipv6 nd other-config-flag` manque, rien ne dit aux PC d'interroger DHCPv6 · `ipv6 nd other-config-flag` is missing on G0/0, nothing tells the PCs to query DHCPv6 |
| Le serveur DNS reçu ensuite est faux · The DNS server then received is wrong | Pool STATELESS : `::35` au lieu de `::53` · STATELESS pool: `::35` instead of `::53` |
| PC3 et PC4 se fabriquent une adresse, et n'ont pas de serveur DNS · PC3 and PC4 make their own address, and have no DNS server | G0/1 : `ipv6 nd managed-config-flag` manque · `ipv6 nd managed-config-flag` is missing on G0/1 |
| PC3 et PC4 n'ont alors plus d'adresse du tout · PC3 and PC4 then have no address at all | G0/1 : `ipv6 dhcp server STATEFUL` manque, aucun pool ne répond · `ipv6 dhcp server STATEFUL` is missing on G0/1, no pool answers |

## R1

```
enable
configure terminal
ipv6 dhcp pool STATELESS
no dns-server 2001:db8:acad:99::35
dns-server 2001:db8:acad:99::53
exit
interface GigabitEthernet0/0
ipv6 nd other-config-flag
exit
interface GigabitEthernet0/1
ipv6 nd managed-config-flag
ipv6 dhcp server STATEFUL
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 · On PC1: `ipv6config /renew`, `ipv6config /all` (DNS `2001:DB8:ACAD:99::53`)
Sur PC3 · On PC3: `ipv6config /renew`, `ipv6config /all` (adresse en · address in `2001:DB8:ACAD:2::/64`)
Sur R1 · On R1: `show ipv6 dhcp binding`

---

GARIN Théophile
