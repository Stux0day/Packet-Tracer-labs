# Dépannage : VTP, DHCP snooping et sécurité des ports · Troubleshooting: VTP, DHCP snooping and port security

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`17-vtp-and-switch-security.pka`](17-vtp-and-switch-security.pka)
- Corrigé · Solution file : [`17-vtp-and-switch-security-solution.pkt`](17-vtp-and-switch-security-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.1, 2.2, 5.7, Ancien CCNA · Former CCNA (200-125) · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| SW2 ne connaît pas les VLAN 10 et 20 · SW2 does not know VLANs 10 and 20 | SW2 : domaine VTP `LABO`, au lieu de `LAB` · VTP domain `LABO`, instead of `LAB` |
| Aucun PC n'obtient d'adresse · No PC gets an address | SW2 : G0/1 n'est pas approuvé (`ip dhcp snooping trust`), les réponses de R1 sont jetées · G0/1 is not trusted (`ip dhcp snooping trust`), R1's replies are dropped |
| PC3 n'obtient pas d'adresse, dans le VLAN 20 · PC3 gets no address, in VLAN 20 | SW1 : le trunk vers R1 ne laisse passer que le VLAN 10 · the trunk to R1 only carries VLAN 10 |
| De PC1 et PC2, un seul communique · Of PC1 and PC2, only one communicates | SW2 : Fa0/1 n'accepte qu'une adresse MAC, la valeur par défaut, pour deux PC · Fa0/1 only accepts one MAC address, the default, for two PCs |

## SW1

```
enable
configure terminal
interface GigabitEthernet0/1
switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config
```

## SW2

```
enable
configure terminal
vtp domain LAB
interface GigabitEthernet0/1
ip dhcp snooping trust
exit
interface FastEthernet0/1
switchport port-security maximum 2
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur SW2 · On SW2: `show vlan brief` (10 et · and 20), `show ip dhcp snooping binding` (trois baux · three leases), `show port-security`
Sur chaque PC · On each PC: `ipconfig /renew`, `ping 192.168.99.10`

---

GARIN Théophile
