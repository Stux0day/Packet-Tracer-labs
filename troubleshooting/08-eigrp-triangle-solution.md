# Dépannage : EIGRP, un triangle qui cache ses pannes · Troubleshooting: EIGRP, a triangle that hides its faults

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`08-eigrp-triangle.pka`](08-eigrp-triangle.pka)
- Corrigé · Solution file : [`08-eigrp-triangle-solution.pkt`](08-eigrp-triangle-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENARSI (300-410 v1.1) 1.9 · dépannage · troubleshooting

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

| Symptôme · Symptom | Cause |
| :--- | :--- |
| R1 n'a aucun voisin · R1 has no neighbor | R1 : système autonome 100, au lieu de 10 · autonomous system 100, instead of 10 |
| R1 et R2 ne se joignent pas sur leur lien · R1 and R2 do not reach each other on their link | R2 : 10.0.12.6/30, un autre sous-réseau que 10.0.12.1/30 · 10.0.12.6/30, another subnet than 10.0.12.1/30 |
| R2 et R3 se joignent, mais ne sont pas voisins · R2 and R3 reach each other, but are not neighbors | R3 : la clé MD5 est LABKEY1, au lieu de LABKEY · the MD5 key is LABKEY1, instead of LABKEY |
| 192.168.3.0/24 inconnu de R1 et R2 · 192.168.3.0/24 unknown to R1 and R2 | R3 : le réseau n'est pas annoncé · the network is not advertised |

## R1

```
enable
configure terminal
no router eigrp 100
router eigrp 10
network 192.168.1.0 0.0.0.255
network 10.0.12.0 0.0.0.3
network 10.0.13.0 0.0.0.3
no auto-summary
passive-interface GigabitEthernet0/0
exit
end
copy running-config startup-config
```

## R2

```
enable
configure terminal
interface GigabitEthernet0/1
ip address 10.0.12.2 255.255.255.252
exit
end
copy running-config startup-config
```

## R3

```
enable
configure terminal
key chain EIGRP-KEYS
key 1
key-string LABKEY
exit
exit
router eigrp 10
network 192.168.3.0 0.0.0.255
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur chaque routeur · On each router: `show ip eigrp neighbors` (deux voisins · two neighbors), `show ip route eigrp`
Sur PC1 · On PC1: `ping 192.168.2.10`, `ping 192.168.3.10`
La redondance · Redundancy: `shutdown` sur · on G0/1 de · of R1, PC1 joint toujours PC2 · PC1 still reaches PC2

---

GARIN Théophile
