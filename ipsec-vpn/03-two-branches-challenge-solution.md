# VPN IPsec, défi : un siège et deux agences · IPsec VPN, challenge: headquarters and two branches

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-two-branches-challenge.pka`](03-two-branches-challenge.pka)
- Corrigé · Solution file : [`03-two-branches-challenge-solution.pkt`](03-two-branches-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 2.2, CCNA (200-301 v1.1) 5.5 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R2

```
enable
configure terminal
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit
crypto isakmp key KEY-R2 address 203.0.113.2
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 112 permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
crypto map VPN-MAP 10 ipsec-isakmp
set peer 203.0.113.2
set transform-set VPN-SET
match address 112
exit
interface GigabitEthernet0/1
crypto map VPN-MAP
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit
crypto isakmp key KEY-R3 address 203.0.113.2
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 113 permit ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255
crypto map VPN-MAP 10 ipsec-isakmp
set peer 203.0.113.2
set transform-set VPN-SET
match address 113
exit
interface GigabitEthernet0/1
crypto map VPN-MAP
exit
end
copy running-config startup-config
```

## R1

```
enable
configure terminal
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit
crypto isakmp key KEY-R2 address 203.0.113.6
crypto isakmp key KEY-R3 address 203.0.113.10
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 112 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255
access-list 113 permit ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
crypto map VPN-MAP 10 ipsec-isakmp
set peer 203.0.113.6
set transform-set VPN-SET
match address 112
exit
crypto map VPN-MAP 20 ipsec-isakmp
set peer 203.0.113.10
set transform-set VPN-SET
match address 113
exit
interface GigabitEthernet0/1
crypto map VPN-MAP
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 · On PC1: `ping 192.168.2.10`, `ping 192.168.3.10` (deux fois chacun · twice each)
Sur R1 · On R1: `show crypto isakmp sa` (deux lignes · two lines, `QM_IDLE`), `show crypto map`

---

GARIN Théophile
