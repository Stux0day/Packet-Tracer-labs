# Dépannage : administrer à distance (SSH, RADIUS, NTP, syslog) · Troubleshooting: remote management (SSH, RADIUS, NTP, syslog)

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`18-remote-management.pka`](18-remote-management.pka)
- Corrigé · Solution file : [`18-remote-management-solution.pkt`](18-remote-management-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.2, 4.5, 4.8, CCNP ENCOR (350-401 v1.2) 5.1 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| ADMIN ne joint pas SW1, alors que SRV et R1 le joignent · ADMIN does not reach SW1, although SRV and R1 do | SW1 : passerelle 192.168.1.254, une adresse que personne ne porte · default gateway 192.168.1.254, an address nobody has |
| SRV ne reçoit aucun message de SW1 · SRV receives no message from SW1 | SW1 : `logging host 192.168.1.205`, au lieu de 192.168.1.250 · `logging host 192.168.1.205`, instead of 192.168.1.250 |
| `ssh -l admin 192.168.1.1` refusé d'emblée · `ssh -l admin 192.168.1.1` refused at once | R1 : `transport input telnet` sur les lignes vty · `transport input telnet` on the vty lines |
| Le compte `admin` est refusé · The `admin` account is refused | R1 : clé RADIUS `radius12`, au lieu de `radius123` · RADIUS key `radius12`, instead of `radius123` |
| L'heure de R1 n'est pas synchronisée · R1's clock is not synchronized | R1 : `ntp server 192.168.1.25`, au lieu de 192.168.1.250 · `ntp server 192.168.1.25`, instead of 192.168.1.250 |

## SW1

```
enable
configure terminal
ip default-gateway 192.168.1.1
no logging host 192.168.1.205
logging host 192.168.1.250
end
copy running-config startup-config
```

## R1

```
enable
configure terminal
radius server SRV
key radius123
exit
line vty 0 4
transport input ssh
exit
no ntp server 192.168.1.25
ntp server 192.168.1.250
end
copy running-config startup-config
```

## Vérifier · Check

Sur ADMIN · On ADMIN: `ping 192.168.1.2`, `ssh -l admin 192.168.1.1` (mot de passe · password `packet`)
Sur R1 · On R1: `show ntp status` (`Clock is synchronized`, au bout de quelques minutes · after a few minutes)
Sur SRV · On SRV: *Services* → *SYSLOG*

---

GARIN Théophile
