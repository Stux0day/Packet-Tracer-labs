# VLAN : routage inter-VLAN par un routeur · VLANs: inter-VLAN routing with a router

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-inter-vlan-routing.pka`](03-inter-vlan-routing.pka)
- Corrigé · Solution file : [`03-inter-vlan-routing-solution.pkt`](03-inter-vlan-routing-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- Un routeur vierge propose d'abord l'assistant de configuration (« Would you like to enter the initial configuration
  dialog? ») : répondre `no`. · A blank router first offers the initial configuration dialog: answer `no`.
- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

```
enable
configure terminal
interface GigabitEthernet0/1
switchport mode trunk
exit
end
copy running-config startup-config
```

## R1

L'interface physique G0/0 s'allume, sans adresse ; une sous-interface par VLAN porte l'étiquette 802.1Q et la passerelle.
· The physical G0/0 interface is enabled, with no address; one subinterface per VLAN carries the 802.1Q tag and the gateway.

```
enable
configure terminal
hostname R1
interface GigabitEthernet0/0
no shutdown
exit
interface GigabitEthernet0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
interface GigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur PC1 (*Desktop* → *Command Prompt*) · On PC1: `ping 192.168.20.12`, `tracert 192.168.20.12` ; sur R1 · on R1:
`show ip interface brief`

---

GARIN Théophile
