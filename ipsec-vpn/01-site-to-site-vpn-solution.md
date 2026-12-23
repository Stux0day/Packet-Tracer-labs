# VPN IPsec entre deux sites · Site-to-site IPsec VPN

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-site-to-site-vpn.pka`](01-site-to-site-vpn.pka)
- Corrigé · Solution file : [`01-site-to-site-vpn-solution.pkt`](01-site-to-site-vpn-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 2.2, CCNA (200-301 v1.1) 5.5 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Rien à configurer sur ISP. La licence `securityk9`, sans laquelle les commandes `crypto` n'existent pas sur un 2911, est
déjà active sur R1 et R2. · Nothing to configure on ISP. The `securityk9` license, without which the `crypto` commands do
not exist on a 2911, is already active on R1 and R2.

## R1

`crypto map` avertit que la carte reste désactivée tant que le voisin et l'ACL manquent : les lignes suivantes les
donnent. `hash sha`, valeur par défaut, n'apparaît pas dans `show running-config`. · `crypto map` warns that the map
stays disabled until a peer and an access list are configured: the next lines provide them. `hash sha`, the default
value, does not show in `show running-config`.

```
enable
configure terminal
crypto isakmp policy 10
encryption aes 256
hash sha
authentication pre-share
group 5
exit
crypto isakmp key VPNKEY address 198.51.100.2
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255
crypto map VPN-MAP 10 ipsec-isakmp
set peer 198.51.100.2
set transform-set VPN-SET
match address 110
exit
interface GigabitEthernet0/1
crypto map VPN-MAP
exit
end
copy running-config startup-config
```

## R2

L'image de R1 : même politique, même clé, même protection ; voisin et ACL inversés. · R1's mirror image: same policy, same
key, same protection; peer and ACL reversed.

```
enable
configure terminal
crypto isakmp policy 10
encryption aes 256
hash sha
authentication pre-share
group 5
exit
crypto isakmp key VPNKEY address 203.0.113.2
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 110 permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
crypto map VPN-MAP 10 ipsec-isakmp
set peer 203.0.113.2
set transform-set VPN-SET
match address 110
exit
interface GigabitEthernet0/1
crypto map VPN-MAP
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 · On PC1: `ping 192.168.2.10`, deux fois : les premiers paquets se perdent pendant l'ouverture du tunnel · twice:
the first packets are lost while the tunnel opens.

Puis sur R1 · Then on R1: `show crypto isakmp sa` (`QM_IDLE`, `ACTIVE`) et · and `show crypto ipsec sa` (les compteurs
`#pkts encaps` et `#pkts decaps` montent à chaque ping · the `#pkts encaps` and `#pkts decaps` counters go up with each ping)

---

GARIN Théophile
