# Dépannage : deux téléphones IP muets · Troubleshooting: two silent IP phones

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`21-ip-telephony.pka`](21-ip-telephony.pka)
- Corrigé · Solution file : [`21-ip-telephony-solution.pkt`](21-ip-telephony-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA Collaboration · Former CCNA Collaboration (210-060), CCNA (200-301 v1.1) 2.1 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| TEL2 ne reçoit pas d'adresse de téléphone · TEL2 receives no phone address | SW1 : `switchport voice vlan 20` manque sur Fa0/2 · `switchport voice vlan 20` is missing on Fa0/2 |
| Les téléphones ont une adresse, mais aucun numéro · The phones have an address, but no number | R1 : l'option 150 manque au pool VOICE · option 150 is missing from the VOICE pool |
| Aucun téléphone n'apparaît dans `show ephone` · No phone appears in `show ephone` | R1 : `ip source-address 192.168.10.1`, dans le VLAN des données · `ip source-address 192.168.10.1`, in the data VLAN |
| Un seul téléphone reçoit un numéro · Only one phone receives a number | R1 : `auto assign 1 to 1` · `auto assign 1 to 1` |

## SW1

```
enable
configure terminal
interface FastEthernet0/2
switchport voice vlan 20
exit
end
copy running-config startup-config
```

## R1

```
enable
configure terminal
ip dhcp pool VOICE
option 150 ip 192.168.20.1
exit
telephony-service
ip source-address 192.168.20.1 port 2000
auto assign 1 to 2
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ephone` (deux téléphones · two phones, `REGISTERED`)
Sur TEL1 · On TEL1: onglet · tab *GUI*, décrocher · pick up, `1002`

---

GARIN Théophile
