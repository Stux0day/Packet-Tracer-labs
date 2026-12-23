# Dépannage : un VPN IPsec entre deux sites · Troubleshooting: an IPsec VPN between two sites

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`16-ipsec-vpn.pka`](16-ipsec-vpn.pka)
- Corrigé · Solution file : [`16-ipsec-vpn-solution.pkt`](16-ipsec-vpn-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 2.2, CCNA (200-301 v1.1) 5.5 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| R1 ne tente rien : `show crypto isakmp sa` reste vide · R1 does not try anything: `show crypto isakmp sa` stays empty | R1 : la carte VPN-MAP n'est appliquée à aucune interface · the VPN-MAP map is applied to no interface |
| Le trafic de PC1 part vers Internet sans être chiffré · PC1's traffic leaves for the Internet unencrypted | R1 : la liste 110 vise 192.168.20.0, au lieu de 192.168.2.0 · list 110 selects 192.168.20.0, instead of 192.168.2.0 |
| La phase 1 échoue : aucune politique commune · Phase 1 fails: no common policy | R2 : groupe Diffie-Hellman 2, au lieu de 5 · Diffie-Hellman group 2, instead of 5 |
| La phase 1 échoue encore, à l'authentification · Phase 1 still fails, at authentication | R2 : clé `VPNKEV`, au lieu de `VPNKEY` · key `VPNKEV`, instead of `VPNKEY` |

## R1

```
enable
configure terminal
no access-list 110
access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255
interface GigabitEthernet0/1
crypto map VPN-MAP
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
crypto isakmp policy 10
group 5
exit
no crypto isakmp key VPNKEV address 203.0.113.2
crypto isakmp key VPNKEY address 203.0.113.2
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 · On PC1: `ping 192.168.2.10` (à lancer deux fois : le premier ouvre le tunnel · run it twice: the first one opens the tunnel)
Sur R1 · On R1: `show crypto isakmp sa` (`QM_IDLE`), `show crypto ipsec sa` (`#pkts encaps` augmente · increases)

---

GARIN Théophile
