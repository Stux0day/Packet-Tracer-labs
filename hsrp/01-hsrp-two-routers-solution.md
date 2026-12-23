# HSRP : deux routeurs, une passerelle virtuelle · HSRP: two routers, one virtual gateway

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-hsrp-two-routers.pka`](01-hsrp-two-routers.pka)
- Corrigé · Solution file : [`01-hsrp-two-routers-solution.pkt`](01-hsrp-two-routers-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 3.3, CCNA (200-301 v1.1) 3.5 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

Priorité 110, au-dessus des 100 par défaut de R2 : R1 est le routeur actif ; `preempt` lui rend ce rôle dès son retour
après une panne. · Priority 110, above R2's default 100: R1 is the active router; `preempt` gives this role back to it
as soon as it returns after a failure.

```
enable
configure terminal
interface GigabitEthernet0/0
standby 1 ip 192.168.1.254
standby 1 priority 110
standby 1 preempt
exit
end
copy running-config startup-config
```

## R2

Même groupe, même adresse virtuelle ; R2 garde la priorité par défaut, 100, qui ne s'affiche pas dans la configuration :
il reste en attente (*Standby*), prêt à prendre le relais. · Same group, same virtual address; R2 keeps the default
priority, 100, which is not shown in the configuration: it stays on standby (*Standby*), ready to take over.

```
enable
configure terminal
interface GigabitEthernet0/0
standby 1 ip 192.168.1.254
exit
end
copy running-config startup-config
```

## Vérifier · Check

Sur R1 et R2 · On R1 and R2: `show standby brief` (R1 *Active*, R2 *Standby*, adresse virtuelle · virtual IP
192.168.1.254) ; sur PC1 (*Desktop* → *Command Prompt*) · on PC1: `ping 198.51.100.10`, `tracert 198.51.100.10`
(deuxième saut 10.0.13.2 : par R1 · second hop 10.0.13.2: through R1), `arp -a` (192.168.1.254 → 0000.0c07.ac01,
l'adresse MAC virtuelle · the virtual MAC address)

Bascule (facultatif) : sur R1, `shutdown` dans G0/0 et dans G0/1, comme si R1 tombait en panne. En une dizaine de
secondes, R2 devient *Active*, et R3, privé du lien vers R1, prend sa route flottante, par R2 : PC1 joint toujours SRV
(`tracert` : deuxième saut 10.0.23.2). Couper G0/0 seule ne suffit pas : R3 renverrait les réponses à R1, qui ne joint
plus le LAN. Puis `no shutdown` dans les deux interfaces : R1 redevient actif, grâce à `preempt`, une trentaine de
secondes plus tard (le temps que son port sur SW1 transmette de nouveau). · Failover (optional): on R1, `shutdown` in
G0/0 and in G0/1, as if R1 failed. Within about 10 seconds, R2 becomes *Active*, and R3, cut off from R1, uses its
floating route, through R2: PC1 still reaches SRV (`tracert`: second hop 10.0.23.2). Shutting G0/0 alone is not enough:
R3 would send the replies back to R1, which no longer reaches the LAN. Then `no shutdown` in both interfaces: R1 becomes
active again, thanks to `preempt`, about 30 seconds later (the time it takes for its port on SW1 to forward again).

---

GARIN Théophile
