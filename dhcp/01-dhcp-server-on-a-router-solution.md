# DHCP : un routeur serveur DHCP · DHCP: a router as DHCP server

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-dhcp-server-on-a-router.pka`](01-dhcp-server-on-a-router.pka)
- Corrigé · Solution file : [`01-dhcp-server-on-a-router-solution.pkt`](01-dhcp-server-on-a-router-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.3 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

Les exclusions avant le pool : sinon un PC peut recevoir une adresse réservée. · The exclusions before the pool:
otherwise a PC may receive a reserved address.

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

## Vérifier · Check

Sur chaque PC (*Desktop* → *Command Prompt*) · On each PC: `ipconfig /renew`, puis · then `ipconfig /all` (adresse à partir de ·
address from 192.168.10.21, passerelle · gateway 192.168.10.1, DNS 192.168.20.10), `ping 192.168.20.10` ; sur R1 · on R1:
`show ip dhcp binding`

Un `ipconfig /renew` tapé moins d'une minute après l'ouverture du fichier peut échouer (« DHCP request failed ») : les ports
du commutateur ne transmettent pas encore. Les PC du corrigé redemandent d'eux-mêmes leur adresse à l'ouverture. · An
`ipconfig /renew` typed less than a minute after opening the file may fail: the switch ports are not forwarding yet. The
PCs in the solution file request their address by themselves when it opens.

---

GARIN Théophile
