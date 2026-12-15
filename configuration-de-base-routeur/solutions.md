# Configurer un routeur Cisco : solution · Basic Cisco router configuration: solution

**À lire après avoir cherché · Read after trying.**

Les commandes à taper sur R1, depuis PC-ADMIN (*Desktop* → *Terminal*, réglages proposés, *OK*), et le corrigé
[`configurer-routeur-corrige.pkt`](configurer-routeur-corrige.pkt) : R1 configuré, à ouvrir dans Packet Tracer 9.0.1.
Le bloc se colle tel quel dans le terminal.

The commands to type on R1, from PC-ADMIN (*Desktop* → *Terminal*, default settings, *OK*), and the solution file
[`configurer-routeur-corrige.pkt`](configurer-routeur-corrige.pkt): R1 configured, to open in Packet Tracer 9.0.1.
The block can be pasted as is into the terminal.

- Au premier démarrage, répondre `no` à l'assistant de configuration (« Would you like to enter the initial
  configuration dialog? »). · On first boot, answer `no` to the initial configuration dialog.
- Remplacer `mot_de_passe_enable` et `mot_de_passe_admin` par deux mots de passe solides, différents, d'au moins dix
  caractères. · Replace `mot_de_passe_enable` and `mot_de_passe_admin` with two strong, different passwords of at least
  ten characters.
- `crypto key generate rsa general-keys modulus 2048` crée la clé de 2048 bits d'un coup ; `crypto key generate rsa`
  seul demande la taille, à laquelle on répond `2048`. · `crypto key generate rsa general-keys modulus 2048` creates the
  2048-bit key in one go; `crypto key generate rsa` alone asks for the size, to which you answer `2048`.
- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.
- Explications : le cours, en français. · Explanations: the lesson, in French:
  [Configurer un routeur Cisco](https://sudo.servebeer.com/blog/reseaux/configuration-de-base-routeur/).

R1

```
enable
configure terminal
hostname R1
no ip domain-lookup
banner motd # Acces reserve aux personnes autorisees. #
security passwords min-length 10
enable secret mot_de_passe_enable
username admin secret mot_de_passe_admin
line console 0
login local
exec-timeout 5 0
logging synchronous
exit
interface GigabitEthernet0/0
description LAN des postes
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
ip domain-name lab.lan
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
line vty 0 4
login local
transport input ssh
exec-timeout 5 0
exit
login block-for 120 attempts 3 within 60
service password-encryption
end
copy running-config startup-config
```

Vérifier · Check

- sur R1 · on R1 : `show running-config`, `show ip interface brief`, `show ip ssh` ;
- sur PC1 (*Desktop* → *Command Prompt*) · on PC1 : `ssh -l admin 192.168.1.1` (accepté · accepted),
  `telnet 192.168.1.1` (refusé · refused).

---

GARIN Théophile
