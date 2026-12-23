# NAT : publier un serveur par NAT statique, PAT pour les postes · NAT: publishing a server with static NAT, PAT for the hosts

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`02-static-nat-and-pat.pka`](02-static-nat-and-pat.pka)
- Corrigé · Solution file : [`02-static-nat-and-pat-solution.pkt`](02-static-nat-and-pat-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 4.1 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

La traduction statique de SRV passe avant la règle PAT, même si la liste 1 couvre aussi son adresse. · SRV's static
translation takes precedence over the PAT rule, even though list 1 also covers its address.

```
enable
configure terminal
interface GigabitEthernet0/0
ip nat inside
exit
interface GigabitEthernet0/1
ip nat outside
exit
ip nat inside source static 192.168.1.10 203.0.113.10
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
end
copy running-config startup-config
```

## Vérifier · Check

Sur EXT (*Desktop* → *Command Prompt*) · On EXT: `ping 203.0.113.10` (SRV, par sa traduction statique · through its static
translation) ; *Desktop* → *Web Browser* : `http://203.0.113.10` ; sur PC1 · on PC1: `ping 198.51.100.20` ; sur R1 · on R1:
`show ip nat translations` (la traduction statique y figure en permanence · the static translation is always listed)

---

GARIN Théophile
