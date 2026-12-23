# Dépannage : RIP version 2 · Troubleshooting: RIP version 2

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`07-rip.pka`](07-rip.pka)
- Corrigé · Solution file : [`07-rip-solution.pkt`](07-rip-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA · Former CCNA (200-125) · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| R2 n'apprend rien de R1 · R2 learns nothing from R1 | R1 : `network 10.0.0.0` manque, RIP ne parle pas sur le lien vers R2 · `network 10.0.0.0` is missing, RIP does not run on the link to R2 |
| R1 et R3 n'apprennent rien de R2 · R1 and R3 learn nothing from R2 | R2 : sans `version 2`, il envoie des annonces de version 1, que ses voisins ignorent · without `version 2`, it sends version 1 updates, which its neighbors ignore |
| R2 n'apprend rien de R3 · R2 learns nothing from R3 | R3 : l'interface passive est G0/1, le lien, au lieu de G0/0, le LAN · the passive interface is G0/1, the link, instead of G0/0, the LAN |
| R2 a deux routes pour 172.16.0.0/16, et un ping sur deux vers PC1 ou PC3 part du mauvais côté · R2 has two routes for 172.16.0.0/16, and every other ping to PC1 or PC3 leaves on the wrong side | R1 et R3 : `no auto-summary` manque, ils résument leur LAN à sa classe · `no auto-summary` is missing on R1 and R3, they summarize their LAN to its class |

## R1

```
enable
configure terminal
router rip
network 10.0.0.0
no auto-summary
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
router rip
version 2
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
router rip
no passive-interface GigabitEthernet0/1
passive-interface GigabitEthernet0/0
no auto-summary
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R2 · On R2: `show ip route rip` (172.16.1.0/24 et · and 172.16.3.0/24 ; 172.16.0.0/16 disparaît en quelques minutes · disappears within a few minutes)
Sur R3 · On R3: `show ip protocols` (`send version 2, receive 2`, `Automatic network summarization is not in effect`)
Sur PC1 · On PC1: `ping 172.16.2.10`, `ping 172.16.3.10`

---

GARIN Théophile
