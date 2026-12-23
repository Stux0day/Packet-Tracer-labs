# PPP : une liaison série authentifiée par CHAP · PPP: a serial link authenticated with CHAP

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-ppp-with-chap.pka`](01-ppp-with-chap.pka)
- Corrigé · Solution file : [`01-ppp-with-chap-solution.pkt`](01-ppp-with-chap-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA · Former CCNA (200-125) · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

R1 porte le côté DCE du câble, à voir par `show controllers Serial0/0/0` : lui seul reçoit `clock rate`. · R1 has the DCE
end of the cable, as `show controllers Serial0/0/0` shows: only R1 gets `clock rate`.

```
enable
configure terminal
username R2 password cisco
interface Serial0/0/0
ip address 10.0.12.1 255.255.255.252
clock rate 128000
encapsulation ppp
ppp authentication chap
no shutdown
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
username R1 password cisco
interface Serial0/0/0
ip address 10.0.12.2 255.255.255.252
encapsulation ppp
ppp authentication chap
no shutdown
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur chaque routeur · On each router: `show interfaces Serial0/0/0` (up/up, `Encapsulation PPP`, `LCP Open`,
`Open: IPCP, CDPCP`) ; sur PC1 · on PC1: `ping 192.168.2.10`
Un mot de passe différent d'un côté laisse la ligne up/down · A different password on one side leaves the line up/down.

---

GARIN Théophile
