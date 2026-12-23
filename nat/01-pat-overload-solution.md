# NAT : PAT, tout un LAN derrière une adresse publique · NAT: PAT, a whole LAN behind one public address

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-pat-overload.pka`](01-pat-overload.pka)
- Corrigé · Solution file : [`01-pat-overload-solution.pkt`](01-pat-overload-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.1, CCNP ENCOR (350-401 v1.2) 3.3 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

`show ip nat translations`, juste après un ping : une ligne par échange, l'adresse privée du PC (*Inside local*) devenue
203.0.113.2 (*Inside global*). · Right after a ping: one line per exchange, the PC's private address (*Inside local*)
turned into 203.0.113.2 (*Inside global*).

```
enable
configure terminal
access-list 1 permit 192.168.1.0 0.0.0.255
interface GigabitEthernet0/0
ip nat inside
exit
interface GigabitEthernet0/1
ip nat outside
exit
ip nat inside source list 1 interface GigabitEthernet0/1 overload
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 (*Desktop* → *Command Prompt*) · On PC1: `ping 198.51.100.10` ; puis sur R1 · then on R1: `show ip nat translations`,
`show ip nat statistics`

---

GARIN Théophile
