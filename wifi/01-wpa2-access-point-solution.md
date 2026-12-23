# Wi-Fi, niveau 1 (guidé) : protéger une borne par WPA2 · Wi-Fi, level 1 (guided): securing an access point with WPA2

**À lire après avoir cherché · Read after trying.**

- Activité · Activity : [`01-wpa2-access-point.pka`](01-wpa2-access-point.pka)
- Corrigé · Solution file : [`01-wpa2-access-point-solution.pkt`](01-wpa2-access-point-solution.pkt), la maquette configurée · the configured topology
- Niveau · Level : CCNA (200-301 v1.1) 5.9, 5.10 · guidé · guided

Les réglages à faire dans la fenêtre de chaque appareil, depuis la maquette de départ de l'activité. · The settings to make in
each device's window, from the activity's starting topology.

| Appareil · Device | Où · Where | SSID | Authentication | PSK Pass Phrase | Encryption Type |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AP1 | *Config* → *Port 1* | `BUREAU` | WPA2-PSK | `Reseau-Securise1` | AES |
| LAP1 | *Config* → *Wireless0* | `BUREAU` | WPA2-PSK | `Reseau-Securise1` | AES |
| LAP2 | *Config* → *Wireless0* | `BUREAU` | WPA2-PSK | `Reseau-Securise1` | AES |

LAP3 n'est pas à vous : ne rien y changer. · LAP3 is not yours: do not change anything on it.

## Vérifier · Check

Sur LAP1 et LAP2 · On LAP1 and LAP2 (*Desktop* → *Command Prompt*) : `ipconfig` (adresse · address 192.168.1.21+), `ping 192.168.1.5`
Sur LAP3 · On LAP3 : `ping 192.168.1.5` échoue · fails

Une adresse en 169.254 : le portable n'a pas rejoint la borne ; revoir le SSID et la clé, puis `ipconfig /renew`. · An address in
169.254: the laptop has not joined the access point; check the SSID and the key, then `ipconfig /renew`.

---

GARIN Théophile
