# Dépannage : un accès Internet en PPPoE · Troubleshooting: an Internet access over PPPoE

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`14-pppoe.pka`](14-pppoe.pka)
- Corrigé · Solution file : [`14-pppoe-solution.pkt`](14-pppoe-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA · Former CCNA (200-125) · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| Aucune session, l'appel de R1 reste sans réponse · No session, R1's call gets no answer | ISP : `pppoe enable group global` manque sur G0/0 · `pppoe enable group global` is missing on G0/0 |
| Aucune session, le port physique n'appelle pour aucune interface Dialer · No session, the physical port calls for no Dialer interface | R1 : `dialer pool 2` sur Dialer1, groupe 1 sur G0/1 · `dialer pool 2` on Dialer1, pool 1 on G0/1 |
| Dialer1 ne reçoit pas d'adresse · Dialer1 gets no address | R1 : mot de passe CHAP `cisco1`, au lieu de `cisco` · CHAP password `cisco1`, instead of `cisco` |
| Session établie, mais PC1 ne joint pas le serveur · Session up, but PC1 does not reach the server | R1 : route par défaut par G0/1, au lieu de Dialer1 · default route through G0/1, instead of Dialer1 |

## ISP

```
enable
configure terminal
interface GigabitEthernet0/0
pppoe enable group global
exit
end
copy running-config startup-config
```

## R1

```
enable
configure terminal
interface Dialer1
dialer pool 1
ppp chap password cisco
exit
no ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/1
ip route 0.0.0.0 0.0.0.0 Dialer1
interface GigabitEthernet0/1
shutdown
no shutdown
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show pppoe session`, `show ip interface brief` (Dialer1 203.0.113.2 ou · or 203.0.113.3)
Sur PC1 · On PC1: `ping 198.51.100.10`

---

GARIN Théophile
