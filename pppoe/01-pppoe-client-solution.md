# PPPoE : se connecter à un fournisseur d'accès · PPPoE: connecting to a service provider

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-pppoe-client.pka`](01-pppoe-client.pka)
- Corrigé · Solution file : [`01-pppoe-client-solution.pkt`](01-pppoe-client-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA · Former CCNA (200-125) · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Rien à configurer sur ISP : il attend l'identifiant `client1`, mot de passe `cisco`. · Nothing to configure on ISP: it expects
the user name `client1`, password `cisco`.

## R1

G0/1 n'a pas d'adresse IP : c'est Dialer1 qui la reçoit. `ip route … Dialer1` affiche un avertissement sans conséquence ici. ·
G0/1 has no IP address: Dialer1 receives it. `ip route … Dialer1` prints a warning with no consequence here.

```
enable
configure terminal
interface Dialer1
encapsulation ppp
ip address negotiated
ip mtu 1492
dialer pool 1
ppp chap hostname client1
ppp chap password cisco
exit
interface GigabitEthernet0/1
pppoe enable
pppoe-client dial-pool-number 1
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 Dialer1
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip interface brief` (Dialer1 : 203.0.113.2 ou · or 203.0.113.3, `IPCP`), `show pppoe session` (une session · one session),
`show ip route` ; sur PC1 · on PC1: `ping 198.51.100.10`

Dialer1 `unassigned` : identifiants à revoir, puis `shutdown` et `no shutdown` sur G0/1. · Dialer1 `unassigned`: check the credentials,
then `shutdown` and `no shutdown` on G0/1.

---

GARIN Théophile
