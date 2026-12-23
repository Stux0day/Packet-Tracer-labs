# EtherChannel, défi : trois liens doublés, trois façons de les négocier · EtherChannel, challenge: three double links, three ways to negotiate them

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-triangle-challenge.pka`](03-triangle-challenge.pka)
- Corrigé · Solution file : [`03-triangle-challenge-solution.pkt`](03-triangle-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.4, CCNP ENCOR (350-401 v1.2) 3.1 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

```
enable
configure terminal
interface FastEthernet0/21
channel-group 1 mode active
exit
interface FastEthernet0/22
channel-group 1 mode active
exit
interface Port-channel1
switchport mode trunk
exit
interface FastEthernet0/23
channel-group 2 mode on
exit
interface FastEthernet0/24
channel-group 2 mode on
exit
interface Port-channel2
switchport mode trunk
exit
end
copy running-config startup-config
```

## SW2

```
enable
configure terminal
interface FastEthernet0/21
channel-group 1 mode active
exit
interface FastEthernet0/22
channel-group 1 mode active
exit
interface Port-channel1
switchport mode trunk
exit
interface FastEthernet0/23
channel-group 3 mode desirable
exit
interface FastEthernet0/24
channel-group 3 mode desirable
exit
interface Port-channel3
switchport mode trunk
exit
end
copy running-config startup-config
```

## SW3

```
enable
configure terminal
interface FastEthernet0/23
channel-group 3 mode desirable
exit
interface FastEthernet0/24
channel-group 3 mode desirable
exit
interface Port-channel3
switchport mode trunk
exit
interface FastEthernet0/21
channel-group 2 mode on
exit
interface FastEthernet0/22
channel-group 2 mode on
exit
interface Port-channel2
switchport mode trunk
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur chaque commutateur · On each switch: `show etherchannel summary` (`SU`, ports `P`, protocole · protocol LACP, PAgP ou · or `-`)
Sur SW2 · On SW2: `show spanning-tree vlan 10` (STP ne voit que des · STP only sees `Po`)

---

GARIN Théophile
