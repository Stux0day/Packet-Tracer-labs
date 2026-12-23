# PPP, défi : un siège, deux agences, PAP et CHAP · PPP, challenge: headquarters, two branches, PAP and CHAP

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-star-pap-and-chap-challenge.pka`](02-star-pap-and-chap-challenge.pka)
- Corrigé · Solution file : [`02-star-pap-and-chap-challenge-solution.pkt`](02-star-pap-and-chap-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA · Former CCNA (200-125) · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

```
enable
configure terminal
username R2 password papkey
username R3 password chapkey
interface Serial0/0/0
ip address 10.0.12.1 255.255.255.252
encapsulation ppp
ppp authentication pap
ppp pap sent-username R1 password papkey
clock rate 128000
no shutdown
exit
interface Serial0/0/1
ip address 10.0.13.1 255.255.255.252
encapsulation ppp
ppp authentication chap
clock rate 128000
no shutdown
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
username R1 password papkey
interface Serial0/0/0
ip address 10.0.12.2 255.255.255.252
encapsulation ppp
ppp authentication pap
ppp pap sent-username R2 password papkey
no shutdown
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
username R1 password chapkey
interface Serial0/0/0
ip address 10.0.13.2 255.255.255.252
encapsulation ppp
ppp authentication chap
no shutdown
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip interface brief` (S0/0/0 et · and S0/0/1 `up` / `up`), `show interfaces Serial0/0/0`
Sur PC2 · On PC2: `ping 192.168.1.10`, `ping 192.168.3.10`

---

GARIN Théophile
