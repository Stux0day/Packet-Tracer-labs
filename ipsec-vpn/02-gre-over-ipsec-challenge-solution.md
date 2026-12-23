# VPN IPsec, niveau 2 (défi) : OSPF dans un tunnel GRE chiffré · IPsec VPN, level 2 (challenge): OSPF inside an encrypted GRE tunnel

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-gre-over-ipsec-challenge.pka`](02-gre-over-ipsec-challenge.pka)
- Corrigé · Solution file : [`02-gre-over-ipsec-challenge-solution.pkt`](02-gre-over-ipsec-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 2.2 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Rien à configurer sur ISP. La licence `securityk9`, sans laquelle les commandes `crypto` n'existent pas sur un 2911, est
déjà active sur R1 et R2. · Nothing to configure on ISP. The `securityk9` license, without which the `crypto` commands do
not exist on a 2911, is already active on R1 and R2.

## R1

Le tunnel d'abord, le chiffrement ensuite : on peut vérifier le premier avant d'ajouter le second. L'ACL ne nomme plus les réseaux
privés : pour ISP comme pour la crypto map, tout est déjà du GRE entre deux adresses publiques. · The tunnel first, the encryption
next: the former can be checked before adding the latter. The ACL no longer names the private networks: to ISP as to the crypto map,
everything is already GRE between two public addresses.

```
enable
configure terminal
interface Tunnel0
ip address 10.255.0.1 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 198.51.100.2
exit
router ospf 1
router-id 1.1.1.1
network 10.255.0.0 0.0.0.3 area 0
network 192.168.1.0 0.0.0.255 area 0
passive-interface GigabitEthernet0/0
exit
crypto isakmp policy 10
encryption aes 256
hash sha
authentication pre-share
group 5
exit
crypto isakmp key VPNKEY address 198.51.100.2
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 110 permit gre host 203.0.113.2 host 198.51.100.2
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

L'image de R1. · R1's mirror image.

```
enable
configure terminal
interface Tunnel0
ip address 10.255.0.2 255.255.255.252
tunnel source GigabitEthernet0/1
tunnel destination 203.0.113.2
exit
router ospf 1
router-id 2.2.2.2
network 10.255.0.0 0.0.0.3 area 0
network 192.168.2.0 0.0.0.255 area 0
passive-interface GigabitEthernet0/0
exit
crypto isakmp policy 10
encryption aes 256
hash sha
authentication pre-share
group 5
exit
crypto isakmp key VPNKEY address 203.0.113.2
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 110 permit gre host 198.51.100.2 host 203.0.113.2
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

Sur R1 · On R1: `show ip ospf neighbor` (R2, `FULL/  -`, par · over Tunnel0), `show ip route ospf` (192.168.2.0/24 par · through
Tunnel0), `show crypto isakmp sa` (`QM_IDLE`), `show crypto ipsec sa` (compteurs `encaps` et `decaps` en hausse, même sans ping : OSPF
passe aussi · `encaps` and `decaps` counters going up, even without a ping: OSPF goes through too) ; sur PC1 · on PC1:
`ping 192.168.2.10`

Négociation coincée (état `MM_…` qui dure) : sur ce routeur, `interface GigabitEthernet0/1`, `no crypto map`, puis `crypto map
VPN-MAP`. · Negotiation stuck (lasting `MM_…` state): on that router, `interface GigabitEthernet0/1`, `no crypto map`, then `crypto map
VPN-MAP`.

---

GARIN Théophile
