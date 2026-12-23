# DHCP : relayer les demandes vers un serveur distant · DHCP: relaying requests to a remote server

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-dhcp-relay.pka`](02-dhcp-relay.pka)
- Corrigé · Solution file : [`02-dhcp-relay-solution.pkt`](02-dhcp-relay-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.6 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R2

```
enable
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp pool LAN10
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 192.168.20.10
exit
end
copy running-config startup-config
```

## R1

Le relais se règle sur l'interface qui reçoit les demandes, côté PC. · The relay is set on the interface that receives
the requests, on the PC side.

```
enable
configure terminal
interface GigabitEthernet0/0
ip helper-address 10.0.12.2
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur chaque PC (*Desktop* → *Command Prompt*) · On each PC: `ipconfig /renew`, puis · then `ipconfig /all` (adresse à partir de ·
address from 192.168.10.21, passerelle · gateway 192.168.10.1, DNS 192.168.20.10), `ping 192.168.20.10` ; sur R2 · on R2:
`show ip dhcp binding`

Un `ipconfig /renew` tapé moins d'une minute après l'ouverture du fichier peut échouer (« DHCP request failed ») : les ports
du commutateur ne transmettent pas encore. Les PC du corrigé redemandent d'eux-mêmes leur adresse à l'ouverture. · An
`ipconfig /renew` typed less than a minute after opening the file may fail: the switch ports are not forwarding yet. The
PCs in the solution file request their address by themselves when it opens.

---

GARIN Théophile
