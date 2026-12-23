# Sécurité des ports : limiter les adresses MAC d'un port · Port security: limiting the MAC addresses on a port

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-port-security-sticky.pka`](01-port-security-sticky.pka)
- Corrigé · Solution file : [`01-port-security-sticky-solution.pkt`](01-port-security-sticky-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 5.7 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

`switchport mode access` d'abord : un port dynamique refuse `switchport port-security`. Les adresses sticky
s'ajoutent à la configuration courante dès la première trame de chaque PC ; `copy running-config startup-config` les
enregistre. · `switchport mode access` first: a dynamic port refuses `switchport port-security`. Sticky addresses are
added to the running configuration from each PC's first frame; `copy running-config startup-config` saves them.

```
enable
configure terminal
interface range FastEthernet0/1 - 2
switchport mode access
switchport port-security
switchport port-security maximum 2
switchport port-security mac-address sticky
switchport port-security violation restrict
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 et PC2 (*Desktop* → *Command Prompt*) · On PC1 and PC2: `ping 192.168.1.10` ; puis sur SW1 · then on SW1:
`show port-security` (Fa0/1 et Fa0/2 : 2 adresses au plus, action *Restrict* · at most 2 addresses, *Restrict* action),
`show port-security interface FastEthernet0/1` (état, mode de violation, adresses · status, violation mode, addresses),
`show port-security address` (adresses apprises, type *SecureSticky* · learned addresses, *SecureSticky* type),
`show running-config` (sous Fa0/1 et Fa0/2 · under Fa0/1 and Fa0/2: `switchport port-security mac-address sticky`
suivie de l'adresse MAC du PC · followed by the PC's MAC address)

---

GARIN Théophile
