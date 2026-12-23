# Dépannage : DHCP, ACL et NAT · Troubleshooting: DHCP, ACLs and NAT

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-dhcp-acl-and-nat.pka`](03-dhcp-acl-and-nat.pka)
- Corrigé · Solution file : [`03-dhcp-acl-and-nat-solution.pkt`](03-dhcp-acl-and-nat-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.1, 4.3, 5.6 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause (R1) |
| :--- | :--- |
| Les PC reçoivent la passerelle 192.168.1.254 · The PCs receive 192.168.1.254 as their default gateway | pool LAN : `default-router 192.168.1.254` |
| Un ping de PC1 vers R1 ou SRV est refusé · A ping from PC1 to R1 or SRV is refused | LAN-IN : `0.0.0.15` ne couvre que · only covers 192.168.1.0 – 192.168.1.15 |
| Personne ne joint WEB, pas même SRV · Nobody reaches WEB, not even SRV | G0/1 : pas de · no `ip nat outside` |
| SRV joint WEB, mais pas les PC · SRV reaches WEB, but the PCs do not | ACL 1 : 192.168.10.0 au lieu de · instead of 192.168.1.0 |

## R1

Un seul `default-router` par pool : le nouveau remplace l'ancien. Les deux lignes fautives des ACL peuvent rester : elles ne
visent aucune adresse du réseau qui en ait besoin. · A pool has a single `default-router`: the new one replaces the old one.
The two wrong ACL lines can stay: they match no address on the network that needs them.

```
enable
configure terminal
ip dhcp pool LAN
default-router 192.168.1.1
exit
ip access-list extended LAN-IN
permit icmp 192.168.1.0 0.0.0.255 any
exit
access-list 1 permit 192.168.1.0 0.0.0.255
interface GigabitEthernet0/1
ip nat outside
exit
end
copy running-config startup-config
```

## PC1, PC2

`ipconfig /renew` : les PC gardent sinon la mauvaise passerelle reçue avec leur bail. · otherwise the PCs keep the wrong
default gateway received with their lease.

## Vérifier · Check

Sur PC1 · On PC1: `ipconfig` (passerelle · gateway 192.168.1.1), `ping 192.168.2.10`, `ping 198.51.100.10`
Sur R1 · On R1: `show ip nat translations` (juste après un ping · right after a ping), `show ip nat statistics` (`Outside
Interfaces: GigabitEthernet0/1`), `show access-lists`

---

GARIN Théophile
