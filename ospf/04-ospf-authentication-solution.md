# OSPF : écarter un routeur intrus par une authentification MD5 · OSPF: shutting out a rogue router with MD5 authentication

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`04-ospf-authentication.pka`](04-ospf-authentication.pka)
- Corrigé · Solution file : [`04-ospf-authentication-solution.pkt`](04-ospf-authentication-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.10 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Rien à configurer sur ROGUE ni sur SW1 : l'intrus s'écarte depuis les routeurs légitimes. · Nothing to configure on ROGUE or
SW1: the rogue router is shut out from the legitimate ones.

R1 est le routeur désigné (DR) du réseau 10.0.0.0/24 : les autres ont `ip ospf priority 0`. · R1 is the designated router
(DR) of the 10.0.0.0/24 network: the others have `ip ospf priority 0`.

## R1

Une fois R1 seul configuré, il perd tous ses voisins en 40 secondes : R2 et R3 n'ont pas encore la clé. C'est normal, et
provisoire. · Once R1 alone is configured, it loses all its neighbors within 40 seconds: R2 and R3 do not have the key yet.
This is expected, and temporary.

```
enable
configure terminal
interface GigabitEthernet0/1
ip ospf message-digest-key 1 md5 OSPFKEY
ip ospf authentication message-digest
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface GigabitEthernet0/1
ip ospf message-digest-key 1 md5 OSPFKEY
ip ospf authentication message-digest
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
interface GigabitEthernet0/1
ip ospf message-digest-key 1 md5 OSPFKEY
ip ospf authentication message-digest
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 · On R1: `show ip ospf neighbor` (R2 et R3, sans 9.9.9.9 · R2 and R3, without 9.9.9.9), `show ip route ospf`
(plus de route vers · no route left to 192.168.3.128/25), `show ip ospf interface GigabitEthernet0/1` (`Message digest
authentication enabled`)

Sur ROGUE · On ROGUE: `show ip ospf neighbor` (vide · empty) ; sur PC1 · on PC1: `tracert 192.168.3.200` (par · through
10.0.0.3, non par · not 10.0.0.99)

---

GARIN Théophile
