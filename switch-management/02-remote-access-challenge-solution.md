# Administration, défi : n'ouvrir l'accès à distance qu'à un poste · Management, challenge: opening remote access to a single host

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-remote-access-challenge.pka`](02-remote-access-challenge.pka)
- Corrigé · Solution file : [`02-remote-access-challenge-solution.pkt`](02-remote-access-challenge-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.8, 5.3, 5.6, CCNP ENCOR (350-401 v1.2) 5.1 · défi · challenge

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

```
enable
configure terminal
interface vlan 1
ip address 192.168.1.2 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.1.1
enable secret class
username admin secret cisco
ip domain-name lab.local
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
ip access-list standard ADMINS
permit host 192.168.99.10
exit
line vty 0 4
login local
transport input ssh
access-class ADMINS in
exec-timeout 5 0
exit
line vty 5 15
login local
transport input ssh
access-class ADMINS in
exec-timeout 5 0
exit
end
copy running-config startup-config
```

## R1

```
enable
configure terminal
enable secret class
username admin secret cisco
ip domain-name lab.local
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
ip access-list standard ADMINS
permit host 192.168.99.10
exit
line vty 0 4
login local
transport input ssh
access-class ADMINS in
exec-timeout 5 0
exit
login block-for 120 attempts 3 within 60
end
copy running-config startup-config
```

## Vérifier · Check

Sur ADMIN · On ADMIN: `ssh -l admin 192.168.1.2`, `ssh -l admin 192.168.99.1` (mot de passe · password `cisco`), `telnet 192.168.99.1` (refusé · refused)
Sur USER · On USER: `ssh -l admin 192.168.1.2` (refusé · refused)
Sur R1 · On R1: `show ip ssh`, `show access-lists`

---

GARIN Théophile
