# STP : écarter un commutateur pirate par BPDU guard · STP: shutting out a rogue switch with BPDU guard

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`03-bpdu-guard-rogue-switch.pka`](03-bpdu-guard-rogue-switch.pka)
- Corrigé · Solution file : [`03-bpdu-guard-rogue-switch-solution.pkt`](03-bpdu-guard-rogue-switch-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 2.5 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

Rien à configurer sur ROGUE, qui n'est pas censé être là. · Nothing to configure on ROGUE, which is not supposed to be
there.

## SW1

```
enable
configure terminal
spanning-tree portfast default
spanning-tree portfast bpduguard default
end
copy running-config startup-config
```

## SW2

SW2 affiche aussitôt · SW2 displays at once: `%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port FastEthernet0/10 with
BPDU Guard enabled. Disabling port.`

Le lien vers SW1, G0/1, est en trunk : PortFast par défaut, donc BPDU guard, ne s'y applique pas. En port d'accès, il
serait coupé lui aussi. · The link to SW1, G0/1, is a trunk: PortFast by default, and so BPDU guard, does not apply to
it. As an access port, it would be shut down too.

```
enable
configure terminal
spanning-tree portfast default
spanning-tree portfast bpduguard default
end
copy running-config startup-config
```

## Vérifier · Check

Sur SW2 · On SW2: `show interfaces FastEthernet0/10` (« err-disabled »)
Sur SW1 · On SW1: `show spanning-tree` (« This bridge is the root » ; au départ · at the start, priorité de la racine · root
priority 1, celle de · that of ROGUE)
Sur PC2 · On PC2: `ping 192.168.1.11` aboutit · succeeds, `ping 192.168.1.13` échoue · fails

---

GARIN Théophile
