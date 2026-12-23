# DHCP snooping : bloquer un serveur DHCP pirate · DHCP snooping: blocking a rogue DHCP server

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-rogue-dhcp-server.pka`](01-rogue-dhcp-server.pka)
- Corrigé · Solution file : [`01-rogue-dhcp-server-solution.pkt`](01-rogue-dhcp-server-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 5.7 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

Fa0/10, où est branché ROGUE, ne demande aucune commande : un port est « non approuvé » par défaut, et ses réponses DHCP
sont jetées. · Fa0/10, where ROGUE is plugged in, needs no command: a port is untrusted by default, and its DHCP
replies are dropped.

```
enable
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 1
no ip dhcp snooping information option
interface GigabitEthernet0/1
ip dhcp snooping trust
exit
interface range FastEthernet0/1 - 2
ip dhcp snooping limit rate 5
exit
end
copy running-config startup-config
```

## PC1, PC2

Redemander une adresse (*Desktop* → *Command Prompt*) · Ask for a new address:

```
ipconfig /renew
```

## Vérifier · Check

Sur PC1 et PC2 · On PC1 and PC2: `ipconfig /all` (passerelle et serveur DHCP · default gateway and DHCP server:
192.168.1.1), `ping 10.0.0.10`
Sur SW1 · On SW1: `show ip dhcp snooping` (G0/1 `yes`, les autres ports · the other ports `no`),
`show ip dhcp snooping binding` (adresse MAC, adresse IP et port de chaque PC · MAC address, IP address and port of each PC)

---

GARIN Théophile
