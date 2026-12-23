# AAA : se connecter à un routeur par un serveur RADIUS · AAA: logging in to a router through a RADIUS server

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-radius-login-with-local-fallback.pka`](01-radius-login-with-local-fallback.pka)
- Corrigé · Solution file : [`01-radius-login-with-local-fallback-solution.pkt`](01-radius-login-with-local-fallback-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNP ENCOR (350-401 v1.2) 5.1 · guidé · guided

Les commandes à taper sur chaque appareil, depuis la maquette de départ de l'activité ; chaque bloc se colle tel quel dans
l'onglet *CLI* de l'appareil. · The commands to type on each device, from the activity's starting topology; each block
can be pasted as is into the device's *CLI* tab.

- `copy running-config startup-config` demande le nom du fichier de destination : Entrée. · `copy running-config
  startup-config` asks for the destination filename: press Enter.

## R1

`key` affiche un avertissement sur les mots de passe de type 0 (en clair) : sans conséquence ici. · `key` displays a
warning about type 0 (clear text) passwords: harmless here.

Packet Tracer affiche aussi, dans `show running-config`, un second bloc `radius server 192.168.1.250`, qu'il crée
lui-même. · In `show running-config`, Packet Tracer also shows a second block, `radius server 192.168.1.250`, which it
creates by itself.

```
enable
configure terminal
username backup secret cisco
aaa new-model
radius server SRV
address ipv4 192.168.1.250 auth-port 1645
key radius123
exit
aaa authentication login default group radius local
end
copy running-config startup-config
```

## Vérifier · Check

Sur ADMIN (*Desktop* → *Command Prompt*) · On ADMIN: `ssh -l admin 192.168.1.1`, mot de passe · password `packet`
(réponse en 10 s environ · answer within about 10 s).

Puis arrêter le serveur · Then stop the server: SRV, *Services* → *AAA* → *Service* : *Off*. Le compte `admin` est refusé,
`ssh -l backup 192.168.1.1` (mot de passe `cisco`) est accepté. Remettre *On*. · The `admin` account is refused,
`ssh -l backup 192.168.1.1` (password `cisco`) is accepted. Set it back to *On*.

Serveur arrêté, chaque réponse demande 40 s environ : R1 le relance avant de passer aux comptes locaux. · With the server
stopped, each answer takes about 40 s: R1 retries it before moving on to the local accounts.

---

GARIN Théophile
