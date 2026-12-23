# Commutateur : adresse de gestion et accès SSH · Switch: management address and SSH access

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-management-svi-and-ssh.pka`](01-management-svi-and-ssh.pka)
- Corrigé · Solution file : [`01-management-svi-and-ssh-solution.pkt`](01-management-svi-and-ssh-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.8, 5.3 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## SW1

La clé RSA se génère après le nom (`hostname`) et le nom de domaine, qui la nomment. Sans `general-keys modulus 1024`,
`crypto key generate rsa` demande la taille de la clé : taper `1024`. · The RSA key is generated after the name
(`hostname`) and the domain name, which name it. Without `general-keys modulus 1024`, `crypto key generate rsa` asks
for the key size: type `1024`.

Dans `show running-config`, `line vty 0 15` devient deux blocs, `line vty 0 4` et `line vty 5 15`, et les mots de passe
sont chiffrés (`secret 5`). · In `show running-config`, `line vty 0 15` becomes two blocks, `line vty 0 4` and
`line vty 5 15`, and the passwords are encrypted (`secret 5`).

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
line vty 0 15
login local
transport input ssh
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur ADMIN (*Desktop* → *Command Prompt*) · On ADMIN: `ping 192.168.1.2`, puis · then `ssh -l admin 192.168.1.2` (mot de
passe · password `cisco`), `enable` (mot de passe · password `class`) ; `telnet 192.168.1.2` est aussitôt coupé par SW1 · is
cut off at once by SW1 (« closed by foreign host »).
Sur SW1 · On SW1: `show ip interface brief` (Vlan1 up/up), `show ip ssh` (SSH Enabled - version 2.0), `show ssh` (la
session ouverte · the open session)

---

GARIN Théophile
