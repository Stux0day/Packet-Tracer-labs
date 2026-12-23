# Dépannage : deux réseaux Wi-Fi · Troubleshooting: two Wi-Fi networks

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`23-wifi.pka`](23-wifi.pka)
- Corrigé · Solution file : [`23-wifi-solution.pkt`](23-wifi-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1, 5.10 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| LAP1 ne se connecte pas à AP1 · LAP1 does not connect to AP1 | LAP1 : clé `Cle-Du-Personnel`, sans le 1 final · key `Cle-Du-Personnel`, without the final 1 |
| LAP2 ne se connecte pas à AP2 · LAP2 does not connect to AP2 | LAP2 : SSID `INVITE`, au lieu de `INVITES` · SSID `INVITE`, instead of `INVITES` |
| LAP1, connecté, reçoit une adresse d'invité · LAP1, once connected, receives a guest address | SW1 : Fa0/1, le port d'AP1, est dans le VLAN 20, au lieu du 10 · Fa0/1, the port of AP1, is in VLAN 20, instead of 10 |
| LAP2 a une adresse, mais ne joint pas WEB · LAP2 has an address, but does not reach WEB | R1 : le pool VLAN20 donne la passerelle 192.168.20.254, au lieu de 192.168.20.1 · the VLAN20 pool gives the default gateway 192.168.20.254, instead of 192.168.20.1 |

## SW1

```
enable
configure terminal
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
exit
end
copy running-config startup-config
```

## R1

```
enable
configure terminal
ip dhcp pool VLAN20
default-router 192.168.20.1
exit
end
copy running-config startup-config
```

## Portables · Laptops

| Appareil · Device | *Config* → *Wireless0* |
| :--- | :--- |
| LAP1 | PSK Pass Phrase : `Cle-Du-Personnel1` |
| LAP2 | SSID : `INVITES` |

## Vérifier · Check

Sur chaque portable · On each laptop: `ipconfig /renew` (LAP1 en · in 192.168.10.0/24, LAP2 en · in 192.168.20.0/24, passerelle · default gateway `.1`), `ping 203.0.113.10`
Sur SW1 · On SW1: `show vlan brief`

---

GARIN Théophile
