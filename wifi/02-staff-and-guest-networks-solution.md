# Wi-Fi, niveau 2 (intermédiaire) : un réseau pour le personnel, un autre pour les invités · Wi-Fi, level 2 (intermediate): one network for the staff, another for guests

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-staff-and-guest-networks.pka`](02-staff-and-guest-networks.pka)
- Corrigé · Solution file : [`02-staff-and-guest-networks-solution.pkt`](02-staff-and-guest-networks-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1, 5.10 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

La borne ne connaît pas les VLAN : c'est son port, sur le commutateur, qui décide du réseau de ses clients. · The access point knows
nothing about VLANs: its port, on the switch, decides which network its clients are in.

```
enable
configure terminal
interface FastEthernet0/1
switchport mode access
switchport access vlan 10
exit
interface FastEthernet0/2
switchport mode access
switchport access vlan 20
exit
end
copy running-config startup-config
```

## R1

Le refus vise 192.168.0.0/16, donc aussi l'adresse de R1 dans ce VLAN ; les demandes DHCP passent, car elles partent de 0.0.0.0. · The
denial covers 192.168.0.0/16, hence R1's address in this VLAN too; DHCP requests get through, since they come from 0.0.0.0.

```
enable
configure terminal
ip access-list extended INVITES-IN
deny ip 192.168.20.0 0.0.0.255 192.168.0.0 0.0.255.255
permit ip any any
exit
interface GigabitEthernet0/0.20
ip access-group INVITES-IN in
exit
end
copy running-config startup-config
```

## Bornes et portables · Access points and laptops

| Appareil · Device | Où · Where | SSID | Authentication | PSK Pass Phrase | Encryption Type |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AP1 | *Config* → *Port 1* | `PERSONNEL` | WPA2-PSK | `Cle-Du-Personnel1` | AES |
| AP2 | *Config* → *Port 1* | `INVITES` | WPA2-PSK | `Bienvenue-2026` | AES |
| LAP1 | *Config* → *Wireless0* | `PERSONNEL` | WPA2-PSK | `Cle-Du-Personnel1` | AES |
| LAP2 | *Config* → *Wireless0* | `INVITES` | WPA2-PSK | `Bienvenue-2026` | AES |

## Vérifier · Check

Sur LAP1 · On LAP1: `ipconfig` (192.168.10.21), `ping 192.168.30.5`, `ping 203.0.113.10`
Sur LAP2 · On LAP2: `ipconfig` (192.168.20.21), `ping 203.0.113.10` aboutit · succeeds, `ping 192.168.30.5` échoue · fails
Sur R1 · On R1: `show ip dhcp binding`, `show access-lists`

---

GARIN Théophile
