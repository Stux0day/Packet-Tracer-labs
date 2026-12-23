# EtherChannel : un lien routé entre deux commutateurs de niveau 3 · EtherChannel: a routed link between two Layer 3 switches

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-layer3-etherchannel.pka`](02-layer3-etherchannel.pka)
- Corrigé · Solution file : [`02-layer3-etherchannel-solution.pkt`](02-layer3-etherchannel-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.4 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Pourquoi un 3560 ? Un lien routé demande un commutateur de niveau 3 : le 2960 des autres TP ne connaît pas `no switchport`. ·
Why a 3560? A routed link takes a Layer 3 switch: the 2960 used in the other labs does not know `no switchport`.

## SW1

Tant que SW2 n'est pas configuré, les deux ports restent suspendus : « LACP currently not enabled on the remote port ». · As
long as SW2 is not configured, both ports stay suspended: “LACP currently not enabled on the remote port”.

```
enable
configure terminal
interface range GigabitEthernet0/1 - 2
no switchport
channel-group 1 mode active
exit
interface Port-channel1
ip address 10.0.0.1 255.255.255.252
exit
ip route 192.168.20.0 255.255.255.0 10.0.0.2
end
copy running-config startup-config
```

## SW2

```
enable
configure terminal
interface range GigabitEthernet0/1 - 2
no switchport
channel-group 1 mode active
exit
interface Port-channel1
ip address 10.0.0.2 255.255.255.252
exit
ip route 192.168.10.0 255.255.255.0 10.0.0.1
end
copy running-config startup-config
```

## Vérifier · Check

Sur SW1 · On SW1: `show etherchannel summary` (`Po1(RU)`, `R` pour · for Layer 3, `Gig0/1(P) Gig0/2(P)`), `show ip route`
(10.0.0.0 par · through Port-channel1) ; sur PC1 · on PC1: `ping 192.168.20.10`

Puis la panne d'un câble · Then the failure of one cable:

```
configure terminal
interface GigabitEthernet0/1
shutdown
end
show etherchannel summary
```

Il ne reste qu'un port en service, et le ping depuis PC1 aboutit toujours : ni l'adresse ni la route n'ont changé. Rétablir
le port par `no shutdown`. · Only one port is left in use, and the ping from PC1 still succeeds: neither the address nor the
route has changed. Restore the port with `no shutdown`.

---

GARIN Théophile
