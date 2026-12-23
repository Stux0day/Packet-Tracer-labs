# Téléphonie IP : VLAN voix et deux téléphones · IP telephony: voice VLAN and two phones

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-voice-vlan-and-ip-phones.pka`](01-voice-vlan-and-ip-phones.pka)
- Corrigé · Solution file : [`01-voice-vlan-and-ip-phones-solution.pkt`](01-voice-vlan-and-ip-phones-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : Ancien CCNA Collaboration · Former CCNA Collaboration (210-060), CCNA (200-301 v1.1) 2.1 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Pourquoi un 2811 ? Il sait servir de central téléphonique (`telephony-service`) ; le 2911 des autres TP refuse cette commande
dans Packet Tracer. · Why a 2811? It can act as a call manager (`telephony-service`); the 2911 used in the other labs refuses
this command in Packet Tracer.

## SW1

Le PC reste dans le VLAN 10, sans étiquette ; seul le téléphone étiquette ses trames, dans le VLAN 20. · The PC stays in VLAN
10, untagged; only the phone tags its frames, in VLAN 20.

```
enable
configure terminal
interface range FastEthernet0/1 - 2
switchport voice vlan 20
exit
end
copy running-config startup-config
```

## R1

`auto assign` ajoute de lui-même à la configuration un bloc `ephone` par téléphone enregistré. · `auto assign` adds an `ephone`
block to the configuration by itself for each registered phone.

```
enable
configure terminal
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool VOICE
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
option 150 ip 192.168.20.1
exit
telephony-service
max-ephones 2
max-dn 2
ip source-address 192.168.20.1 port 2000
auto assign 1 to 2
exit
ephone-dn 1
number 1001
exit
ephone-dn 2
number 1002
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ephone` (deux téléphones · two phones, `REGISTERED`, numéros · numbers 1001 et · and 1002), `show ip dhcp
binding` ; sur SW1 · on SW1: `show vlan brief` (Fa0/1 et · and Fa0/2 dans · in DATA et · and VOICE) ; sur PC1 · on PC1:
`ping 192.168.10.12`

Les téléphones s'enregistrent en une à deux minutes ; lequel reçoit 1001 dépend de leur ordre d'arrivée. · The phones register
within one to two minutes; which one gets 1001 depends on the order in which they arrive.

Un appel · A call: ouvrir TEL1 et TEL2, onglet *GUI* ; décrocher TEL1 (clic sur le combiné), composer le numéro affiché par TEL2,
puis décrocher TEL2 : `show ephone` affiche `CONNECTED` sur les deux lignes. · open TEL1 and TEL2, *GUI* tab; pick up TEL1 (click
the handset), dial the number shown by TEL2, then pick up TEL2: `show ephone` shows `CONNECTED` on both lines.

---

GARIN Théophile
