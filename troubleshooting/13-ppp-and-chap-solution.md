# Dépannage : PPP et CHAP sur deux liaisons série · Troubleshooting: PPP and CHAP on two serial links

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`13-ppp-and-chap.pka`](13-ppp-and-chap.pka)
- Corrigé · Solution file : [`13-ppp-and-chap-solution.pkt`](13-ppp-and-chap-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA · Former CCNA (200-125) · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| Liaison R1 – R2 « up/down » · R1 – R2 link “up/down” | R1 : encapsulation HDLC, celle par défaut, face à PPP · HDLC encapsulation, the default one, facing PPP |
| Elle le reste une fois en PPP · It stays so once in PPP | R2 : `username R1 password Cisco`, avec une majuscule · `username R1 password Cisco`, with a capital letter |
| Liaison R2 – R3 « up/down » · R2 – R3 link “up/down” | R3 s'appelle BRANCH3 : R2 n'a pas de compte à ce nom · R3 is called BRANCH3: R2 has no account with this name |
| Elle le reste une fois R3 renommé · It stays so once R3 is renamed | R3 : `username R2` manque · `username R2` is missing |

## R1

```
enable
configure terminal
interface Serial0/0/0
encapsulation ppp
ppp authentication chap
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
username R1 password cisco
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
hostname R3
username R2 password cisco
end
copy running-config startup-config
```

## Vérifier · Check

Sur R2 · On R2: `show ip interface brief` (S0/0/0 et · and S0/0/1 `up` / `up`), `show interfaces Serial0/0/0` (`Encapsulation PPP`)
Sur PC1 · On PC1: `ping 192.168.2.10`, `ping 192.168.3.10`

---

GARIN Théophile
