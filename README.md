# Packet-Tracer-labs

[Français](#français) · [English](#english)

## Français

Maquettes et activités Cisco Packet Tracer de [slashroot.sh](https://sudo.servebeer.com/blog/reseaux/), par
GARIN Théophile.

Chaque activité (`.pka`) se suffit à elle-même : elle s'ouvre sur une fenêtre de consignes, en français et en anglais,
avec le tableau d'adressage. Son bouton *Check Results* évalue le travail : une ligne fausse ou absente s'affiche dans
l'onglet *Assessment Items*, avec un indice, et l'onglet *Connectivity Tests* donne le résultat des pings. Un ping peut
échouer au premier essai, le temps que les appareils découvrent les adresses MAC de leurs voisins : on relance alors la
vérification. Les articles du site, en français, en donnent les explications et les commandes.

Chaque exercice a aussi son corrigé, à ouvrir après avoir cherché : la maquette configurée (`…-solution.pkt`) et les
commandes à taper, appareil par appareil (`…-solution.md`).

Les activités (`.pka`) sont enregistrées avec Packet Tracer 9.2.0, et une version plus ancienne refuse de les ouvrir : prendre
**Packet Tracer 9.2.0** ou une version plus récente. Le niveau de chaque TP est rappelé en tête de ses consignes.

<!-- niveaux:fr -->
### Par niveau

Chaque TP porte une étiquette : la certification Cisco dont il couvre un sujet, suivie du numéro de ce sujet dans la liste officielle ([CCNA 200-301 v1.1](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301-CCNA-v1.1.pdf), [CCNP ENCOR 350-401 v1.2](https://learningcontent.cisco.com/documents/marketing/exam-topics/350-401-ENCORE-v1.2.pdf), [CCNP ENARSI 300-410 v1.1](https://learningnetwork.cisco.com/s/enarsi-exam-topics)). « Ancien » signale un protocole sorti des programmes actuels, mais encore en service : CCNA 200-125, CCNA Security 210-260, CCNA Collaboration 210-060. La forme suit : *guidé* (les commandes sont données), *défi* (seulement le résultat à obtenir), *dépannage* (un réseau en panne), *synthèse* (un réseau complet). Le classement est celui de l'auteur, il n'engage pas Cisco.

| Niveau | TP |
| :--- | :--- |
| **CCNA** (60) | acl [01](acl/01-standard-acl.pka), [02](acl/02-extended-acl.pka), [03](acl/03-named-acls-and-vty.pka), [04](acl/04-company-policy-challenge.pka) *défi* · basic-router-configuration [TP](basic-router-configuration/basic-router-configuration.pka) · dhcp [01](dhcp/01-dhcp-server-on-a-router.pka), [02](dhcp/02-dhcp-relay.pka), [03](dhcp/03-dhcp-for-two-vlans.pka), [04](dhcp/04-one-server-three-sites.pka) · dhcp-snooping [01](dhcp-snooping/01-rogue-dhcp-server.pka) · etherchannel [01](etherchannel/01-lacp-etherchannel-trunk.pka), [02](etherchannel/02-layer3-etherchannel.pka), [03](etherchannel/03-triangle-challenge.pka) *défi* · floating-static-route [01](floating-static-route/01-backup-link.pka) · ipv6 [01](ipv6/01-ipv6-router-two-lans.pka), [03](ipv6/03-static-and-floating-routes.pka) · nat [01](nat/01-pat-overload.pka), [02](nat/02-static-nat-and-pat.pka), [03](nat/03-dynamic-nat-pool.pka), [04](nat/04-port-forwarding-challenge.pka) *défi* · ntp-syslog [01](ntp-syslog/01-ntp-and-syslog.pka), [02](ntp-syslog/02-clock-hierarchy-challenge.pka) *défi* · ospf [01](ospf/01-single-area-ospf.pka), [02](ospf/02-ospf-default-route.pka), [07](ospf/07-ring-and-path-choice.pka) · port-security [01](port-security/01-port-security-sticky.pka), [02](port-security/02-hardened-access-switch-challenge.pka) *défi* · small-business [01](small-business/01-small-business-network.pka) *synthèse*, [02](small-business/02-ccna-practice-exam.pka) *synthèse* · static-routing [01](static-routing/01-two-routers.pka), [02](static-routing/02-three-routers-in-a-line.pka), [03](static-routing/03-two-sites-backup-link-internet.pka), [04](static-routing/04-four-router-ring-exercise.pka) *défi* · stp [01](stp/01-root-bridge-and-portfast.pka), [02](stp/02-rapid-pvst-load-sharing.pka), [03](stp/03-bpdu-guard-rogue-switch.pka), [04](stp/04-square-of-switches-challenge.pka) *défi* · subnetting [01](subnetting/01-four-equal-subnets.pka), [02](subnetting/02-vlsm.pka), [03](subnetting/03-address-plan-challenge.pka) *défi* · switch-management [01](switch-management/01-management-svi-and-ssh.pka), [02](switch-management/02-remote-access-challenge.pka) *défi* · tftp-backup [01](tftp-backup/01-backup-restore-upgrade.pka) · troubleshooting [01](troubleshooting/01-vlans-and-trunks.pka) *dépannage*, [02](troubleshooting/02-ospf.pka) *dépannage*, [03](troubleshooting/03-dhcp-acl-and-nat.pka) *dépannage*, [04](troubleshooting/04-stp-and-etherchannel.pka) *dépannage*, [06](troubleshooting/06-static-routing.pka) *dépannage*, [12](troubleshooting/12-ipv6-routing.pka) *dépannage*, [17](troubleshooting/17-vtp-and-switch-security.pka) *dépannage*, [18](troubleshooting/18-remote-management.pka) *dépannage*, [23](troubleshooting/23-wifi.pka) *dépannage* · vlans [01](vlans/01-vlans-on-one-switch.pka), [02](vlans/02-trunk-between-two-switches.pka), [03](vlans/03-inter-vlan-routing.pka), [04](vlans/04-layer3-switch-routing.pka), [05](vlans/05-three-layer-campus.pka), [06](vlans/06-three-switches-challenge.pka) *défi* · wifi [01](wifi/01-wpa2-access-point.pka), [02](wifi/02-staff-and-guest-networks.pka) |
| **CCNP ENCOR** (18) | aaa [01](aaa/01-radius-login-with-local-fallback.pka) · bgp [01](bgp/01-ebgp-three-as.pka), [03](bgp/03-ring-of-as-challenge.pka) *défi* · gre [01](gre/01-gre-tunnel.pka), [02](gre/02-hub-and-spoke-with-ospf.pka), [03](gre/03-tunnel-triangle-challenge.pka) *défi* · hsrp [01](hsrp/01-hsrp-two-routers.pka), [02](hsrp/02-load-sharing-and-tracking.pka), [03](hsrp/03-layer3-switches.pka) · ipsec-vpn [01](ipsec-vpn/01-site-to-site-vpn.pka), [02](ipsec-vpn/02-gre-over-ipsec-challenge.pka) *défi*, [03](ipsec-vpn/03-two-branches-challenge.pka) *défi* · ipv6 [02](ipv6/02-ospfv3-three-routers.pka) · ospf [03](ospf/03-multi-area-ospf.pka), [05](ospf/05-multi-area-challenge.pka) *défi* · small-business [03](small-business/03-redundant-campus.pka) *synthèse* · troubleshooting [15](troubleshooting/15-gre-hub-and-spoke.pka) *dépannage*, [16](troubleshooting/16-ipsec-vpn.pka) *dépannage* |
| **CCNP ENARSI** (20) | bgp [02](bgp/02-dual-homed-company.pka) · dhcpv6 [01](dhcpv6/01-stateless-and-stateful-dhcpv6.pka) · eigrp [01](eigrp/01-eigrp-triangle.pka), [02](eigrp/02-authentication-and-summary.pka), [03](eigrp/03-headquarters-challenge.pka) *défi*, [04](eigrp/04-unequal-paths.pka) · ipv6 [04](ipv6/04-ripng-and-eigrp.pka), [05](ipv6/05-ipv6-routing-challenge.pka) *défi* · ospf [04](ospf/04-ospf-authentication.pka), [06](ospf/06-virtual-link-and-stub-area.pka) · route-redistribution [01](route-redistribution/01-rip-and-ospf.pka), [02](route-redistribution/02-eigrp-ospf-and-static.pka), [03](route-redistribution/03-three-domains-challenge.pka) *défi* · small-business [04](small-business/04-merger-ccnp-practice.pka) *synthèse* · troubleshooting [05](troubleshooting/05-hsrp-and-eigrp.pka) *dépannage*, [08](troubleshooting/08-eigrp-triangle.pka) *dépannage*, [09](troubleshooting/09-multi-area-ospf.pka) *dépannage*, [10](troubleshooting/10-bgp.pka) *dépannage*, [11](troubleshooting/11-route-redistribution.pka) *dépannage*, [20](troubleshooting/20-dhcpv6.pka) *dépannage* |
| **Ancien CCNA** (10) | ppp [01](ppp/01-ppp-with-chap.pka), [02](ppp/02-star-pap-and-chap-challenge.pka) *défi* · pppoe [01](pppoe/01-pppoe-client.pka) · rip [01](rip/01-ripv2.pka), [02](rip/02-ring-and-internet-challenge.pka) *défi* · troubleshooting [07](troubleshooting/07-rip.pka) *dépannage*, [13](troubleshooting/13-ppp-and-chap.pka) *dépannage*, [14](troubleshooting/14-pppoe.pka) *dépannage* · vtp [01](vtp/01-vtp-server-and-clients.pka), [02](vtp/02-transparent-switch-challenge.pka) *défi* |
| **Ancien CCNA Security** (5) | asa-firewall [01](asa-firewall/01-inside-dmz-outside.pka) · troubleshooting [19](troubleshooting/19-zone-based-firewall.pka) *dépannage*, [22](troubleshooting/22-asa-firewall.pka) *dépannage* · zone-based-firewall [01](zone-based-firewall/01-zone-based-firewall.pka), [02](zone-based-firewall/02-three-zones-challenge.pka) *défi* |
| **Ancien CCNA Collaboration** (2) | ip-telephony [01](ip-telephony/01-voice-vlan-and-ip-phones.pka) · troubleshooting [21](troubleshooting/21-ip-telephony.pka) *dépannage* |
<!-- /niveaux:fr -->

### Routage statique

Cours : [Comprendre le routage statique](https://sudo.servebeer.com/blog/reseaux/routage-statique/). Des routeurs
Cisco 2911, reliés par des câbles croisés, en quatre schémas de difficulté croissante. Tout se fait en ligne de
commande : l'onglet *Config* des appareils est verrouillé ; les routeurs se configurent dans leur onglet *CLI*, et les
PC gardent leur invite de commandes pour tester.

| Fichier | Niveau | Schéma | Au départ | Vérifié par *Check Results* | Corrigé |
| :------ | :----- | :----- | :-------- | :-------------------------- | :------ |
| [`01-two-routers.pka`](static-routing/01-two-routers.pka) | **CCNA** 3.3 · guidé | 1 · deux routeurs | appareils câblés, PC adressés, routeurs vierges | noms, adresses d'interface et routes de R1 et R2 ; ping de PC1 vers PC2 | [`01-two-routers-solution.pkt`](static-routing/01-two-routers-solution.pkt) · [`01-two-routers-solution.md`](static-routing/01-two-routers-solution.md) |
| [`02-three-routers-in-a-line.pka`](static-routing/02-three-routers-in-a-line.pka) | **CCNA** 3.3 · guidé | 2 · trois routeurs en ligne | le schéma 1 terminé, R3 et PC3 branchés, PC3 adressé | route par défaut de R1, troisième interface et route de R2, configuration de R3 ; pings entre les trois PC | [`02-three-routers-in-a-line-solution.pkt`](static-routing/02-three-routers-in-a-line-solution.pkt) · [`02-three-routers-in-a-line-solution.md`](static-routing/02-three-routers-in-a-line-solution.md) |
| [`03-two-sites-backup-link-internet.pka`](static-routing/03-two-sites-backup-link-internet.pka) | **CCNA** 3.3 · guidé | 3 · deux sites, un lien de secours et Internet | appareils câblés, PC adressés, routeurs vierges | noms, adresses et routes des quatre routeurs, route résumée, route vers Null0 et routes flottantes comprises ; pings entre les PC et vers le FAI | [`03-two-sites-backup-link-internet-solution.pkt`](static-routing/03-two-sites-backup-link-internet-solution.pkt) · [`03-two-sites-backup-link-internet-solution.md`](static-routing/03-two-sites-backup-link-internet-solution.md) |
| [`04-four-router-ring-exercise.pka`](static-routing/04-four-router-ring-exercise.pka) | **CCNA** 3.3 · défi | 4 · exercice, quatre routeurs en anneau | maquette montée, interfaces configurées | les routes dont la solution est unique ; six pings, entre les PC et vers le FAI | [`04-four-router-ring-exercise-solution.pkt`](static-routing/04-four-router-ring-exercise-solution.pkt) · [`04-four-router-ring-exercise-solution.md`](static-routing/04-four-router-ring-exercise-solution.md) |

### Configuration de base d'un routeur

Cours : [Configurer un routeur Cisco](https://sudo.servebeer.com/blog/reseaux/configuration-de-base-routeur/). Niveau : **CCNA** 1.6, 4.8, 5.3 · guidé.

| Fichier | Contenu |
| :------ | :------ |
| [`basic-router-configuration.pka`](basic-router-configuration/basic-router-configuration.pka) | activité : appareils câblés, PC1 adressé, routeur vierge ; *Check Results* contrôle la configuration de R1 (nom, règles des mots de passe, console, interface, SSH et taille de sa clé, lignes VTY, enregistrement de la configuration), hors mots de passe, bannière et description, et lance un ping de PC1 vers R1 |
| [`basic-router-configuration-solution.pkt`](basic-router-configuration/basic-router-configuration-solution.pkt) | corrigé : R1 configuré, avec les mots de passe des exemples (`mot_de_passe_admin` pour le compte `admin`, `mot_de_passe_enable` pour `enable`), rappelés dans une note sur le schéma |
| [`basic-router-configuration-solution.md`](basic-router-configuration/basic-router-configuration-solution.md) | les commandes à taper, à lire après avoir cherché |

<!-- tp:vlans:fr -->
### VLAN

Six TP de difficulté croissante : séparer des postes en VLAN sur un commutateur, étendre les VLAN d'un commutateur à l'autre par un trunk, router entre les VLAN avec un routeur (« router-on-a-stick »), puis avec un commutateur de niveau 3 et ses SVI. Puis un réseau à trois couches (accès, distribution, cœur), et un défi : trois commutateurs et un routeur vierges. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-vlans-on-one-switch.pka`](vlans/01-vlans-on-one-switch.pka) | **CCNA** 2.1 · guidé | un commutateur vierge, quatre PC dans le même réseau | nom, VLAN 10 et 20 nommés, ports d'accès ; pings : réussis dans un VLAN, en échec d'un VLAN à l'autre | [`01-vlans-on-one-switch-solution.pkt`](vlans/01-vlans-on-one-switch-solution.pkt) · [`01-vlans-on-one-switch-solution.md`](vlans/01-vlans-on-one-switch-solution.md) |
| [`02-trunk-between-two-switches.pka`](vlans/02-trunk-between-two-switches.pka) | **CCNA** 2.1, 2.2 · guidé | deux commutateurs vierges, deux PC sur chacun | VLAN, ports d'accès et trunk (VLAN natif 99, VLAN autorisés) des deux commutateurs ; pings d'un commutateur à l'autre dans chaque VLAN | [`02-trunk-between-two-switches-solution.pkt`](vlans/02-trunk-between-two-switches-solution.pkt) · [`02-trunk-between-two-switches-solution.md`](vlans/02-trunk-between-two-switches-solution.md) |
| [`03-inter-vlan-routing.pka`](vlans/03-inter-vlan-routing.pka) | **CCNA** 2.1 · guidé | VLAN en place sur le commutateur, routeur vierge | trunk du commutateur, sous-interfaces 802.1Q du routeur ; ping d'un VLAN à l'autre | [`03-inter-vlan-routing-solution.pkt`](vlans/03-inter-vlan-routing-solution.pkt) · [`03-inter-vlan-routing-solution.md`](vlans/03-inter-vlan-routing-solution.md) |
| [`04-layer3-switch-routing.pka`](vlans/04-layer3-switch-routing.pka) | **CCNA** 2.1 · guidé | un commutateur de niveau 3, VLAN en place, sans routage | `ip routing`, une SVI adressée par VLAN ; pings entre les trois VLAN | [`04-layer3-switch-routing-solution.pkt`](vlans/04-layer3-switch-routing-solution.pkt) · [`04-layer3-switch-routing-solution.md`](vlans/04-layer3-switch-routing-solution.md) |
| [`05-three-layer-campus.pka`](vlans/05-three-layer-campus.pka) | **CCNA** 1.2, 2.1, 3.4 · guidé | accès et cœur configurés, commutateur de distribution vierge | les VLAN, les trunks, les interfaces de VLAN, le port routé et OSPF de DSW1 ; quatre pings : dans un VLAN, d'un VLAN à l'autre, et vers le serveur | [`05-three-layer-campus-solution.pkt`](vlans/05-three-layer-campus-solution.pkt) · [`05-three-layer-campus-solution.md`](vlans/05-three-layer-campus-solution.md) |
| [`06-three-switches-challenge.pka`](vlans/06-three-switches-challenge.pka) | **CCNA** 2.1, 2.2 · défi | niveau défi : trois commutateurs et un routeur vierges, câblés ; quatre PC adressés | les VLAN et les trunks des trois commutateurs, les ports des PC et les sous-interfaces de R1 ; trois pings : dans chaque VLAN, puis d'un VLAN à l'autre | [`06-three-switches-challenge-solution.pkt`](vlans/06-three-switches-challenge-solution.pkt) · [`06-three-switches-challenge-solution.md`](vlans/06-three-switches-challenge-solution.md) |
<!-- /tp:vlans:fr -->

<!-- tp:ospf:fr -->
### OSPF

Sept TP : faire apprendre ses routes à un réseau de trois routeurs par OSPF, dans une seule zone, annoncer par OSPF la route par défaut d'un routeur de sortie vers Internet, découper le réseau en deux zones reliées par un routeur de bordure, puis écarter, par une authentification MD5, un routeur intrus qui détourne le trafic ; un défi : zones, résumé et choix du chemin, à partir d'un cahier des charges ; enfin, rattacher une zone isolée par un lien virtuel et n'y laisser qu'une route. Un autre schéma, enfin : quatre routeurs en anneau, où l'on choisit le chemin par le coût des liens. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-single-area-ospf.pka`](ospf/01-single-area-ospf.pka) | **CCNA** 3.4 · guidé | trois routeurs en ligne, interfaces adressées, sans routage | ID de routeur, commandes `network` (masque générique, zone 0), interfaces passives ; pings entre les trois LAN | [`01-single-area-ospf-solution.pkt`](ospf/01-single-area-ospf-solution.pkt) · [`01-single-area-ospf-solution.md`](ospf/01-single-area-ospf-solution.md) |
| [`02-ospf-default-route.pka`](ospf/02-ospf-default-route.pka) | **CCNA** 3.3, 3.4 · guidé | deux routeurs d'entreprise et un routeur de fournisseur d'accès, interfaces adressées | OSPF sur les deux routeurs, route statique par défaut, `default-information originate` ; pings entre les LAN et vers le serveur | [`02-ospf-default-route-solution.pkt`](ospf/02-ospf-default-route-solution.pkt) · [`02-ospf-default-route-solution.md`](ospf/02-ospf-default-route-solution.md) |
| [`03-multi-area-ospf.pka`](ospf/03-multi-area-ospf.pka) | **CCNP ENCOR** 3.2 · guidé | les trois routeurs du TP 1, interfaces adressées, sans routage | ID de routeur, commandes `network` en zone 1 ou 0, interfaces passives ; pings entre les zones | [`03-multi-area-ospf-solution.pkt`](ospf/03-multi-area-ospf-solution.pkt) · [`03-multi-area-ospf-solution.md`](ospf/03-multi-area-ospf-solution.md) |
| [`04-ospf-authentication.pka`](ospf/04-ospf-authentication.pka) | **CCNP ENARSI** 1.10 · guidé | trois routeurs voisins OSPF sur un même commutateur, et un quatrième, intrus, qui détourne le trafic d'un serveur par une fausse route | clé MD5 et authentification sur l'interface des trois routeurs légitimes ; pings vers le serveur, impossibles tant que l'intrus est accepté | [`04-ospf-authentication-solution.pkt`](ospf/04-ospf-authentication-solution.pkt) · [`04-ospf-authentication-solution.md`](ospf/04-ospf-authentication-solution.md) |
| [`05-multi-area-challenge.pka`](ospf/05-multi-area-challenge.pka) | **CCNP ENCOR** 3.2 · défi | niveau défi : trois routeurs en triangle, adresses en place, sans routage | trois zones, résumé de zone, débit de référence, coût d'un lien et interfaces passives ; pings entre les PC, par le chemin voulu | [`05-multi-area-challenge-solution.pkt`](ospf/05-multi-area-challenge-solution.pkt) · [`05-multi-area-challenge-solution.md`](ospf/05-multi-area-challenge-solution.md) |
| [`06-virtual-link-and-stub-area.pka`](ospf/06-virtual-link-and-stub-area.pka) | **CCNP ENARSI** 1.10 · guidé | niveau avancé : quatre routeurs OSPF, trois zones et un partenaire ; la dernière zone ne touche pas la zone 0 et n'a aucune route | lien virtuel des deux côtés, zone totalement stub ; pings vers la zone isolée et de celle-ci vers le partenaire | [`06-virtual-link-and-stub-area-solution.pkt`](ospf/06-virtual-link-and-stub-area-solution.pkt) · [`06-virtual-link-and-stub-area-solution.md`](ospf/06-virtual-link-and-stub-area-solution.md) |
| [`07-ring-and-path-choice.pka`](ospf/07-ring-and-path-choice.pka) | **CCNA** 3.2, 3.4 · guidé | quatre routeurs en anneau, interfaces adressées, sans routage | OSPF sur les quatre routeurs, les liens point à point et le coût du lien lent ; trois pings, entre des PC opposés et voisins | [`07-ring-and-path-choice-solution.pkt`](ospf/07-ring-and-path-choice-solution.pkt) · [`07-ring-and-path-choice-solution.md`](ospf/07-ring-and-path-choice-solution.md) |
<!-- /tp:ospf:fr -->

<!-- tp:dhcp:fr -->
### DHCP

Quatre TP : faire d'un routeur le serveur DHCP de son réseau local, faire relayer les demandes DHCP par un routeur vers un serveur situé dans un autre réseau, puis servir deux VLAN depuis un même routeur, avec un pool par VLAN. Le dernier met le serveur au centre d'une étoile : un routeur pour trois sites. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-dhcp-server-on-a-router.pka`](dhcp/01-dhcp-server-on-a-router.pka) | **CCNA** 4.3 · guidé | un routeur adressé, deux PC réglés en DHCP, un serveur | adresses exclues, pool (réseau, passerelle, serveur DNS) ; pings des PC, adressés par DHCP, vers le serveur | [`01-dhcp-server-on-a-router-solution.pkt`](dhcp/01-dhcp-server-on-a-router-solution.pkt) · [`01-dhcp-server-on-a-router-solution.md`](dhcp/01-dhcp-server-on-a-router-solution.md) |
| [`02-dhcp-relay.pka`](dhcp/02-dhcp-relay.pka) | **CCNA** 4.6 · guidé | deux routeurs adressés et routés, deux PC réglés en DHCP derrière R1 | pool sur R2, `ip helper-address` sur R1 ; pings des PC, adressés par le relais, vers le serveur | [`02-dhcp-relay-solution.pkt`](dhcp/02-dhcp-relay-solution.pkt) · [`02-dhcp-relay-solution.md`](dhcp/02-dhcp-relay-solution.md) |
| [`03-dhcp-for-two-vlans.pka`](dhcp/03-dhcp-for-two-vlans.pka) | **CCNA** 2.1, 4.3 · guidé | deux VLAN routés par un seul routeur (« router-on-a-stick »), quatre PC réglés en DHCP, deux par VLAN | adresses exclues et pool (réseau, passerelle, serveur DNS) de chaque VLAN ; pings des PC, adressés par DHCP, d'un VLAN à l'autre et dans un VLAN | [`03-dhcp-for-two-vlans-solution.pkt`](dhcp/03-dhcp-for-two-vlans-solution.pkt) · [`03-dhcp-for-two-vlans-solution.md`](dhcp/03-dhcp-for-two-vlans-solution.md) |
| [`04-one-server-three-sites.pka`](dhcp/04-one-server-three-sites.pka) | **CCNA** 4.3, 4.6 · guidé | trois routeurs en étoile, adressés et routés ; quatre PC réglés en DHCP sur deux sites distants | les adresses exclues, les deux pools de R1 et le relais des deux sites ; quatre pings, de chaque PC vers le serveur | [`04-one-server-three-sites-solution.pkt`](dhcp/04-one-server-three-sites-solution.pkt) · [`04-one-server-three-sites-solution.md`](dhcp/04-one-server-three-sites-solution.md) |
<!-- /tp:dhcp:fr -->

<!-- tp:nat:fr -->
### NAT

Quatre TP de traduction d'adresses sur un routeur de sortie vers Internet : tout un LAN derrière une seule adresse publique (PAT) ; un serveur publié à une adresse publique fixe (NAT statique), à côté du PAT pour les autres postes ; des postes qui empruntent chacun une adresse d'un pool d'adresses publiques (NAT dynamique). Enfin, un défi : deux serveurs web et tout un réseau derrière une seule adresse, par redirection de ports. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-pat-overload.pka`](nat/01-pat-overload.pka) | **CCNA** 4.1, CCNP ENCOR 3.3 · guidé | un routeur d'entreprise et un routeur de fournisseur d'accès, interfaces adressées, route par défaut | liste d'accès, `ip nat inside` / `outside`, règle `overload` ; pings du LAN vers Internet (réussis) et d'Internet vers le LAN (en échec) | [`01-pat-overload-solution.pkt`](nat/01-pat-overload-solution.pkt) · [`01-pat-overload-solution.md`](nat/01-pat-overload-solution.md) |
| [`02-static-nat-and-pat.pka`](nat/02-static-nat-and-pat.pka) | **CCNA** 4.1 · guidé | un serveur web et un poste en adresses privées, un client sur Internet ; interfaces adressées | traduction statique du serveur, PAT pour le LAN ; pings vers Internet (réussis) et vers une adresse privée (en échec) | [`02-static-nat-and-pat-solution.pkt`](nat/02-static-nat-and-pat-solution.pkt) · [`02-static-nat-and-pat-solution.md`](nat/02-static-nat-and-pat-solution.md) |
| [`03-dynamic-nat-pool.pka`](nat/03-dynamic-nat-pool.pka) | **CCNA** 4.1 · guidé | la maquette du premier TP ; le fournisseur d'accès achemine vers R1 un bloc public de 16 adresses (/28) | pool d'adresses publiques (`ip nat pool`), liste d'accès, `ip nat inside` / `outside`, règle `pool` ; pings du LAN vers Internet (réussis) et d'Internet vers le LAN (en échec) | [`03-dynamic-nat-pool-solution.pkt`](nat/03-dynamic-nat-pool-solution.pkt) · [`03-dynamic-nat-pool-solution.md`](nat/03-dynamic-nat-pool-solution.md) |
| [`04-port-forwarding-challenge.pka`](nat/04-port-forwarding-challenge.pka) | **CCNA** 4.1, CCNP ENCOR 3.3 · défi | niveau défi : un LAN, deux serveurs web et une seule adresse publique ; interfaces et routes en place | les côtés du NAT, la liste, le PAT et les trois redirections de ports ; trois pings : de PC1 et de WEB2 vers CLIENT, qui doivent réussir, et de CLIENT vers l'adresse privée de PC1, qui doit échouer | [`04-port-forwarding-challenge-solution.pkt`](nat/04-port-forwarding-challenge-solution.pkt) · [`04-port-forwarding-challenge-solution.md`](nat/04-port-forwarding-challenge-solution.md) |
<!-- /tp:nat:fr -->

<!-- tp:acl:fr -->
### ACL

Quatre TP de listes de contrôle d'accès sur un routeur qui relie administrateurs, invités et serveurs : une liste standard, qui filtre sur la source, placée près de la destination ; une liste étendue, qui filtre sur le protocole, la source, la destination et le port, placée près de la source ; enfin des listes nommées, dont l'une réserve aux administrateurs l'accès à distance au routeur. Enfin, un défi : traduire la politique d'une entreprise en trois listes, sur deux routeurs. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-standard-acl.pka`](acl/01-standard-acl.pka) | **CCNA** 5.6 · guidé | un routeur, trois réseaux adressés (administrateurs, invités, serveurs) | liste standard 10 (refus, puis `permit any`), appliquée en sortie vers les serveurs ; pings autorisés et refusés | [`01-standard-acl-solution.pkt`](acl/01-standard-acl-solution.pkt) · [`01-standard-acl-solution.md`](acl/01-standard-acl-solution.md) |
| [`02-extended-acl.pka`](acl/02-extended-acl.pka) | **CCNA** 5.6 · guidé | la même maquette, deux serveurs sur le réseau des serveurs | liste étendue 100 (web et ping vers un serveur, refus du reste du réseau, `permit ip any any`), en entrée côté invités ; pings autorisés et refusés | [`02-extended-acl-solution.pkt`](acl/02-extended-acl-solution.pkt) · [`02-extended-acl-solution.md`](acl/02-extended-acl-solution.md) |
| [`03-named-acls-and-vty.pka`](acl/03-named-acls-and-vty.pka) | **CCNA** 5.6 · guidé | la même maquette ; Telnet déjà ouvert sur R1 (mot de passe des lignes vty, `enable secret`) | liste étendue nommée GUEST-FILTER (refus vers un serveur, `permit ip any any`), en entrée côté invités ; liste standard nommée VTY-ADMIN sur les lignes vty (`access-class`) ; pings autorisés et refusés | [`03-named-acls-and-vty-solution.pkt`](acl/03-named-acls-and-vty-solution.pkt) · [`03-named-acls-and-vty-solution.md`](acl/03-named-acls-and-vty-solution.md) |
| [`04-company-policy-challenge.pka`](acl/04-company-policy-challenge.pka) | **CCNA** 5.6 · défi | niveau défi : administrateurs, invités, deux serveurs et Internet, derrière deux routeurs ; tout est ouvert | les trois listes, leurs lignes et leur emplacement ; six pings : trois autorisés, trois refusés (dont GUEST vers WEB, ouvert en http seulement) | [`04-company-policy-challenge-solution.pkt`](acl/04-company-policy-challenge-solution.pkt) · [`04-company-policy-challenge-solution.md`](acl/04-company-policy-challenge-solution.md) |
<!-- /tp:acl:fr -->

<!-- tp:rip:fr -->
### RIP

Deux TP : faire apprendre ses routes à un réseau de trois routeurs par RIP version 2, le plus simple des protocoles de routage à vecteur de distance. Puis un défi : un anneau et une sortie vers Internet. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-ripv2.pka`](rip/01-ripv2.pka) | **Ancien CCNA** · guidé | trois routeurs en ligne, interfaces adressées, sans routage | `version 2`, `no auto-summary`, commandes `network` par réseau de classe, interfaces passives ; pings entre les trois LAN | [`01-ripv2-solution.pkt`](rip/01-ripv2-solution.pkt) · [`01-ripv2-solution.md`](rip/01-ripv2-solution.md) |
| [`02-ring-and-internet-challenge.pka`](rip/02-ring-and-internet-challenge.pka) | **Ancien CCNA** · défi | niveau défi : trois routeurs en anneau et un fournisseur d'accès, adresses en place, sans routage | RIP sur les trois routeurs, les interfaces passives et la route par défaut annoncée ; trois pings, entre les PC et vers le serveur web | [`02-ring-and-internet-challenge-solution.pkt`](rip/02-ring-and-internet-challenge-solution.pkt) · [`02-ring-and-internet-challenge-solution.md`](rip/02-ring-and-internet-challenge-solution.md) |
<!-- /tp:rip:fr -->

<!-- tp:eigrp:fr -->
### EIGRP

Quatre TP : faire apprendre ses routes par EIGRP à trois routeurs reliés en triangle, où chaque réseau est joignable par deux chemins ; puis authentifier les voisins par MD5 et résumer quatre routes en une. Puis un défi : un siège, deux agences, un résumé et une route par défaut redistribuée. Enfin, un losange, pour se servir de deux chemins inégaux à la fois. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-eigrp-triangle.pka`](eigrp/01-eigrp-triangle.pka) | **CCNP ENARSI** 1.9 · guidé | trois routeurs en triangle, interfaces adressées, sans routage | système autonome 10, ID de routeur, commandes `network` avec masque générique, interfaces passives ; pings entre les trois LAN | [`01-eigrp-triangle-solution.pkt`](eigrp/01-eigrp-triangle-solution.pkt) · [`01-eigrp-triangle-solution.md`](eigrp/01-eigrp-triangle-solution.md) |
| [`02-authentication-and-summary.pka`](eigrp/02-authentication-and-summary.pka) | **CCNP ENARSI** 1.5, 1.9 · guidé | trois routeurs en ligne, EIGRP en place : aucune authentification, et quatre routes là où une suffirait | trousseau de clés et authentification MD5 des deux côtés d'un lien, route résumée en /22 ; pings d'un bout à l'autre | [`02-authentication-and-summary-solution.pkt`](eigrp/02-authentication-and-summary-solution.pkt) · [`02-authentication-and-summary-solution.md`](eigrp/02-authentication-and-summary-solution.md) |
| [`03-headquarters-challenge.pka`](eigrp/03-headquarters-challenge.pka) | **CCNP ENARSI** 1.4, 1.5, 1.9 · défi | niveau défi : un siège, deux agences et un fournisseur d'accès, adresses en place, sans routage | EIGRP sur les trois routeurs, le résumé de R3 et la route par défaut redistribuée ; trois pings, entre les agences et vers Internet | [`03-headquarters-challenge-solution.pkt`](eigrp/03-headquarters-challenge-solution.pkt) · [`03-headquarters-challenge-solution.md`](eigrp/03-headquarters-challenge-solution.md) |
| [`04-unequal-paths.pka`](eigrp/04-unequal-paths.pka) | **CCNP ENARSI** 1.9, CCNP ENCOR 3.2 · guidé | quatre routeurs en losange, interfaces adressées, sans routage | EIGRP sur les quatre routeurs, le débit déclaré du lien lent et la variance de R1 ; deux pings entre PC1 et PC4, dans les deux sens | [`04-unequal-paths-solution.pkt`](eigrp/04-unequal-paths-solution.pkt) · [`04-unequal-paths-solution.md`](eigrp/04-unequal-paths-solution.md) |
<!-- /tp:eigrp:fr -->

<!-- tp:hsrp:fr -->
### HSRP

Trois TP de redondance du premier saut : avec HSRP, deux routeurs partagent l'adresse de passerelle des PC, l'un actif, l'autre en attente, prêt à prendre le relais ; puis les deux travaillent à la fois, avec deux groupes, et chacun cède sa place si sa sortie tombe. Enfin, la même redondance sur deux commutateurs de niveau 3, HSRP et STP réglés d'accord. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-hsrp-two-routers.pka`](hsrp/01-hsrp-two-routers.pka) | **CCNP ENCOR** 3.3, CCNA 3.5 · guidé | deux routeurs sur le LAN, un troisième vers un serveur ; interfaces adressées, routes statiques, passerelle des PC pas encore attribuée | groupe HSRP 1 : adresse virtuelle sur R1 et R2, priorité 110 et `preempt` sur R1 ; pings des PC vers le serveur | [`01-hsrp-two-routers-solution.pkt`](hsrp/01-hsrp-two-routers-solution.pkt) · [`01-hsrp-two-routers-solution.md`](hsrp/01-hsrp-two-routers-solution.md) |
| [`02-load-sharing-and-tracking.pka`](hsrp/02-load-sharing-and-tracking.pka) | **CCNP ENCOR** 3.3 · guidé | deux routeurs vers un serveur, routage OSPF en place ; les passerelles virtuelles des PC restent à créer | deux groupes HSRP croisés, priorités, préemption et suivi de l'interface de sortie ; pings des deux PC vers le serveur | [`02-load-sharing-and-tracking-solution.pkt`](hsrp/02-load-sharing-and-tracking-solution.pkt) · [`02-load-sharing-and-tracking-solution.md`](hsrp/02-load-sharing-and-tracking-solution.md) |
| [`03-layer3-switches.pka`](hsrp/03-layer3-switches.pka) | **CCNP ENCOR** 1.1, 3.1, 3.3 · guidé | deux commutateurs de niveau 3 redondants, VLAN, trunks et OSPF en place ; les passerelles virtuelles des PC restent à créer | les deux groupes HSRP et les priorités STP des deux commutateurs ; trois pings, des PC vers le serveur et entre eux | [`03-layer3-switches-solution.pkt`](hsrp/03-layer3-switches-solution.pkt) · [`03-layer3-switches-solution.md`](hsrp/03-layer3-switches-solution.md) |
<!-- /tp:hsrp:fr -->

<!-- tp:etherchannel:fr -->
### EtherChannel

Trois TP : regrouper par LACP les deux câbles qui relient deux commutateurs en un seul lien logique, configuré en trunk, que STP ne bloque plus et qui a la bande passante des deux ; puis, entre deux commutateurs de niveau 3, faire de ce lien un lien routé, qui porte une adresse IP. Enfin, un défi : un triangle de liens doublés, formés par LACP, par PAgP et sans négociation. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-lacp-etherchannel-trunk.pka`](etherchannel/01-lacp-etherchannel-trunk.pka) | **CCNA** 2.4 · guidé | deux commutateurs reliés par deux câbles, VLAN 10 et 20 et ports d'accès en place, liens entre commutateurs non configurés | groupe 1 en LACP (`channel-group 1 mode active`) sur les deux liens, trunk sur `Port-channel1`, des deux côtés ; pings d'un commutateur à l'autre dans chaque VLAN | [`01-lacp-etherchannel-trunk-solution.pkt`](etherchannel/01-lacp-etherchannel-trunk-solution.pkt) · [`01-lacp-etherchannel-trunk-solution.md`](etherchannel/01-lacp-etherchannel-trunk-solution.md) |
| [`02-layer3-etherchannel.pka`](etherchannel/02-layer3-etherchannel.pka) | **CCNA** 2.4 · guidé | deux commutateurs de niveau 3 (3560) reliés par deux câbles, un VLAN et sa passerelle sur chacun, aucun routage entre eux | ports routés (`no switchport`) réunis en LACP, adresse IP de `Port-channel1` et route statique, des deux côtés ; pings d'un réseau à l'autre, dans les deux sens | [`02-layer3-etherchannel-solution.pkt`](etherchannel/02-layer3-etherchannel-solution.pkt) · [`02-layer3-etherchannel-solution.md`](etherchannel/02-layer3-etherchannel-solution.md) |
| [`03-triangle-challenge.pka`](etherchannel/03-triangle-challenge.pka) | **CCNA** 2.4, CCNP ENCOR 3.1 · défi | niveau défi : trois commutateurs en triangle, deux câbles par lien, VLAN et ports des PC en place | le groupe et le mode de chaque port, et les trois Port-channel en trunk ; deux pings, un par VLAN | [`03-triangle-challenge-solution.pkt`](etherchannel/03-triangle-challenge-solution.pkt) · [`03-triangle-challenge-solution.md`](etherchannel/03-triangle-challenge-solution.md) |
<!-- /tp:etherchannel:fr -->

<!-- tp:stp:fr -->
### STP

Quatre TP. Sur trois commutateurs reliés en triangle : choisir le pont racine du spanning tree et sa racine de secours plutôt que de laisser décider les adresses MAC, et protéger les ports des postes par PortFast et BPDU guard ; puis, en Rapid PVST+, qui converge en quelques secondes, donner à chaque VLAN son propre pont racine, pour que tous les liens servent. Enfin, un commutateur branché sans autorisation est devenu le pont racine : BPDU guard, activé sur tous les ports d'accès, l'écarte. Et un défi, sur quatre commutateurs en carré. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-root-bridge-and-portfast.pka`](stp/01-root-bridge-and-portfast.pka) | **CCNA** 2.5 · guidé | trois commutateurs nommés, en triangle, un PC sur chacun des deux commutateurs d'accès ; priorités STP par défaut, racine au hasard | priorités du VLAN 1 (racine 4096, secours 8192), `spanning-tree portfast` et `bpduguard enable` sur les ports des PC ; ping entre les PC | [`01-root-bridge-and-portfast-solution.pkt`](stp/01-root-bridge-and-portfast-solution.pkt) · [`01-root-bridge-and-portfast-solution.md`](stp/01-root-bridge-and-portfast-solution.md) |
| [`02-rapid-pvst-load-sharing.pka`](stp/02-rapid-pvst-load-sharing.pka) | **CCNA** 2.5 · guidé | trois commutateurs en triangle, déjà en Rapid PVST+, VLAN 10 et 20, trunks entre les commutateurs, deux PC par VLAN ; priorités par défaut, une même racine, au hasard, pour tous les VLAN | priorités du VLAN 10 (racine SW1 4096, secours SW2 8192) et du VLAN 20 (racine SW2 4096, secours SW1 8192) ; un ping dans chaque VLAN | [`02-rapid-pvst-load-sharing-solution.pkt`](stp/02-rapid-pvst-load-sharing-solution.pkt) · [`02-rapid-pvst-load-sharing-solution.md`](stp/02-rapid-pvst-load-sharing-solution.md) |
| [`03-bpdu-guard-rogue-switch.pka`](stp/03-bpdu-guard-rogue-switch.pka) | **CCNA** 2.5 · guidé | deux commutateurs configurés, reliés par un trunk, et un troisième, pirate, branché sur un port d'accès : sa priorité 0 en a fait le pont racine | `spanning-tree portfast default` et `portfast bpduguard default` sur les deux commutateurs ; ping entre les PC autorisés, et ping en échec vers le poste branché derrière le pirate | [`03-bpdu-guard-rogue-switch-solution.pkt`](stp/03-bpdu-guard-rogue-switch-solution.pkt) · [`03-bpdu-guard-rogue-switch-solution.md`](stp/03-bpdu-guard-rogue-switch-solution.md) |
| [`04-square-of-switches-challenge.pka`](stp/04-square-of-switches-challenge.pka) | **CCNA** 2.5, CCNP ENCOR 3.1 · défi | niveau défi : quatre commutateurs en carré, VLAN et trunks en place, STP livré à lui-même | les priorités de STP et la protection des ports des PC ; deux pings, un par VLAN | [`04-square-of-switches-challenge-solution.pkt`](stp/04-square-of-switches-challenge-solution.pkt) · [`04-square-of-switches-challenge-solution.md`](stp/04-square-of-switches-challenge-solution.md) |
<!-- /tp:stp:fr -->

<!-- tp:port-security:fr -->
### Sécurité des ports

Deux TP : protéger les ports d'utilisateurs d'un commutateur par la sécurité des ports, qui n'y admet plus que deux adresses MAC, retenues dans la configuration (sticky), et rejette en les signalant les trames des adresses en trop (restrict). Puis un défi : durcir un commutateur d'accès tout entier (ports, PortFast et BPDU guard, DHCP snooping, ports libres fermés). Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-port-security-sticky.pka`](port-security/01-port-security-sticky.pka) | **CCNA** 5.7 · guidé | un commutateur, deux PC et un serveur dans un même réseau, adressés ; ports du commutateur laissés par défaut | sur les ports des deux PC : `switchport mode access`, `switchport port-security`, `maximum 2`, `mac-address sticky`, `violation restrict` ; pings vers le serveur | [`01-port-security-sticky-solution.pkt`](port-security/01-port-security-sticky-solution.pkt) · [`01-port-security-sticky-solution.md`](port-security/01-port-security-sticky-solution.md) |
| [`02-hardened-access-switch-challenge.pka`](port-security/02-hardened-access-switch-challenge.pka) | **CCNA** 2.5, 5.7 · défi | niveau défi : un commutateur vierge, deux PC en DHCP, un routeur qui sert les adresses | les VLAN, la sécurité des ports, PortFast et BPDU guard, DHCP snooping, et trois des ports libres ; deux pings, des PC vers R1 | [`02-hardened-access-switch-challenge-solution.pkt`](port-security/02-hardened-access-switch-challenge-solution.pkt) · [`02-hardened-access-switch-challenge-solution.md`](port-security/02-hardened-access-switch-challenge-solution.md) |
<!-- /tp:port-security:fr -->

<!-- tp:ipv6:fr -->
### IPv6

Cinq TP en IPv6 seulement : adresser un routeur (adresses globales et link-local) et activer le routage IPv6 entre deux LAN, faire apprendre leurs routes à trois routeurs par OSPFv3, écrire des routes statiques et de secours, configurer RIPng et EIGRP pour IPv6, puis, en défi, les faire communiquer avec une sortie vers Internet. Packet Tracer ne sachant pas évaluer un ping IPv6 dans une activité, Check Results n'y vérifie que la configuration ; les consignes font tester les pings à la main. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-ipv6-router-two-lans.pka`](ipv6/01-ipv6-router-two-lans.pka) | **CCNA** 1.8, 1.9 · guidé | un routeur vierge, deux PC adressés en IPv6 seulement | `ipv6 unicast-routing`, adresses globales et link-local, interfaces allumées ; pas de ping (Packet Tracer n'évalue pas l'IPv6) : à tester à la main | [`01-ipv6-router-two-lans-solution.pkt`](ipv6/01-ipv6-router-two-lans-solution.pkt) · [`01-ipv6-router-two-lans-solution.md`](ipv6/01-ipv6-router-two-lans-solution.md) |
| [`02-ospfv3-three-routers.pka`](ipv6/02-ospfv3-three-routers.pka) | **CCNP ENCOR** 3.2 · guidé | trois routeurs en ligne, adressés en IPv6, sans routage dynamique | processus OSPFv3 et ID de routeur, interfaces passives, `ipv6 ospf 1 area 0` sur chaque interface ; pas de ping (Packet Tracer n'évalue pas l'IPv6) : à tester à la main | [`02-ospfv3-three-routers-solution.pkt`](ipv6/02-ospfv3-three-routers-solution.pkt) · [`02-ospfv3-three-routers-solution.md`](ipv6/02-ospfv3-three-routers-solution.md) |
| [`03-static-and-floating-routes.pka`](ipv6/03-static-and-floating-routes.pka) | **CCNA** 3.3 · guidé | une agence reliée au siège par deux liens, le siège à Internet, tout adressé en IPv6, sans aucune route | routes par défaut et vers un réseau, prochain saut link-local ou global, routes de secours ; pings à tester à la main | [`03-static-and-floating-routes-solution.pkt`](ipv6/03-static-and-floating-routes-solution.pkt) · [`03-static-and-floating-routes-solution.md`](ipv6/03-static-and-floating-routes-solution.md) |
| [`04-ripng-and-eigrp.pka`](ipv6/04-ripng-and-eigrp.pka) | **CCNP ENARSI** 1.9 · guidé | trois routeurs en ligne et trois PC, adressés en IPv6, sans routage dynamique | RIPng sur les interfaces d'un côté, EIGRP pour IPv6 de l'autre (ID, `no shutdown`, interface passive) ; pings à tester à la main | [`04-ripng-and-eigrp-solution.pkt`](ipv6/04-ripng-and-eigrp-solution.pkt) · [`04-ripng-and-eigrp-solution.md`](ipv6/04-ripng-and-eigrp-solution.md) |
| [`05-ipv6-routing-challenge.pka`](ipv6/05-ipv6-routing-challenge.pka) | **CCNP ENARSI** 1.4, 1.9 · défi | niveau défi : un réseau RIPng en service, un routeur du milieu et une sortie vers Internet qui n'ont que leurs adresses IPv6 | RIPng, EIGRP pour IPv6, redistribution dans les deux sens, route par défaut annoncée ; pings à tester à la main | [`05-ipv6-routing-challenge-solution.pkt`](ipv6/05-ipv6-routing-challenge-solution.pkt) · [`05-ipv6-routing-challenge-solution.md`](ipv6/05-ipv6-routing-challenge-solution.md) |
<!-- /tp:ipv6:fr -->

<!-- tp:gre:fr -->
### GRE

Trois TP : relier par un tunnel GRE les réseaux privés de deux sites, à travers un fournisseur d'accès qui ne connaît que leurs adresses publiques. Puis un siège et deux agences : deux tunnels en étoile, et OSPF qui y circule. Enfin, un défi : trois sites en triangle. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-gre-tunnel.pka`](gre/01-gre-tunnel.pka) | **CCNP ENCOR** 2.2 · guidé | deux routeurs de site et un routeur de fournisseur d'accès qui ignore les réseaux privés ; interfaces adressées, routes par défaut | interface `Tunnel0` des deux routeurs (adresse, `tunnel source`, `tunnel destination`), route statique vers le LAN distant par le tunnel ; pings entre les deux LAN | [`01-gre-tunnel-solution.pkt`](gre/01-gre-tunnel-solution.pkt) · [`01-gre-tunnel-solution.md`](gre/01-gre-tunnel-solution.md) |
| [`02-hub-and-spoke-with-ospf.pka`](gre/02-hub-and-spoke-with-ospf.pka) | **CCNP ENCOR** 2.2, 3.2 · guidé | trois sites reliés à Internet, adresses et routes par défaut en place, sans tunnel | les quatre bouts de tunnel et OSPF sur les trois routeurs ; trois pings, un par paire de PC | [`02-hub-and-spoke-with-ospf-solution.pkt`](gre/02-hub-and-spoke-with-ospf-solution.pkt) · [`02-hub-and-spoke-with-ospf-solution.md`](gre/02-hub-and-spoke-with-ospf-solution.md) |
| [`03-tunnel-triangle-challenge.pka`](gre/03-tunnel-triangle-challenge.pka) | **CCNP ENCOR** 2.2, CCNP ENARSI 1.9 · défi | niveau défi : trois sites reliés à Internet, adresses et routes par défaut en place, sans tunnel | les six bouts de tunnel et EIGRP sur les trois routeurs ; trois pings, un par paire de sites | [`03-tunnel-triangle-challenge-solution.pkt`](gre/03-tunnel-triangle-challenge-solution.pkt) · [`03-tunnel-triangle-challenge-solution.md`](gre/03-tunnel-triangle-challenge-solution.md) |
<!-- /tp:gre:fr -->

<!-- tp:vtp:fr -->
### VTP

Deux TP : créer les VLAN une seule fois, sur un commutateur serveur VTP, et les faire propager à deux commutateurs clients par les trunks. Puis un défi : un commutateur transparent au milieu du domaine. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-vtp-server-and-clients.pka`](vtp/01-vtp-server-and-clients.pka) | **Ancien CCNA** · guidé | trois commutateurs en étoile, trunks et ports des PC en place, VLAN absents du commutateur central | domaine, mot de passe et mode VTP, VLAN créés sur le serveur et reçus par les clients ; pings dans chaque VLAN, à travers le serveur | [`01-vtp-server-and-clients-solution.pkt`](vtp/01-vtp-server-and-clients-solution.pkt) · [`01-vtp-server-and-clients-solution.md`](vtp/01-vtp-server-and-clients-solution.md) |
| [`02-transparent-switch-challenge.pka`](vtp/02-transparent-switch-challenge.pka) | **Ancien CCNA**, CCNA 2.1 · défi | niveau défi : quatre commutateurs reliés par des trunks, sans VLAN ni VTP | domaine, mot de passe et mode VTP, les VLAN créés, et ceux que SW3 et SW4 ont reçus ; deux pings, un par VLAN, qui traversent tous deux SW2 | [`02-transparent-switch-challenge-solution.pkt`](vtp/02-transparent-switch-challenge-solution.pkt) · [`02-transparent-switch-challenge-solution.md`](vtp/02-transparent-switch-challenge-solution.md) |
<!-- /tp:vtp:fr -->

<!-- tp:ntp-syslog:fr -->
### NTP et syslog

Deux TP de services réseau : mettre un routeur et un commutateur à l'heure d'un serveur NTP, dater leurs messages et les centraliser sur un serveur syslog. Puis un défi : une hiérarchie d'horloges qui s'authentifient. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-ntp-and-syslog.pka`](ntp-syslog/01-ntp-and-syslog.pka) | **CCNA** 4.2, 4.5 · guidé | un routeur, un commutateur adressé, un serveur NTP et syslog | serveur NTP, fuseau horaire, horodatage, serveur syslog, sur le routeur et le commutateur ; pings vers le serveur et le commutateur | [`01-ntp-and-syslog-solution.pkt`](ntp-syslog/01-ntp-and-syslog-solution.pkt) · [`01-ntp-and-syslog-solution.md`](ntp-syslog/01-ntp-and-syslog-solution.md) |
| [`02-clock-hierarchy-challenge.pka`](ntp-syslog/02-clock-hierarchy-challenge.pka) | **CCNA** 4.2, 4.5, CCNP ENCOR 3.3 · défi | niveau défi : trois routeurs adressés et routés, un serveur de journaux, des horloges toutes différentes | l'horloge de référence, l'authentification, les clients, le fuseau et les journaux ; deux pings, des PC vers SRV, qui réussissent déjà : NTP n'est pas évalué, seulement sa configuration | [`02-clock-hierarchy-challenge-solution.pkt`](ntp-syslog/02-clock-hierarchy-challenge-solution.pkt) · [`02-clock-hierarchy-challenge-solution.md`](ntp-syslog/02-clock-hierarchy-challenge-solution.md) |
<!-- /tp:ntp-syslog:fr -->

<!-- tp:bgp:fr -->
### BGP

Trois TP : relier par eBGP trois systèmes autonomes en ligne, comme le font les opérateurs d'Internet, celui du milieu faisant transiter les routes des deux autres ; puis relier une entreprise à deux fournisseurs, pour qu'elle reste joignable si l'un tombe. Enfin, un défi : quatre opérateurs en anneau. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-ebgp-three-as.pka`](bgp/01-ebgp-three-as.pka) | **CCNP ENCOR** 3.2 · guidé | trois routeurs en ligne, chacun dans son système autonome, interfaces adressées, sans routage | processus BGP de chaque AS (`router bgp`), ID de routeur, voisins eBGP (`neighbor … remote-as`), annonce du LAN (`network … mask`) ; pings entre les trois LAN | [`01-ebgp-three-as-solution.pkt`](bgp/01-ebgp-three-as-solution.pkt) · [`01-ebgp-three-as-solution.md`](bgp/01-ebgp-three-as-solution.md) |
| [`02-dual-homed-company.pka`](bgp/02-dual-homed-company.pka) | **CCNP ENARSI** 1.11 · guidé | une entreprise et ses deux fournisseurs, BGP en place chez eux, OSPF à l'intérieur ; le routeur de bordure n'annonce rien | deux sessions eBGP, annonce du réseau de l'entreprise, route par défaut et route flottante annoncées dans OSPF ; pings entre l'entreprise et Internet | [`02-dual-homed-company-solution.pkt`](bgp/02-dual-homed-company-solution.pkt) · [`02-dual-homed-company-solution.md`](bgp/02-dual-homed-company-solution.md) |
| [`03-ring-of-as-challenge.pka`](bgp/03-ring-of-as-challenge.pka) | **CCNP ENCOR** 3.2, CCNP ENARSI 1.11 · défi | niveau défi : quatre routeurs en anneau, un AS chacun, adresses en place, sans routage | BGP sur les quatre routeurs : ID, voisins et réseau annoncé ; trois pings, entre des réseaux voisins et opposés | [`03-ring-of-as-challenge-solution.pkt`](bgp/03-ring-of-as-challenge-solution.pkt) · [`03-ring-of-as-challenge-solution.md`](bgp/03-ring-of-as-challenge-solution.md) |
<!-- /tp:bgp:fr -->

<!-- tp:switch-management:fr -->
### Gestion d'un commutateur

Deux TP : donner à un commutateur une adresse de gestion, joignable d'un autre réseau, puis ne l'ouvrir à l'administration à distance que par SSH, avec un compte local. Puis un défi : n'ouvrir un routeur et un commutateur qu'au poste de l'administrateur, en SSH. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-management-svi-and-ssh.pka`](switch-management/01-management-svi-and-ssh.pka) | **CCNA** 4.8, 5.3 · guidé | un commutateur sans adresse, un routeur et deux PC adressés, dont celui de l'administrateur dans un autre réseau | adresse de gestion (SVI du VLAN 1) et passerelle du commutateur, mots de passe chiffrés, compte local, clé RSA, SSH version 2, lignes vty en SSH seulement ; pings vers le commutateur, du même réseau et d'un autre | [`01-management-svi-and-ssh-solution.pkt`](switch-management/01-management-svi-and-ssh-solution.pkt) · [`01-management-svi-and-ssh-solution.md`](switch-management/01-management-svi-and-ssh-solution.md) |
| [`02-remote-access-challenge.pka`](switch-management/02-remote-access-challenge.pka) | **CCNA** 4.8, 5.3, 5.6, CCNP ENCOR 5.1 · défi | niveau défi : un routeur adressé, un commutateur vierge, aucun mot de passe nulle part | l'adresse de SW1, les comptes, SSH, la liste ADMINS et les lignes à distance des deux appareils ; deux pings depuis ADMIN, vers SW1 et vers USER | [`02-remote-access-challenge-solution.pkt`](switch-management/02-remote-access-challenge-solution.pkt) · [`02-remote-access-challenge-solution.md`](switch-management/02-remote-access-challenge-solution.md) |
<!-- /tp:switch-management:fr -->

<!-- tp:dhcpv6:fr -->
### DHCPv6

Un TP en IPv6 : compléter les annonces d'un routeur par DHCPv6, sans état sur un LAN (serveur DNS et nom de domaine seulement), avec état sur l'autre (adresses comprises). Packet Tracer ne sachant pas évaluer un ping IPv6 dans une activité, Check Results vérifie la configuration du routeur et le serveur DNS reçu par chaque PC ; les consignes font tester les pings à la main. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-stateless-and-stateful-dhcpv6.pka`](dhcpv6/01-stateless-and-stateful-dhcpv6.pka) | **CCNP ENARSI** 4.4 · guidé | un routeur qui route l'IPv6 entre deux LAN, quatre PC en configuration automatique, sans serveur DNS | pools DHCPv6 sans état et avec état (préfixe, serveur DNS, nom de domaine), indicateurs O et M et service DHCPv6 sur les interfaces, serveur DNS reçu par chaque PC ; pas de ping (Packet Tracer n'évalue pas l'IPv6) : à tester à la main | [`01-stateless-and-stateful-dhcpv6-solution.pkt`](dhcpv6/01-stateless-and-stateful-dhcpv6-solution.pkt) · [`01-stateless-and-stateful-dhcpv6-solution.md`](dhcpv6/01-stateless-and-stateful-dhcpv6-solution.md) |
<!-- /tp:dhcpv6:fr -->

<!-- tp:dhcp-snooping:fr -->
### DHCP snooping

Un TP : un serveur DHCP pirate donne aux postes une fausse passerelle ; le commutateur apprend à n'accepter de réponses DHCP que du port du vrai serveur. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-rogue-dhcp-server.pka`](dhcp-snooping/01-rogue-dhcp-server.pka) | **CCNA** 5.7 · guidé | un routeur serveur DHCP, deux PC en DHCP, et un serveur DHCP pirate branché sur le même commutateur, qui annonce une fausse passerelle | DHCP snooping activé sur le VLAN 1, port de confiance vers le routeur, option 82 retirée, limite de débit sur les ports des PC ; pings des PC vers un serveur d'un autre réseau, qui exigent la bonne passerelle | [`01-rogue-dhcp-server-solution.pkt`](dhcp-snooping/01-rogue-dhcp-server-solution.pkt) · [`01-rogue-dhcp-server-solution.md`](dhcp-snooping/01-rogue-dhcp-server-solution.md) |
<!-- /tp:dhcp-snooping:fr -->

<!-- tp:floating-static-route:fr -->
### Route statique flottante

Un TP : relier deux sites par un lien principal et un lien de secours, avec des routes statiques de distances administratives différentes, puis couper le lien principal et voir le secours prendre le relais. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-backup-link.pka`](floating-static-route/01-backup-link.pka) | **CCNA** 3.3 · guidé | deux routeurs reliés par deux liens, interfaces et PC configurés, aucune route | route principale et route flottante (distance 10) de chaque routeur ; pings entre les PC, dans les deux sens | [`01-backup-link-solution.pkt`](floating-static-route/01-backup-link-solution.pkt) · [`01-backup-link-solution.md`](floating-static-route/01-backup-link-solution.md) |
<!-- /tp:floating-static-route:fr -->

<!-- tp:ppp:fr -->
### PPP et CHAP

Deux TP : ouvrir une liaison série entre deux routeurs, encapsulée en PPP, dont chaque extrémité prouve son identité à l'autre par CHAP. Puis un défi : un siège et deux agences, l'une en PAP, l'autre en CHAP. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-ppp-with-chap.pka`](ppp/01-ppp-with-chap.pka) | **Ancien CCNA** · guidé | deux routeurs reliés par un câble série, réseaux locaux, PC et routes statiques configurés, liaison série vierge | adresse, horloge, encapsulation PPP, authentification CHAP et compte du voisin de chaque côté de la liaison ; ping d'un site à l'autre | [`01-ppp-with-chap-solution.pkt`](ppp/01-ppp-with-chap-solution.pkt) · [`01-ppp-with-chap-solution.md`](ppp/01-ppp-with-chap-solution.md) |
| [`02-star-pap-and-chap-challenge.pka`](ppp/02-star-pap-and-chap-challenge.pka) | **Ancien CCNA** · défi | niveau défi : trois routeurs en étoile, LAN et routes en place, liaisons série vierges | les comptes, les adresses, PPP, PAP et CHAP sur les deux liaisons ; trois pings, des agences vers le siège et entre elles | [`02-star-pap-and-chap-challenge-solution.pkt`](ppp/02-star-pap-and-chap-challenge-solution.pkt) · [`02-star-pap-and-chap-challenge-solution.md`](ppp/02-star-pap-and-chap-challenge-solution.md) |
<!-- /tp:ppp:fr -->

<!-- tp:ipsec-vpn:fr -->
### VPN IPsec

Trois TP : relier les réseaux privés de deux sites par un tunnel chiffré, à travers un fournisseur d'accès qui ne les connaît pas ; puis, en défi, faire passer OSPF entre les sites dans un tunnel GRE que chiffre IPsec. Enfin, un second défi : un siège et deux agences, deux tunnels sur une même interface. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-site-to-site-vpn.pka`](ipsec-vpn/01-site-to-site-vpn.pka) | **CCNP ENCOR** 2.2, CCNA 5.5 · guidé | deux sites derrière un fournisseur d'accès, adresses et routes par défaut configurées, licence de sécurité active ; les réseaux privés ne se joignent pas | politique IKE, clé partagée, transform set, ACL et crypto map des deux routeurs ; pings entre les sites, dans les deux sens, impossibles sans le tunnel | [`01-site-to-site-vpn-solution.pkt`](ipsec-vpn/01-site-to-site-vpn-solution.pkt) · [`01-site-to-site-vpn-solution.md`](ipsec-vpn/01-site-to-site-vpn-solution.md) |
| [`02-gre-over-ipsec-challenge.pka`](ipsec-vpn/02-gre-over-ipsec-challenge.pka) | **CCNP ENCOR** 2.2 · défi | niveau défi : les deux mêmes sites, adresses et licence en place, ni tunnel, ni routage, ni chiffrement | tunnel GRE, OSPF à travers le tunnel, IPsec qui chiffre GRE, des deux côtés ; pings entre les sites | [`02-gre-over-ipsec-challenge-solution.pkt`](ipsec-vpn/02-gre-over-ipsec-challenge-solution.pkt) · [`02-gre-over-ipsec-challenge-solution.md`](ipsec-vpn/02-gre-over-ipsec-challenge-solution.md) |
| [`03-two-branches-challenge.pka`](ipsec-vpn/03-two-branches-challenge.pka) | **CCNP ENCOR** 2.2, CCNA 5.5 · défi | niveau défi : trois sites, adresses, routes et licences en place, sans aucun chiffrement | les politiques, les clés, les listes et les cartes des trois routeurs ; quatre pings, entre le siège et chaque agence, dans les deux sens | [`03-two-branches-challenge-solution.pkt`](ipsec-vpn/03-two-branches-challenge-solution.pkt) · [`03-two-branches-challenge-solution.md`](ipsec-vpn/03-two-branches-challenge-solution.md) |
<!-- /tp:ipsec-vpn:fr -->

<!-- tp:aaa:fr -->
### AAA et RADIUS

Un TP : faire vérifier les connexions à un routeur par un serveur RADIUS central, avec un compte local de secours pour le jour où ce serveur ne répond plus. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-radius-login-with-local-fallback.pka`](aaa/01-radius-login-with-local-fallback.pka) | **CCNP ENCOR** 5.1 · guidé | un routeur administrable par SSH mais sans compte, le poste de l'administrateur et un serveur RADIUS déjà réglé | compte local de secours, `aaa new-model`, serveur RADIUS (adresse, port, clé), liste de méthodes `group radius local` ; pings vers le routeur et le serveur | [`01-radius-login-with-local-fallback-solution.pkt`](aaa/01-radius-login-with-local-fallback-solution.pkt) · [`01-radius-login-with-local-fallback-solution.md`](aaa/01-radius-login-with-local-fallback-solution.md) |
<!-- /tp:aaa:fr -->

<!-- tp:troubleshooting:fr -->
### Dépannage

Vingt-trois TP d'un autre genre, un par protocole ou presque : un réseau déjà configuré, mais en panne, et la description de son état attendu. Trouver quatre ou cinq erreurs et les corriger. Les cinq premiers mêlent plusieurs sujets (VLAN et trunks, OSPF, services d'un routeur, STP et EtherChannel, HSRP et EIGRP) ; les suivants prennent un protocole à la fois. Les indices disent où regarder, pas quoi taper ; la page de solution donne, pour chaque symptôme, sa cause. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-vlans-and-trunks.pka`](troubleshooting/01-vlans-and-trunks.pka) | **CCNA** 2.1, 2.2 · dépannage | deux commutateurs, un routeur et quatre PC, configurés avec quatre erreurs, une par appareil | les quatre points en panne (VLAN d'un port, VLAN d'un trunk, balise d'une sous-interface, passerelle d'un PC), avec des indices de diagnostic ; pings dans un VLAN et d'un VLAN à l'autre | [`01-vlans-and-trunks-solution.pkt`](troubleshooting/01-vlans-and-trunks-solution.pkt) · [`01-vlans-and-trunks-solution.md`](troubleshooting/01-vlans-and-trunks-solution.md) |
| [`02-ospf.pka`](troubleshooting/02-ospf.pka) | **CCNA** 3.4 · dépannage | trois routeurs en ligne, un PC par routeur, OSPF configuré avec quatre erreurs : aucun voisin, aucun ping | les points en panne (interface éteinte, aire, intervalles hello et dead, réseau non annoncé), avec des indices de diagnostic ; un ping par paire de PC | [`02-ospf-solution.pkt`](troubleshooting/02-ospf-solution.pkt) · [`02-ospf-solution.md`](troubleshooting/02-ospf-solution.md) |
| [`03-dhcp-acl-and-nat.pka`](troubleshooting/03-dhcp-acl-and-nat.pka) | **CCNA** 4.1, 4.3, 5.6 · dépannage | un routeur qui rend trois services (DHCP, filtrage, NAT) à deux PC et un serveur, configuré avec quatre erreurs : les PC n'accèdent à rien | les quatre points en panne (passerelle du pool DHCP, masque générique d'une ACL, réseau à traduire, interface NAT externe), avec des indices de diagnostic ; pings vers le serveur interne et vers Internet | [`03-dhcp-acl-and-nat-solution.pkt`](troubleshooting/03-dhcp-acl-and-nat-solution.pkt) · [`03-dhcp-acl-and-nat-solution.md`](troubleshooting/03-dhcp-acl-and-nat-solution.md) |
| [`04-stp-and-etherchannel.pka`](troubleshooting/04-stp-and-etherchannel.pka) | **CCNA** 2.4, 2.5, CCNP ENCOR 3.1 · dépannage | trois commutateurs en triangle, configurés avec quatre erreurs, dont une seule se voit | les points en panne (protocole d'agrégation, VLAN d'un trunk, lien resté en mode accès, pont racine), avec des indices de diagnostic ; un ping par VLAN | [`04-stp-and-etherchannel-solution.pkt`](troubleshooting/04-stp-and-etherchannel-solution.pkt) · [`04-stp-and-etherchannel-solution.md`](troubleshooting/04-stp-and-etherchannel-solution.md) |
| [`05-hsrp-and-eigrp.pka`](troubleshooting/05-hsrp-and-eigrp.pka) | **CCNP ENARSI** 1.9, CCNP ENCOR 3.3 · dépannage | deux routeurs en passerelle redondante et un routeur central, configurés avec quatre erreurs : aucun PC ne joint le serveur | les quatre points en panne (version de HSRP, interface non suivie, interface passive, réseau absent d'EIGRP), avec des indices de diagnostic ; pings vers le serveur | [`05-hsrp-and-eigrp-solution.pkt`](troubleshooting/05-hsrp-and-eigrp-solution.pkt) · [`05-hsrp-and-eigrp-solution.md`](troubleshooting/05-hsrp-and-eigrp-solution.md) |
| [`06-static-routing.pka`](troubleshooting/06-static-routing.pka) | **CCNA** 3.1, 3.3 · dépannage | quatre routeurs en étoile, trois postes, routes statiques avec quatre erreurs, dont une boucle : aucun ping entre postes | les points en panne (prochain saut, masque, route par défaut, route de retour), avec des indices de diagnostic ; trois pings, un par paire de postes | [`06-static-routing-solution.pkt`](troubleshooting/06-static-routing-solution.pkt) · [`06-static-routing-solution.md`](troubleshooting/06-static-routing-solution.md) |
| [`07-rip.pka`](troubleshooting/07-rip.pka) | **Ancien CCNA** · dépannage | trois routeurs en ligne, un PC par routeur, RIP configuré avec quatre erreurs : aucun ping entre PC | les points en panne (version, réseau non annoncé, interface passive, résumé automatique), avec des indices de diagnostic ; trois pings, un par paire de PC | [`07-rip-solution.pkt`](troubleshooting/07-rip-solution.pkt) · [`07-rip-solution.md`](troubleshooting/07-rip-solution.md) |
| [`08-eigrp-triangle.pka`](troubleshooting/08-eigrp-triangle.pka) | **CCNP ENARSI** 1.9 · dépannage | trois routeurs en triangle, un PC par routeur, EIGRP authentifié sur un lien, avec quatre erreurs : aucun voisin, aucun ping | les points en panne (système autonome, sous-réseau du lien, clé MD5, réseau non annoncé), avec des indices de diagnostic ; trois pings, un par paire de PC | [`08-eigrp-triangle-solution.pkt`](troubleshooting/08-eigrp-triangle-solution.pkt) · [`08-eigrp-triangle-solution.md`](troubleshooting/08-eigrp-triangle-solution.md) |
| [`09-multi-area-ospf.pka`](troubleshooting/09-multi-area-ospf.pka) | **CCNP ENARSI** 1.10, CCNP ENCOR 3.2 · dépannage | quatre routeurs, trois zones dont une stub, un lien authentifié, OSPF configuré avec quatre erreurs : aucun voisin | les points en panne (masque du lien, clé MD5, zone stub, réseau dans la mauvaise zone), avec des indices de diagnostic ; trois pings, un par paire de postes | [`09-multi-area-ospf-solution.pkt`](troubleshooting/09-multi-area-ospf-solution.pkt) · [`09-multi-area-ospf-solution.md`](troubleshooting/09-multi-area-ospf-solution.md) |
| [`10-bgp.pka`](troubleshooting/10-bgp.pka) | **CCNP ENARSI** 1.11, CCNP ENCOR 3.2 · dépannage | un fournisseur et trois clients, chacun dans son AS, BGP configuré avec quatre erreurs : aucune session | les points en panne (numéro d'AS, adresse du voisin, voisin non déclaré, réseau annoncé), avec des indices de diagnostic ; trois pings, un par paire de PC | [`10-bgp-solution.pkt`](troubleshooting/10-bgp-solution.pkt) · [`10-bgp-solution.md`](troubleshooting/10-bgp-solution.md) |
| [`11-route-redistribution.pka`](troubleshooting/11-route-redistribution.pka) | **CCNP ENARSI** 1.4 · dépannage | un domaine EIGRP et un domaine OSPF reliés par R2, une sortie vers Internet derrière R3, avec quatre erreurs | les points en panne (masque générique, `subnets`, métrique de redistribution, route par défaut non annoncée), avec des indices de diagnostic ; trois pings, entre les PC et vers le serveur web | [`11-route-redistribution-solution.pkt`](troubleshooting/11-route-redistribution-solution.pkt) · [`11-route-redistribution-solution.md`](troubleshooting/11-route-redistribution-solution.md) |
| [`12-ipv6-routing.pka`](troubleshooting/12-ipv6-routing.pka) | **CCNA** 1.8, 3.3, CCNP ENCOR 3.2 · dépannage | trois routeurs en IPv6 seul, une moitié en routes statiques, l'autre en OSPFv3, avec quatre erreurs | les points en panne (routage IPv6 éteint, préfixe, zone OSPFv3, interface sans OSPFv3), avec des indices de diagnostic | [`12-ipv6-routing-solution.pkt`](troubleshooting/12-ipv6-routing-solution.pkt) · [`12-ipv6-routing-solution.md`](troubleshooting/12-ipv6-routing-solution.md) |
| [`13-ppp-and-chap.pka`](troubleshooting/13-ppp-and-chap.pka) | **Ancien CCNA** · dépannage | trois routeurs reliés par deux liaisons série, PPP et CHAP configurés avec quatre erreurs : les deux liaisons sont coupées | les points en panne (encapsulation, mot de passe, nom du routeur, compte absent), avec des indices de diagnostic ; trois pings, un par paire de postes | [`13-ppp-and-chap-solution.pkt`](troubleshooting/13-ppp-and-chap-solution.pkt) · [`13-ppp-and-chap-solution.md`](troubleshooting/13-ppp-and-chap-solution.md) |
| [`14-pppoe.pka`](troubleshooting/14-pppoe.pka) | **Ancien CCNA** · dépannage | un client et son fournisseur en PPPoE, avec quatre erreurs : ni session, ni adresse publique, ni accès au serveur web | les points en panne (PPPoE absent du port, numéro de groupe, mot de passe CHAP, route par défaut), avec des indices de diagnostic ; deux pings, entre PC1 et le serveur web, dans les deux sens | [`14-pppoe-solution.pkt`](troubleshooting/14-pppoe-solution.pkt) · [`14-pppoe-solution.md`](troubleshooting/14-pppoe-solution.md) |
| [`15-gre-hub-and-spoke.pka`](troubleshooting/15-gre-hub-and-spoke.pka) | **CCNP ENCOR** 2.2 · dépannage | un siège et deux agences reliés par deux tunnels GRE, avec quatre erreurs : les tunnels sont « up », mais rien ne passe | les points en panne (destination, source et adresse d'un tunnel, route qui l'évite), avec des indices de diagnostic ; trois pings, un par paire de PC | [`15-gre-hub-and-spoke-solution.pkt`](troubleshooting/15-gre-hub-and-spoke-solution.pkt) · [`15-gre-hub-and-spoke-solution.md`](troubleshooting/15-gre-hub-and-spoke-solution.md) |
| [`16-ipsec-vpn.pka`](troubleshooting/16-ipsec-vpn.pka) | **CCNP ENCOR** 2.2, CCNA 5.5 · dépannage | deux sites et un VPN IPsec configuré avec quatre erreurs : le tunnel ne se monte pas | les points en panne (trafic à protéger, carte non appliquée, groupe Diffie-Hellman, clé partagée), avec des indices de diagnostic ; deux pings entre les PC, dans les deux sens | [`16-ipsec-vpn-solution.pkt`](troubleshooting/16-ipsec-vpn-solution.pkt) · [`16-ipsec-vpn-solution.md`](troubleshooting/16-ipsec-vpn-solution.md) |
| [`17-vtp-and-switch-security.pka`](troubleshooting/17-vtp-and-switch-security.pka) | **CCNA** 2.1, 2.2, 5.7, Ancien CCNA · dépannage | deux commutateurs, deux VLAN, trois PC en DHCP, avec quatre erreurs : aucun PC n'a d'adresse | les points en panne (domaine VTP, VLAN d'un trunk, port DHCP approuvé, nombre d'adresses MAC), avec des indices de diagnostic ; trois pings, de chaque PC vers le serveur | [`17-vtp-and-switch-security-solution.pkt`](troubleshooting/17-vtp-and-switch-security-solution.pkt) · [`17-vtp-and-switch-security-solution.md`](troubleshooting/17-vtp-and-switch-security-solution.md) |
| [`18-remote-management.pka`](troubleshooting/18-remote-management.pka) | **CCNA** 4.2, 4.5, 4.8, CCNP ENCOR 5.1 · dépannage | un routeur, un commutateur et un serveur RADIUS, NTP et syslog, administrés à distance, avec cinq erreurs | les points en panne (passerelle du commutateur, lignes vty, clé RADIUS, serveurs NTP et syslog), avec des indices de diagnostic ; deux pings depuis ADMIN, vers le serveur et vers SW1 | [`18-remote-management-solution.pkt`](troubleshooting/18-remote-management-solution.pkt) · [`18-remote-management-solution.md`](troubleshooting/18-remote-management-solution.md) |
| [`19-zone-based-firewall.pka`](troubleshooting/19-zone-based-firewall.pka) | **Ancien CCNA Security** · dépannage | un routeur pare-feu entre un réseau interne, Internet et une DMZ, avec quatre erreurs : il bloque presque tout | les points en panne (protocole absent d'une classe, interface sans zone, sens d'une paire, action), avec des indices de diagnostic ; cinq pings : trois qui doivent réussir, et deux, vers PC1, qui doivent échouer | [`19-zone-based-firewall-solution.pkt`](troubleshooting/19-zone-based-firewall-solution.pkt) · [`19-zone-based-firewall-solution.md`](troubleshooting/19-zone-based-firewall-solution.md) |
| [`20-dhcpv6.pka`](troubleshooting/20-dhcpv6.pka) | **CCNP ENARSI** 4.4, CCNA 1.8 · dépannage | un routeur DHCPv6, un réseau sans état et un réseau avec état, avec quatre erreurs | les points en panne (drapeaux d'annonce, serveur DNS, pool d'une interface), avec des indices de diagnostic | [`20-dhcpv6-solution.pkt`](troubleshooting/20-dhcpv6-solution.pkt) · [`20-dhcpv6-solution.md`](troubleshooting/20-dhcpv6-solution.md) |
| [`21-ip-telephony.pka`](troubleshooting/21-ip-telephony.pka) | **Ancien CCNA Collaboration**, CCNA 2.1 · dépannage | deux téléphones IP, chacun avec un PC derrière lui, avec quatre erreurs : les PC se joignent, les téléphones n'ont pas de numéro | les points en panne (VLAN voix, option 150, adresse du service, lignes attribuées), avec des indices de diagnostic ; deux pings entre les PC et vers R1, qui réussissent déjà : ils vérifient que le réseau des données reste intact | [`21-ip-telephony-solution.pkt`](troubleshooting/21-ip-telephony-solution.pkt) · [`21-ip-telephony-solution.md`](troubleshooting/21-ip-telephony-solution.md) |
| [`22-asa-firewall.pka`](troubleshooting/22-asa-firewall.pka) | **Ancien CCNA Security** · dépannage | un pare-feu ASA, un réseau interne et une DMZ, avec quatre erreurs : PC1 est isolé, et le serveur exposé joint PC1 | les points en panne (niveau de sécurité, route par défaut, NAT du réseau interne, liste d'accès non appliquée), avec des indices de diagnostic ; quatre pings : de PC1 vers PC2 et WEB, qui doivent réussir ; de WEB et PC2 vers PC1, qui doivent échouer | [`22-asa-firewall-solution.pkt`](troubleshooting/22-asa-firewall-solution.pkt) · [`22-asa-firewall-solution.md`](troubleshooting/22-asa-firewall-solution.md) |
| [`23-wifi.pka`](troubleshooting/23-wifi.pka) | **CCNA** 2.1, 5.10 · dépannage | deux bornes, deux portables, deux VLAN, avec quatre erreurs : aucun portable n'a accès au réseau | les points en panne (clé, SSID, VLAN d'une borne, passerelle donnée par DHCP), avec des indices de diagnostic ; deux pings, de chaque portable vers WEB | [`23-wifi-solution.pkt`](troubleshooting/23-wifi-solution.pkt) · [`23-wifi-solution.md`](troubleshooting/23-wifi-solution.md) |
<!-- /tp:troubleshooting:fr -->

<!-- tp:small-business:fr -->
### Synthèses : des réseaux d'entreprise complets

Quatre TP qui rassemblent les autres, à partir d'un cahier des charges plutôt que d'un pas-à-pas : le réseau d'une petite entreprise ; un siège et une agence, façon examen CCNA, à partir d'appareils vierges ; un campus redondant, où un câble ou un commutateur peut tomber sans que les postes le voient ; la fusion de deux entreprises, façon CCNP, l'une sous OSPF, l'autre sous EIGRP. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-small-business-network.pka`](small-business/01-small-business-network.pka) | **CCNA** 2.1, 3.4, 4.1, 5.6 · synthèse | appareils câblés et nommés, sans configuration ; fournisseur d'accès et serveurs en service, PC en DHCP | VLAN, trunk, sous-interfaces, deux pools DHCP, OSPF et route par défaut transmise, PAT, ACL étendue ; pings vers Internet et vers le serveur interne, ce dernier refusé aux invités | [`01-small-business-network-solution.pkt`](small-business/01-small-business-network-solution.pkt) · [`01-small-business-network-solution.md`](small-business/01-small-business-network-solution.md) |
| [`02-ccna-practice-exam.pka`](small-business/02-ccna-practice-exam.pka) | **CCNA** 2.1, 2.4, 2.5, 3.3, 3.4, 4.1, 4.6, 4.8, 5.6, 5.7 · synthèse | synthèse : un siège et une agence câblés, sans aucune configuration ; seul le fournisseur est prêt | VLAN, EtherChannel, STP, sécurité de port, adressage, OSPF, DHCP et relais, NAT, ACL et SSH ; cinq pings : quatre qui doivent réussir, et un, de PC2 vers SRV, qui doit échouer | [`02-ccna-practice-exam-solution.pkt`](small-business/02-ccna-practice-exam-solution.pkt) · [`02-ccna-practice-exam-solution.md`](small-business/02-ccna-practice-exam-solution.md) |
| [`03-redundant-campus.pka`](small-business/03-redundant-campus.pka) | **CCNP ENCOR** 1.1, 3.1, 3.2, 3.3, CCNA 1.2 · synthèse | synthèse : un campus à deux commutateurs de distribution vierges ; accès, fournisseur et adresses de R1 en place | VLAN, trunks, EtherChannel, HSRP, STP, ports routés, OSPF, relais et serveur DHCP, NAT ; quatre pings, de chaque PC vers le serveur web | [`03-redundant-campus-solution.pkt`](small-business/03-redundant-campus-solution.pkt) · [`03-redundant-campus-solution.md`](small-business/03-redundant-campus-solution.md) |
| [`04-merger-ccnp-practice.pka`](small-business/04-merger-ccnp-practice.pka) | **CCNP ENARSI** 1.4, 1.5, 1.9, 1.10, 1.11, CCNP ENCOR 3.2, 3.3 · synthèse | synthèse : quatre routeurs en ligne et un fournisseur, interfaces adressées, aucun routage | OSPF à deux zones et son authentification, EIGRP, les résumés, la redistribution, BGP et le NAT ; quatre pings : entre les deux entreprises et vers Internet, qui doivent réussir ; d'Internet vers PC2, qui doit échouer | [`04-merger-ccnp-practice-solution.pkt`](small-business/04-merger-ccnp-practice-solution.pkt) · [`04-merger-ccnp-practice-solution.md`](small-business/04-merger-ccnp-practice-solution.md) |
<!-- /tp:small-business:fr -->

<!-- tp:zone-based-firewall:fr -->
### Pare-feu à zones

Deux TP : faire d'un routeur un pare-feu qui suit les connexions. Le réseau interne joint l'extérieur, qui ne peut que lui répondre. Puis un défi : une troisième zone, la DMZ, pour un serveur public. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-zone-based-firewall.pka`](zone-based-firewall/01-zone-based-firewall.pka) | **Ancien CCNA Security** · guidé | un routeur 2911, licence de sécurité active, entre un réseau interne et l'extérieur ; tout passe dans les deux sens | zones, classe de trafic, politique `inspect`, paire de zones et interfaces ; pings réussis de l'intérieur vers l'extérieur, en échec dans l'autre sens | [`01-zone-based-firewall-solution.pkt`](zone-based-firewall/01-zone-based-firewall-solution.pkt) · [`01-zone-based-firewall-solution.md`](zone-based-firewall/01-zone-based-firewall-solution.md) |
| [`02-three-zones-challenge.pka`](zone-based-firewall/02-three-zones-challenge.pka) | **Ancien CCNA Security** · défi | niveau défi : un routeur adressé, licence de sécurité active, sans aucun filtrage | zones, classes, politiques, paires de zones et interfaces ; cinq pings : trois autorisés, deux, vers PC1, refusés | [`02-three-zones-challenge-solution.pkt`](zone-based-firewall/02-three-zones-challenge-solution.pkt) · [`02-three-zones-challenge-solution.md`](zone-based-firewall/02-three-zones-challenge-solution.md) |
<!-- /tp:zone-based-firewall:fr -->

<!-- tp:ip-telephony:fr -->
### Téléphonie IP

Un TP : mettre deux téléphones IP en service, dans leur propre VLAN, avec un routeur pour central ; les PC, branchés derrière eux, restent dans le VLAN de données. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-voice-vlan-and-ip-phones.pka`](ip-telephony/01-voice-vlan-and-ip-phones.pka) | **Ancien CCNA Collaboration**, CCNA 2.1 · guidé | un routeur 2811, un commutateur et deux téléphones IP, un PC branché derrière chacun ; VLAN, trunk et passerelles en place, téléphones sans adresse ni numéro | VLAN voix des deux ports, pool DHCP et option 150, central (`telephony-service`) et deux numéros ; pings des PC à travers les téléphones | [`01-voice-vlan-and-ip-phones-solution.pkt`](ip-telephony/01-voice-vlan-and-ip-phones-solution.pkt) · [`01-voice-vlan-and-ip-phones-solution.md`](ip-telephony/01-voice-vlan-and-ip-phones-solution.md) |
<!-- /tp:ip-telephony:fr -->

<!-- tp:route-redistribution:fr -->
### Redistribution de routes

Trois TP, du guidé au défi : faire communiquer des réseaux qui n'utilisent pas le même protocole de routage. RIP et OSPF, pas à pas ; EIGRP, OSPF et une route statique, avec leurs métriques ; puis trois domaines et une sortie vers Internet, où les consignes fixent le but sans donner les commandes. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-rip-and-ospf.pka`](route-redistribution/01-rip-and-ospf.pka) | **CCNP ENARSI** 1.4 · guidé | niveau guidé : un réseau RIP et un réseau OSPF, configurés, reliés par un routeur qui ne parle encore aucun des deux | RIP et OSPF sur le routeur du milieu, `redistribute` dans les deux sens (`subnets`, métrique) ; pings d'un réseau à l'autre | [`01-rip-and-ospf-solution.pkt`](route-redistribution/01-rip-and-ospf-solution.pkt) · [`01-rip-and-ospf-solution.md`](route-redistribution/01-rip-and-ospf-solution.md) |
| [`02-eigrp-ospf-and-static.pka`](route-redistribution/02-eigrp-ospf-and-static.pka) | **CCNP ENARSI** 1.4 · guidé | niveau intermédiaire : un réseau EIGRP, un réseau OSPF et un routeur sans protocole, autour d'un routeur qui ne redistribue rien | route statique, `redistribute` vers EIGRP (cinq valeurs de métrique) et vers OSPF (types E1 et E2) ; pings entre les trois réseaux | [`02-eigrp-ospf-and-static-solution.pkt`](route-redistribution/02-eigrp-ospf-and-static-solution.pkt) · [`02-eigrp-ospf-and-static-solution.md`](route-redistribution/02-eigrp-ospf-and-static-solution.md) |
| [`03-three-domains-challenge.pka`](route-redistribution/03-three-domains-challenge.pka) | **CCNP ENARSI** 1.4 · défi | niveau défi : trois domaines (EIGRP, OSPF, RIP) et une sortie vers Internet ; les deux routeurs du milieu n'ont que leurs adresses | les protocoles et les redistributions des deux routeurs, la route par défaut annoncée partout ; pings d'un bout à l'autre et vers Internet | [`03-three-domains-challenge-solution.pkt`](route-redistribution/03-three-domains-challenge-solution.pkt) · [`03-three-domains-challenge-solution.md`](route-redistribution/03-three-domains-challenge-solution.md) |
<!-- /tp:route-redistribution:fr -->

<!-- tp:subnetting:fr -->
### Découpage en sous-réseaux

Trois TP, du guidé au défi, sur le calcul que redoutent les débutants : couper un réseau en quatre parts égales, pas à pas ; donner à chaque réseau un masque à sa taille (VLSM) ; puis établir seul le plan d'adressage de trois sites. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-four-equal-subnets.pka`](subnetting/01-four-equal-subnets.pka) | **CCNA** 1.6 · guidé | niveau guidé : un routeur et trois PC câblés, sans aucune adresse | un /24 coupé en quatre /26 : adresses et masques du routeur et des PC, passerelles ; pings entre les trois parts | [`01-four-equal-subnets-solution.pkt`](subnetting/01-four-equal-subnets-solution.pkt) · [`01-four-equal-subnets-solution.md`](subnetting/01-four-equal-subnets-solution.md) |
| [`02-vlsm.pka`](subnetting/02-vlsm.pka) | **CCNA** 1.6 · guidé | niveau intermédiaire : deux routeurs, trois LAN de tailles très différentes, RIPv2 en place, aucune adresse | un /24 découpé en /25, /26, /27 et /30 : adresses et masques des routeurs et des PC, passerelles ; pings entre les trois LAN | [`02-vlsm-solution.pkt`](subnetting/02-vlsm-solution.pkt) · [`02-vlsm-solution.md`](subnetting/02-vlsm-solution.md) |
| [`03-address-plan-challenge.pka`](subnetting/03-address-plan-challenge.pka) | **CCNA** 1.6 · défi | niveau défi : trois sites, six réseaux à tailler dans un /22, RIPv2 en place, aucune adresse | le plan complet, du /23 au /30 : adresses et masques de trois routeurs et quatre PC, passerelles ; pings entre les sites | [`03-address-plan-challenge-solution.pkt`](subnetting/03-address-plan-challenge-solution.pkt) · [`03-address-plan-challenge-solution.md`](subnetting/03-address-plan-challenge-solution.md) |
<!-- /tp:subnetting:fr -->

<!-- tp:pppoe:fr -->
### PPPoE

Un TP : ouvrir une session PPPoE vers un fournisseur d'accès, comme derrière un modem ADSL ou fibre, et en recevoir son adresse. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-pppoe-client.pka`](pppoe/01-pppoe-client.pka) | **Ancien CCNA** · guidé | un client et son fournisseur d'accès, déjà configuré ; R1 n'a que son réseau local | interface `Dialer1` (PPP, adresse négociée, MTU, identifiants CHAP), `pppoe-client` sur le port physique, route par défaut ; pings vers Internet, dans les deux sens | [`01-pppoe-client-solution.pkt`](pppoe/01-pppoe-client-solution.pkt) · [`01-pppoe-client-solution.md`](pppoe/01-pppoe-client-solution.md) |
<!-- /tp:pppoe:fr -->

<!-- tp:tftp-backup:fr -->
### Sauvegarde et mise à jour par TFTP

Un TP sur la vie d'un routeur : sauvegarder sa configuration sur un serveur TFTP, restaurer celle d'un routeur remplacé, et installer une nouvelle version d'IOS. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-backup-restore-upgrade.pka`](tftp-backup/01-backup-restore-upgrade.pka) | **CCNA** 4.9 · guidé | un routeur en service jamais sauvegardé, un routeur neuf à la place d'un autre, et un serveur TFTP qui a la configuration de l'ancien | sauvegarde sur le serveur, configuration restaurée, interface rallumée, image d'IOS copiée et choisie au démarrage ; pings vers le réseau rétabli | [`01-backup-restore-upgrade-solution.pkt`](tftp-backup/01-backup-restore-upgrade-solution.pkt) · [`01-backup-restore-upgrade-solution.md`](tftp-backup/01-backup-restore-upgrade-solution.md) |
<!-- /tp:tftp-backup:fr -->

<!-- tp:asa-firewall:fr -->
### Pare-feu ASA

Un TP sur l'appareil dont c'est le métier : un Cisco ASA 5506-X sépare un réseau interne, une DMZ et Internet, et ne laisse entrer que la visite du site Web. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Tout s'y fait en ligne de commande, l'onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-inside-dmz-outside.pka`](asa-firewall/01-inside-dmz-outside.pka) | **Ancien CCNA Security** · guidé | un ASA 5506-X vierge entre un poste interne, un serveur Web et Internet | trois zones et leurs niveaux, route par défaut, NAT dynamique et statique par objets, liste d'accès, inspection ; pings permis et refusés selon la zone | [`01-inside-dmz-outside-solution.pkt`](asa-firewall/01-inside-dmz-outside-solution.pkt) · [`01-inside-dmz-outside-solution.md`](asa-firewall/01-inside-dmz-outside-solution.md) |
<!-- /tp:asa-firewall:fr -->

<!-- tp:wifi:fr -->
### Wi-Fi

Deux TP : protéger une borne ouverte à tous par WPA2, pas à pas ; puis donner aux invités leur propre réseau sans fil, séparé de celui du personnel par un VLAN et un filtre. Pas d'article sur le site pour ce sujet : les consignes de chaque activité et sa page de solution se suffisent. Bornes et portables se règlent dans leurs fenêtres ; routeur et commutateur, en ligne de commande, leur onglet *Config* étant verrouillé.

| Fichier | Niveau | Au départ | Vérifié par *Check Results* | Corrigé |
| :--- | :--- | :--- | :--- | :--- |
| [`01-wpa2-access-point.pka`](wifi/01-wpa2-access-point.pka) | **CCNA** 5.9, 5.10 · guidé | niveau guidé : une borne sans mot de passe, deux portables de l'entreprise et celui d'un inconnu, tous connectés | SSID, WPA2-PSK et clé sur la borne et les deux portables ; pings réussis avec la clé, en échec sans elle | [`01-wpa2-access-point-solution.pkt`](wifi/01-wpa2-access-point-solution.pkt) · [`01-wpa2-access-point-solution.md`](wifi/01-wpa2-access-point-solution.md) |
| [`02-staff-and-guest-networks.pka`](wifi/02-staff-and-guest-networks.pka) | **CCNA** 2.1, 5.10 · guidé | niveau intermédiaire : deux bornes ouvertes et deux portables ; VLAN, sous-interfaces et DHCP prêts, mais rien ne sépare encore les invités | un VLAN, un SSID et une clé WPA2 par réseau, liste d'accès qui limite les invités à Internet ; pings permis et refusés selon le réseau | [`02-staff-and-guest-networks-solution.pkt`](wifi/02-staff-and-guest-networks-solution.pkt) · [`02-staff-and-guest-networks-solution.md`](wifi/02-staff-and-guest-networks-solution.md) |
<!-- /tp:wifi:fr -->

## English

Cisco Packet Tracer labs and activities from [slashroot.sh](https://sudo.servebeer.com/blog/reseaux/), by
GARIN Théophile.

Each activity (`.pka`) is self-contained: it opens on an instructions window, in French and English, with the
addressing table. Its *Check Results* button grades the work: a wrong or missing line shows up in the
*Assessment Items* tab, with a hint, and the *Connectivity Tests* tab gives the result of the pings. A ping may fail on
the first attempt, while the devices learn their neighbors' MAC addresses: just run the check again. The site's
articles, in French, give the explanations and the commands.

Each exercise also has its solution, to open after trying: the configured topology (`…-solution.pkt`) and the commands
to type, device by device (`…-solution.md`).

The activities (`.pka`) are saved with Packet Tracer 9.2.0, and an older version refuses to open them: use
**Packet Tracer 9.2.0** or a more recent version. Each lab's level is shown at the top of its instructions.

<!-- niveaux:en -->
### By level

Each lab carries a tag: the Cisco certification it covers a topic of, followed by the number of that topic in the official list ([CCNA 200-301 v1.1](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301-CCNA-v1.1.pdf), [CCNP ENCOR 350-401 v1.2](https://learningcontent.cisco.com/documents/marketing/exam-topics/350-401-ENCORE-v1.2.pdf), [CCNP ENARSI 300-410 v1.1](https://learningnetwork.cisco.com/s/enarsi-exam-topics)). “Former” marks a protocol that left the current exams but is still in use: CCNA 200-125, CCNA Security 210-260, CCNA Collaboration 210-060. The form follows: *guided* (the commands are given), *challenge* (only the result to achieve), *troubleshooting* (a broken network), *capstone* (a complete network). The classification is the author's and does not commit Cisco.

| Level | Labs |
| :--- | :--- |
| **CCNA** (60) | acl [01](acl/01-standard-acl.pka), [02](acl/02-extended-acl.pka), [03](acl/03-named-acls-and-vty.pka), [04](acl/04-company-policy-challenge.pka) *challenge* · basic-router-configuration [TP](basic-router-configuration/basic-router-configuration.pka) · dhcp [01](dhcp/01-dhcp-server-on-a-router.pka), [02](dhcp/02-dhcp-relay.pka), [03](dhcp/03-dhcp-for-two-vlans.pka), [04](dhcp/04-one-server-three-sites.pka) · dhcp-snooping [01](dhcp-snooping/01-rogue-dhcp-server.pka) · etherchannel [01](etherchannel/01-lacp-etherchannel-trunk.pka), [02](etherchannel/02-layer3-etherchannel.pka), [03](etherchannel/03-triangle-challenge.pka) *challenge* · floating-static-route [01](floating-static-route/01-backup-link.pka) · ipv6 [01](ipv6/01-ipv6-router-two-lans.pka), [03](ipv6/03-static-and-floating-routes.pka) · nat [01](nat/01-pat-overload.pka), [02](nat/02-static-nat-and-pat.pka), [03](nat/03-dynamic-nat-pool.pka), [04](nat/04-port-forwarding-challenge.pka) *challenge* · ntp-syslog [01](ntp-syslog/01-ntp-and-syslog.pka), [02](ntp-syslog/02-clock-hierarchy-challenge.pka) *challenge* · ospf [01](ospf/01-single-area-ospf.pka), [02](ospf/02-ospf-default-route.pka), [07](ospf/07-ring-and-path-choice.pka) · port-security [01](port-security/01-port-security-sticky.pka), [02](port-security/02-hardened-access-switch-challenge.pka) *challenge* · small-business [01](small-business/01-small-business-network.pka) *capstone*, [02](small-business/02-ccna-practice-exam.pka) *capstone* · static-routing [01](static-routing/01-two-routers.pka), [02](static-routing/02-three-routers-in-a-line.pka), [03](static-routing/03-two-sites-backup-link-internet.pka), [04](static-routing/04-four-router-ring-exercise.pka) *challenge* · stp [01](stp/01-root-bridge-and-portfast.pka), [02](stp/02-rapid-pvst-load-sharing.pka), [03](stp/03-bpdu-guard-rogue-switch.pka), [04](stp/04-square-of-switches-challenge.pka) *challenge* · subnetting [01](subnetting/01-four-equal-subnets.pka), [02](subnetting/02-vlsm.pka), [03](subnetting/03-address-plan-challenge.pka) *challenge* · switch-management [01](switch-management/01-management-svi-and-ssh.pka), [02](switch-management/02-remote-access-challenge.pka) *challenge* · tftp-backup [01](tftp-backup/01-backup-restore-upgrade.pka) · troubleshooting [01](troubleshooting/01-vlans-and-trunks.pka) *troubleshooting*, [02](troubleshooting/02-ospf.pka) *troubleshooting*, [03](troubleshooting/03-dhcp-acl-and-nat.pka) *troubleshooting*, [04](troubleshooting/04-stp-and-etherchannel.pka) *troubleshooting*, [06](troubleshooting/06-static-routing.pka) *troubleshooting*, [12](troubleshooting/12-ipv6-routing.pka) *troubleshooting*, [17](troubleshooting/17-vtp-and-switch-security.pka) *troubleshooting*, [18](troubleshooting/18-remote-management.pka) *troubleshooting*, [23](troubleshooting/23-wifi.pka) *troubleshooting* · vlans [01](vlans/01-vlans-on-one-switch.pka), [02](vlans/02-trunk-between-two-switches.pka), [03](vlans/03-inter-vlan-routing.pka), [04](vlans/04-layer3-switch-routing.pka), [05](vlans/05-three-layer-campus.pka), [06](vlans/06-three-switches-challenge.pka) *challenge* · wifi [01](wifi/01-wpa2-access-point.pka), [02](wifi/02-staff-and-guest-networks.pka) |
| **CCNP ENCOR** (18) | aaa [01](aaa/01-radius-login-with-local-fallback.pka) · bgp [01](bgp/01-ebgp-three-as.pka), [03](bgp/03-ring-of-as-challenge.pka) *challenge* · gre [01](gre/01-gre-tunnel.pka), [02](gre/02-hub-and-spoke-with-ospf.pka), [03](gre/03-tunnel-triangle-challenge.pka) *challenge* · hsrp [01](hsrp/01-hsrp-two-routers.pka), [02](hsrp/02-load-sharing-and-tracking.pka), [03](hsrp/03-layer3-switches.pka) · ipsec-vpn [01](ipsec-vpn/01-site-to-site-vpn.pka), [02](ipsec-vpn/02-gre-over-ipsec-challenge.pka) *challenge*, [03](ipsec-vpn/03-two-branches-challenge.pka) *challenge* · ipv6 [02](ipv6/02-ospfv3-three-routers.pka) · ospf [03](ospf/03-multi-area-ospf.pka), [05](ospf/05-multi-area-challenge.pka) *challenge* · small-business [03](small-business/03-redundant-campus.pka) *capstone* · troubleshooting [15](troubleshooting/15-gre-hub-and-spoke.pka) *troubleshooting*, [16](troubleshooting/16-ipsec-vpn.pka) *troubleshooting* |
| **CCNP ENARSI** (20) | bgp [02](bgp/02-dual-homed-company.pka) · dhcpv6 [01](dhcpv6/01-stateless-and-stateful-dhcpv6.pka) · eigrp [01](eigrp/01-eigrp-triangle.pka), [02](eigrp/02-authentication-and-summary.pka), [03](eigrp/03-headquarters-challenge.pka) *challenge*, [04](eigrp/04-unequal-paths.pka) · ipv6 [04](ipv6/04-ripng-and-eigrp.pka), [05](ipv6/05-ipv6-routing-challenge.pka) *challenge* · ospf [04](ospf/04-ospf-authentication.pka), [06](ospf/06-virtual-link-and-stub-area.pka) · route-redistribution [01](route-redistribution/01-rip-and-ospf.pka), [02](route-redistribution/02-eigrp-ospf-and-static.pka), [03](route-redistribution/03-three-domains-challenge.pka) *challenge* · small-business [04](small-business/04-merger-ccnp-practice.pka) *capstone* · troubleshooting [05](troubleshooting/05-hsrp-and-eigrp.pka) *troubleshooting*, [08](troubleshooting/08-eigrp-triangle.pka) *troubleshooting*, [09](troubleshooting/09-multi-area-ospf.pka) *troubleshooting*, [10](troubleshooting/10-bgp.pka) *troubleshooting*, [11](troubleshooting/11-route-redistribution.pka) *troubleshooting*, [20](troubleshooting/20-dhcpv6.pka) *troubleshooting* |
| **Former CCNA** (10) | ppp [01](ppp/01-ppp-with-chap.pka), [02](ppp/02-star-pap-and-chap-challenge.pka) *challenge* · pppoe [01](pppoe/01-pppoe-client.pka) · rip [01](rip/01-ripv2.pka), [02](rip/02-ring-and-internet-challenge.pka) *challenge* · troubleshooting [07](troubleshooting/07-rip.pka) *troubleshooting*, [13](troubleshooting/13-ppp-and-chap.pka) *troubleshooting*, [14](troubleshooting/14-pppoe.pka) *troubleshooting* · vtp [01](vtp/01-vtp-server-and-clients.pka), [02](vtp/02-transparent-switch-challenge.pka) *challenge* |
| **Former CCNA Security** (5) | asa-firewall [01](asa-firewall/01-inside-dmz-outside.pka) · troubleshooting [19](troubleshooting/19-zone-based-firewall.pka) *troubleshooting*, [22](troubleshooting/22-asa-firewall.pka) *troubleshooting* · zone-based-firewall [01](zone-based-firewall/01-zone-based-firewall.pka), [02](zone-based-firewall/02-three-zones-challenge.pka) *challenge* |
| **Former CCNA Collaboration** (2) | ip-telephony [01](ip-telephony/01-voice-vlan-and-ip-phones.pka) · troubleshooting [21](troubleshooting/21-ip-telephony.pka) *troubleshooting* |
<!-- /niveaux:en -->

### Static routing

Lesson, in French: [Comprendre le routage statique](https://sudo.servebeer.com/blog/reseaux/routage-statique/).
Cisco 2911 routers, connected with crossover cables, in four diagrams of increasing difficulty. Everything is done from
the command line: the devices' *Config* tab is locked; the routers are configured in their *CLI* tab, and the PCs keep
their command prompt for testing.

| File | Level | Diagram | Starting point | Checked by *Check Results* | Solution |
| :--- | :---- | :------ | :------------- | :------------------------- | :------- |
| [`01-two-routers.pka`](static-routing/01-two-routers.pka) | **CCNA** 3.3 · guided | 1 · two routers | devices cabled, PCs addressed, routers blank | names, interface addresses and routes of R1 and R2; ping from PC1 to PC2 | [`01-two-routers-solution.pkt`](static-routing/01-two-routers-solution.pkt) · [`01-two-routers-solution.md`](static-routing/01-two-routers-solution.md) |
| [`02-three-routers-in-a-line.pka`](static-routing/02-three-routers-in-a-line.pka) | **CCNA** 3.3 · guided | 2 · three routers in a line | diagram 1 completed, R3 and PC3 connected, PC3 addressed | R1's default route, R2's third interface and route, R3's configuration; pings between the three PCs | [`02-three-routers-in-a-line-solution.pkt`](static-routing/02-three-routers-in-a-line-solution.pkt) · [`02-three-routers-in-a-line-solution.md`](static-routing/02-three-routers-in-a-line-solution.md) |
| [`03-two-sites-backup-link-internet.pka`](static-routing/03-two-sites-backup-link-internet.pka) | **CCNA** 3.3 · guided | 3 · two sites, a backup link and the Internet | devices cabled, PCs addressed, routers blank | names, addresses and routes of the four routers, including the summary route, the route to Null0 and the floating routes; pings between the PCs and to the ISP (FAI) | [`03-two-sites-backup-link-internet-solution.pkt`](static-routing/03-two-sites-backup-link-internet-solution.pkt) · [`03-two-sites-backup-link-internet-solution.md`](static-routing/03-two-sites-backup-link-internet-solution.md) |
| [`04-four-router-ring-exercise.pka`](static-routing/04-four-router-ring-exercise.pka) | **CCNA** 3.3 · challenge | 4 · exercise, four routers in a ring | topology built, interfaces configured | the routes that have a single right answer; six pings, between the PCs and to the ISP (FAI) | [`04-four-router-ring-exercise-solution.pkt`](static-routing/04-four-router-ring-exercise-solution.pkt) · [`04-four-router-ring-exercise-solution.md`](static-routing/04-four-router-ring-exercise-solution.md) |

### Basic router configuration

Lesson, in French: [Configurer un routeur Cisco](https://sudo.servebeer.com/blog/reseaux/configuration-de-base-routeur/). Level: **CCNA** 1.6, 4.8, 5.3 · guided.

| File | Content |
| :--- | :------ |
| [`basic-router-configuration.pka`](basic-router-configuration/basic-router-configuration.pka) | activity: devices cabled, PC1 addressed, router blank; *Check Results* checks R1's configuration (name, password rules, console, interface, SSH and its key size, VTY lines, saved configuration), except the passwords, banner and description, and runs a ping from PC1 to R1 |
| [`basic-router-configuration-solution.pkt`](basic-router-configuration/basic-router-configuration-solution.pkt) | solution: R1 configured, with the example passwords (`mot_de_passe_admin` for the `admin` account, `mot_de_passe_enable` for `enable`), recalled in a note on the diagram |
| [`basic-router-configuration-solution.md`](basic-router-configuration/basic-router-configuration-solution.md) | the commands to type, to read after trying |

<!-- tp:vlans:en -->
### VLANs

Six labs of increasing difficulty: split hosts into VLANs on one switch, extend the VLANs from one switch to another over a trunk, route between the VLANs with a router (router-on-a-stick), then with a layer 3 switch and its SVIs. Then a three-layer network (access, distribution, core), and a challenge: three switches and a router, all blank. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-vlans-on-one-switch.pka`](vlans/01-vlans-on-one-switch.pka) | **CCNA** 2.1 · guided | a blank switch, four PCs in the same network | name, VLANs 10 and 20 with their names, access ports; pings: successful within a VLAN, failing between VLANs | [`01-vlans-on-one-switch-solution.pkt`](vlans/01-vlans-on-one-switch-solution.pkt) · [`01-vlans-on-one-switch-solution.md`](vlans/01-vlans-on-one-switch-solution.md) |
| [`02-trunk-between-two-switches.pka`](vlans/02-trunk-between-two-switches.pka) | **CCNA** 2.1, 2.2 · guided | two blank switches, two PCs on each | VLANs, access ports and trunk (native VLAN 99, allowed VLANs) on both switches; pings from one switch to the other in each VLAN | [`02-trunk-between-two-switches-solution.pkt`](vlans/02-trunk-between-two-switches-solution.pkt) · [`02-trunk-between-two-switches-solution.md`](vlans/02-trunk-between-two-switches-solution.md) |
| [`03-inter-vlan-routing.pka`](vlans/03-inter-vlan-routing.pka) | **CCNA** 2.1 · guided | VLANs in place on the switch, blank router | the switch's trunk, the router's 802.1Q subinterfaces; ping from one VLAN to the other | [`03-inter-vlan-routing-solution.pkt`](vlans/03-inter-vlan-routing-solution.pkt) · [`03-inter-vlan-routing-solution.md`](vlans/03-inter-vlan-routing-solution.md) |
| [`04-layer3-switch-routing.pka`](vlans/04-layer3-switch-routing.pka) | **CCNA** 2.1 · guided | a layer 3 switch, VLANs in place, no routing | `ip routing`, one addressed SVI per VLAN; pings between the three VLANs | [`04-layer3-switch-routing-solution.pkt`](vlans/04-layer3-switch-routing-solution.pkt) · [`04-layer3-switch-routing-solution.md`](vlans/04-layer3-switch-routing-solution.md) |
| [`05-three-layer-campus.pka`](vlans/05-three-layer-campus.pka) | **CCNA** 1.2, 2.1, 3.4 · guided | access and core configured, distribution switch blank | the VLANs, the trunks, the VLAN interfaces, the routed port and OSPF on DSW1; four pings: within a VLAN, from one VLAN to another, and to the server | [`05-three-layer-campus-solution.pkt`](vlans/05-three-layer-campus-solution.pkt) · [`05-three-layer-campus-solution.md`](vlans/05-three-layer-campus-solution.md) |
| [`06-three-switches-challenge.pka`](vlans/06-three-switches-challenge.pka) | **CCNA** 2.1, 2.2 · challenge | challenge level: three switches and a router, blank and cabled; four PCs addressed | the VLANs and the trunks of the three switches, the PC ports and R1's subinterfaces; three pings: within each VLAN, then from one VLAN to the other | [`06-three-switches-challenge-solution.pkt`](vlans/06-three-switches-challenge-solution.pkt) · [`06-three-switches-challenge-solution.md`](vlans/06-three-switches-challenge-solution.md) |
<!-- /tp:vlans:en -->

<!-- tp:ospf:en -->
### OSPF

Seven labs: make a three-router network learn its routes with single-area OSPF, use OSPF to advertise the default route of an edge router to the Internet, split the network into two areas joined by an area border router, then use MD5 authentication to shut out a rogue router that hijacks traffic; a challenge: areas, summary and path selection, from a list of requirements; finally, attach an isolated area with a virtual link and leave it a single route. Finally, another topology: four routers in a ring, where the path is chosen through the cost of the links. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-single-area-ospf.pka`](ospf/01-single-area-ospf.pka) | **CCNA** 3.4 · guided | three routers in a line, interfaces addressed, no routing | router IDs, `network` commands (wildcard mask, area 0), passive interfaces; pings between the three LANs | [`01-single-area-ospf-solution.pkt`](ospf/01-single-area-ospf-solution.pkt) · [`01-single-area-ospf-solution.md`](ospf/01-single-area-ospf-solution.md) |
| [`02-ospf-default-route.pka`](ospf/02-ospf-default-route.pka) | **CCNA** 3.3, 3.4 · guided | two company routers and a service provider router, interfaces addressed | OSPF on both routers, default static route, `default-information originate`; pings between the LANs and to the server | [`02-ospf-default-route-solution.pkt`](ospf/02-ospf-default-route-solution.pkt) · [`02-ospf-default-route-solution.md`](ospf/02-ospf-default-route-solution.md) |
| [`03-multi-area-ospf.pka`](ospf/03-multi-area-ospf.pka) | **CCNP ENCOR** 3.2 · guided | the three routers of lab 1, interfaces addressed, no routing | router IDs, `network` commands in area 1 or 0, passive interfaces; pings between the areas | [`03-multi-area-ospf-solution.pkt`](ospf/03-multi-area-ospf-solution.pkt) · [`03-multi-area-ospf-solution.md`](ospf/03-multi-area-ospf-solution.md) |
| [`04-ospf-authentication.pka`](ospf/04-ospf-authentication.pka) | **CCNP ENARSI** 1.10 · guided | three OSPF neighbors on the same switch, and a fourth, rogue router that hijacks a server's traffic with a false route | MD5 key and authentication on the three legitimate routers' interface; pings to the server, impossible as long as the rogue router is accepted | [`04-ospf-authentication-solution.pkt`](ospf/04-ospf-authentication-solution.pkt) · [`04-ospf-authentication-solution.md`](ospf/04-ospf-authentication-solution.md) |
| [`05-multi-area-challenge.pka`](ospf/05-multi-area-challenge.pka) | **CCNP ENCOR** 3.2 · challenge | challenge level: three routers in a triangle, addresses in place, no routing | three areas, area summary, reference bandwidth, cost of a link and passive interfaces; pings between the PCs, over the chosen path | [`05-multi-area-challenge-solution.pkt`](ospf/05-multi-area-challenge-solution.pkt) · [`05-multi-area-challenge-solution.md`](ospf/05-multi-area-challenge-solution.md) |
| [`06-virtual-link-and-stub-area.pka`](ospf/06-virtual-link-and-stub-area.pka) | **CCNP ENARSI** 1.10 · guided | advanced level: four OSPF routers, three areas and a partner; the last area does not touch area 0 and has no route | virtual link on both sides, totally stubby area; pings to the isolated area and from it to the partner | [`06-virtual-link-and-stub-area-solution.pkt`](ospf/06-virtual-link-and-stub-area-solution.pkt) · [`06-virtual-link-and-stub-area-solution.md`](ospf/06-virtual-link-and-stub-area-solution.md) |
| [`07-ring-and-path-choice.pka`](ospf/07-ring-and-path-choice.pka) | **CCNA** 3.2, 3.4 · guided | four routers in a ring, interfaces addressed, no routing | OSPF on the four routers, the point-to-point links and the cost of the slow link; three pings, between opposite and neighboring PCs | [`07-ring-and-path-choice-solution.pkt`](ospf/07-ring-and-path-choice-solution.pkt) · [`07-ring-and-path-choice-solution.md`](ospf/07-ring-and-path-choice-solution.md) |
<!-- /tp:ospf:en -->

<!-- tp:dhcp:en -->
### DHCP

Four labs: make a router the DHCP server of its local network, have a router relay DHCP requests to a server located in another network, then serve two VLANs from the same router, with one pool per VLAN. The last one puts the server at the center of a star: one router for three sites. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-dhcp-server-on-a-router.pka`](dhcp/01-dhcp-server-on-a-router.pka) | **CCNA** 4.3 · guided | an addressed router, two PCs set to DHCP, a server | excluded addresses, pool (network, default gateway, DNS server); pings from the PCs, addressed by DHCP, to the server | [`01-dhcp-server-on-a-router-solution.pkt`](dhcp/01-dhcp-server-on-a-router-solution.pkt) · [`01-dhcp-server-on-a-router-solution.md`](dhcp/01-dhcp-server-on-a-router-solution.md) |
| [`02-dhcp-relay.pka`](dhcp/02-dhcp-relay.pka) | **CCNA** 4.6 · guided | two addressed and routed routers, two PCs set to DHCP behind R1 | pool on R2, `ip helper-address` on R1; pings from the PCs, addressed through the relay, to the server | [`02-dhcp-relay-solution.pkt`](dhcp/02-dhcp-relay-solution.pkt) · [`02-dhcp-relay-solution.md`](dhcp/02-dhcp-relay-solution.md) |
| [`03-dhcp-for-two-vlans.pka`](dhcp/03-dhcp-for-two-vlans.pka) | **CCNA** 2.1, 4.3 · guided | two VLANs routed by a single router (router-on-a-stick), four PCs set to DHCP, two per VLAN | excluded addresses and pool (network, default gateway, DNS server) of each VLAN; pings between the PCs, addressed by DHCP, from one VLAN to the other and within one VLAN | [`03-dhcp-for-two-vlans-solution.pkt`](dhcp/03-dhcp-for-two-vlans-solution.pkt) · [`03-dhcp-for-two-vlans-solution.md`](dhcp/03-dhcp-for-two-vlans-solution.md) |
| [`04-one-server-three-sites.pka`](dhcp/04-one-server-three-sites.pka) | **CCNA** 4.3, 4.6 · guided | three routers in a star, addressed and routed; four PCs set to DHCP on two remote sites | the excluded addresses, the two pools of R1 and the relay of the two sites; four pings, from each PC to the server | [`04-one-server-three-sites-solution.pkt`](dhcp/04-one-server-three-sites-solution.pkt) · [`04-one-server-three-sites-solution.md`](dhcp/04-one-server-three-sites-solution.md) |
<!-- /tp:dhcp:en -->

<!-- tp:nat:en -->
### NAT

Four network address translation labs on an edge router to the Internet: a whole LAN behind a single public address (PAT); a server published at a fixed public address (static NAT), alongside PAT for the other hosts; hosts that each borrow an address from a pool of public addresses (dynamic NAT). Finally, a challenge: two web servers and a whole network behind a single address, with port forwarding. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-pat-overload.pka`](nat/01-pat-overload.pka) | **CCNA** 4.1, CCNP ENCOR 3.3 · guided | a company router and a service provider router, interfaces addressed, default route | access list, `ip nat inside` / `outside`, `overload` rule; pings from the LAN to the Internet (successful) and from the Internet to the LAN (failing) | [`01-pat-overload-solution.pkt`](nat/01-pat-overload-solution.pkt) · [`01-pat-overload-solution.md`](nat/01-pat-overload-solution.md) |
| [`02-static-nat-and-pat.pka`](nat/02-static-nat-and-pat.pka) | **CCNA** 4.1 · guided | a web server and a host in private addresses, a client on the Internet; interfaces addressed | the server's static translation, PAT for the LAN; pings to the Internet (successful) and to a private address (failing) | [`02-static-nat-and-pat-solution.pkt`](nat/02-static-nat-and-pat-solution.pkt) · [`02-static-nat-and-pat-solution.md`](nat/02-static-nat-and-pat-solution.md) |
| [`03-dynamic-nat-pool.pka`](nat/03-dynamic-nat-pool.pka) | **CCNA** 4.1 · guided | the first lab's topology; the service provider routes a 16-address public block (/28) to R1 | public address pool (`ip nat pool`), access list, `ip nat inside` / `outside`, `pool` rule; pings from the LAN to the Internet (successful) and from the Internet to the LAN (failing) | [`03-dynamic-nat-pool-solution.pkt`](nat/03-dynamic-nat-pool-solution.pkt) · [`03-dynamic-nat-pool-solution.md`](nat/03-dynamic-nat-pool-solution.md) |
| [`04-port-forwarding-challenge.pka`](nat/04-port-forwarding-challenge.pka) | **CCNA** 4.1, CCNP ENCOR 3.3 · challenge | challenge level: a LAN, two web servers and a single public address; interfaces and routes in place | the NAT sides, the list, PAT and the three port redirections; three pings: from PC1 and from WEB2 to CLIENT, which must succeed, and from CLIENT to the private address of PC1, which must fail | [`04-port-forwarding-challenge-solution.pkt`](nat/04-port-forwarding-challenge-solution.pkt) · [`04-port-forwarding-challenge-solution.md`](nat/04-port-forwarding-challenge-solution.md) |
<!-- /tp:nat:en -->

<!-- tp:acl:en -->
### ACLs

Four access control list labs on a router connecting administrators, guests and servers: a standard list, which filters on the source, placed near the destination; an extended list, which filters on protocol, source, destination and port, placed near the source; and finally named lists, one of which reserves remote access to the router for the administrators. Finally, a challenge: translate a company policy into three lists, on two routers. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-standard-acl.pka`](acl/01-standard-acl.pka) | **CCNA** 5.6 · guided | a router, three addressed networks (administrators, guests, servers) | standard list 10 (deny, then `permit any`), applied outbound towards the servers; permitted and denied pings | [`01-standard-acl-solution.pkt`](acl/01-standard-acl-solution.pkt) · [`01-standard-acl-solution.md`](acl/01-standard-acl-solution.md) |
| [`02-extended-acl.pka`](acl/02-extended-acl.pka) | **CCNA** 5.6 · guided | the same topology, two servers on the server network | extended list 100 (web and ping to one server, the rest of the network denied, `permit ip any any`), inbound on the guest side; permitted and denied pings | [`02-extended-acl-solution.pkt`](acl/02-extended-acl-solution.pkt) · [`02-extended-acl-solution.md`](acl/02-extended-acl-solution.md) |
| [`03-named-acls-and-vty.pka`](acl/03-named-acls-and-vty.pka) | **CCNA** 5.6 · guided | the same topology; Telnet already open on R1 (vty line password, `enable secret`) | named extended list GUEST-FILTER (one server denied, `permit ip any any`), inbound on the guest side; named standard list VTY-ADMIN on the vty lines (`access-class`); permitted and denied pings | [`03-named-acls-and-vty-solution.pkt`](acl/03-named-acls-and-vty-solution.pkt) · [`03-named-acls-and-vty-solution.md`](acl/03-named-acls-and-vty-solution.md) |
| [`04-company-policy-challenge.pka`](acl/04-company-policy-challenge.pka) | **CCNA** 5.6 · challenge | challenge level: administrators, guests, two servers and the Internet, behind two routers; everything is open | the three lists, their lines and their location; six pings: three allowed, three denied (including GUEST to WEB, open over http only) | [`04-company-policy-challenge-solution.pkt`](acl/04-company-policy-challenge-solution.pkt) · [`04-company-policy-challenge-solution.md`](acl/04-company-policy-challenge-solution.md) |
<!-- /tp:acl:en -->

<!-- tp:rip:en -->
### RIP

Two labs: make a three-router network learn its routes with RIP version 2, the simplest distance-vector routing protocol. Then a challenge: a ring and a way out to the Internet. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-ripv2.pka`](rip/01-ripv2.pka) | **Former CCNA** · guided | three routers in a line, interfaces addressed, no routing | `version 2`, `no auto-summary`, classful `network` commands, passive interfaces; pings between the three LANs | [`01-ripv2-solution.pkt`](rip/01-ripv2-solution.pkt) · [`01-ripv2-solution.md`](rip/01-ripv2-solution.md) |
| [`02-ring-and-internet-challenge.pka`](rip/02-ring-and-internet-challenge.pka) | **Former CCNA** · challenge | challenge level: three routers in a ring and a service provider, addresses in place, no routing | RIP on the three routers, the passive interfaces and the advertised default route; three pings, between the PCs and to the web server | [`02-ring-and-internet-challenge-solution.pkt`](rip/02-ring-and-internet-challenge-solution.pkt) · [`02-ring-and-internet-challenge-solution.md`](rip/02-ring-and-internet-challenge-solution.md) |
<!-- /tp:rip:en -->

<!-- tp:eigrp:en -->
### EIGRP

Four labs: make three routers connected in a triangle, where each network can be reached over two paths, learn their routes with EIGRP; then authenticate neighbors with MD5 and summarize four routes into one. Then a challenge: headquarters, two branches, a summary and a redistributed default route. Finally, a diamond, to use two unequal paths at once. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-eigrp-triangle.pka`](eigrp/01-eigrp-triangle.pka) | **CCNP ENARSI** 1.9 · guided | three routers in a triangle, interfaces addressed, no routing | autonomous system 10, router IDs, `network` commands with wildcard masks, passive interfaces; pings between the three LANs | [`01-eigrp-triangle-solution.pkt`](eigrp/01-eigrp-triangle-solution.pkt) · [`01-eigrp-triangle-solution.md`](eigrp/01-eigrp-triangle-solution.md) |
| [`02-authentication-and-summary.pka`](eigrp/02-authentication-and-summary.pka) | **CCNP ENARSI** 1.5, 1.9 · guided | three routers in a line, EIGRP in place: no authentication, and four routes where one would do | key chain and MD5 authentication on both sides of a link, /22 summary route; pings from end to end | [`02-authentication-and-summary-solution.pkt`](eigrp/02-authentication-and-summary-solution.pkt) · [`02-authentication-and-summary-solution.md`](eigrp/02-authentication-and-summary-solution.md) |
| [`03-headquarters-challenge.pka`](eigrp/03-headquarters-challenge.pka) | **CCNP ENARSI** 1.4, 1.5, 1.9 · challenge | challenge level: headquarters, two branches and a service provider, addresses in place, no routing | EIGRP on the three routers, R3's summary and the redistributed default route; three pings, between the branches and to the Internet | [`03-headquarters-challenge-solution.pkt`](eigrp/03-headquarters-challenge-solution.pkt) · [`03-headquarters-challenge-solution.md`](eigrp/03-headquarters-challenge-solution.md) |
| [`04-unequal-paths.pka`](eigrp/04-unequal-paths.pka) | **CCNP ENARSI** 1.9, CCNP ENCOR 3.2 · guided | four routers in a diamond, interfaces addressed, no routing | EIGRP on the four routers, the declared bandwidth of the slow link and R1's variance; two pings between PC1 and PC4, in both directions | [`04-unequal-paths-solution.pkt`](eigrp/04-unequal-paths-solution.pkt) · [`04-unequal-paths-solution.md`](eigrp/04-unequal-paths-solution.md) |
<!-- /tp:eigrp:en -->

<!-- tp:hsrp:en -->
### HSRP

Three first-hop redundancy labs: with HSRP, two routers share the PCs' gateway address, one active, the other on standby, ready to take over; then both work at once, with two groups, and each one gives way if its way out fails. Finally, the same redundancy on two Layer 3 switches, with HSRP and STP set in agreement. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-hsrp-two-routers.pka`](hsrp/01-hsrp-two-routers.pka) | **CCNP ENCOR** 3.3, CCNA 3.5 · guided | two routers on the LAN, a third one towards a server; interfaces addressed, static routes, the PCs' gateway not assigned yet | HSRP group 1: virtual address on R1 and R2, priority 110 and `preempt` on R1; pings from the PCs to the server | [`01-hsrp-two-routers-solution.pkt`](hsrp/01-hsrp-two-routers-solution.pkt) · [`01-hsrp-two-routers-solution.md`](hsrp/01-hsrp-two-routers-solution.md) |
| [`02-load-sharing-and-tracking.pka`](hsrp/02-load-sharing-and-tracking.pka) | **CCNP ENCOR** 3.3 · guided | two routers to a server, OSPF routing in place; the PCs' virtual gateways are still to be created | two crossed HSRP groups, priorities, preemption and tracking of the outgoing interface; pings from both PCs to the server | [`02-load-sharing-and-tracking-solution.pkt`](hsrp/02-load-sharing-and-tracking-solution.pkt) · [`02-load-sharing-and-tracking-solution.md`](hsrp/02-load-sharing-and-tracking-solution.md) |
| [`03-layer3-switches.pka`](hsrp/03-layer3-switches.pka) | **CCNP ENCOR** 1.1, 3.1, 3.3 · guided | two redundant Layer 3 switches, VLANs, trunks and OSPF in place; the PCs' virtual gateways remain to be created | the two HSRP groups and the STP priorities of the two switches; three pings, from the PCs to the server and between them | [`03-layer3-switches-solution.pkt`](hsrp/03-layer3-switches-solution.pkt) · [`03-layer3-switches-solution.md`](hsrp/03-layer3-switches-solution.md) |
<!-- /tp:hsrp:en -->

<!-- tp:etherchannel:en -->
### EtherChannel

Three labs: bundle the two cables between two switches into a single logical link with LACP, configured as a trunk, which STP no longer blocks and which has the bandwidth of both; then, between two Layer 3 switches, turn this link into a routed link that holds an IP address. Finally, a challenge: a triangle of double links, formed with LACP, with PAgP and without negotiation. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-lacp-etherchannel-trunk.pka`](etherchannel/01-lacp-etherchannel-trunk.pka) | **CCNA** 2.4 · guided | two switches connected by two cables, VLANs 10 and 20 and access ports in place, links between the switches not configured | group 1 with LACP (`channel-group 1 mode active`) on both links, trunk on `Port-channel1`, on both switches; pings from one switch to the other in each VLAN | [`01-lacp-etherchannel-trunk-solution.pkt`](etherchannel/01-lacp-etherchannel-trunk-solution.pkt) · [`01-lacp-etherchannel-trunk-solution.md`](etherchannel/01-lacp-etherchannel-trunk-solution.md) |
| [`02-layer3-etherchannel.pka`](etherchannel/02-layer3-etherchannel.pka) | **CCNA** 2.4 · guided | two Layer 3 switches (3560) connected by two cables, one VLAN and its default gateway on each, no routing between them | routed ports (`no switchport`) bundled with LACP, `Port-channel1`'s IP address and static route, on both switches; pings from one network to the other, both ways | [`02-layer3-etherchannel-solution.pkt`](etherchannel/02-layer3-etherchannel-solution.pkt) · [`02-layer3-etherchannel-solution.md`](etherchannel/02-layer3-etherchannel-solution.md) |
| [`03-triangle-challenge.pka`](etherchannel/03-triangle-challenge.pka) | **CCNA** 2.4, CCNP ENCOR 3.1 · challenge | challenge level: three switches in a triangle, two cables per link, VLANs and PC ports in place | the group and the mode of each port, and the three Port-channels as trunks; two pings, one per VLAN | [`03-triangle-challenge-solution.pkt`](etherchannel/03-triangle-challenge-solution.pkt) · [`03-triangle-challenge-solution.md`](etherchannel/03-triangle-challenge-solution.md) |
<!-- /tp:etherchannel:en -->

<!-- tp:stp:en -->
### STP

Four labs. On three switches connected in a triangle: choose the spanning tree root bridge and its backup root rather than letting the MAC addresses decide, and protect the host ports with PortFast and BPDU guard; then, with Rapid PVST+, which converges in a few seconds, give each VLAN its own root bridge, so that every link carries traffic. Finally, a switch plugged in without permission has become the root bridge: BPDU guard, turned on for every access port, shuts it out. And a challenge, on four switches in a square. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-root-bridge-and-portfast.pka`](stp/01-root-bridge-and-portfast.pka) | **CCNA** 2.5 · guided | three named switches in a triangle, a PC on each of the two access switches; default STP priorities, root left to chance | VLAN 1 priorities (root 4096, backup 8192), `spanning-tree portfast` and `bpduguard enable` on the PC ports; ping between the PCs | [`01-root-bridge-and-portfast-solution.pkt`](stp/01-root-bridge-and-portfast-solution.pkt) · [`01-root-bridge-and-portfast-solution.md`](stp/01-root-bridge-and-portfast-solution.md) |
| [`02-rapid-pvst-load-sharing.pka`](stp/02-rapid-pvst-load-sharing.pka) | **CCNA** 2.5 · guided | three switches in a triangle, already running Rapid PVST+, VLANs 10 and 20, trunks between the switches, two PCs per VLAN; default priorities, the same root, left to chance, for every VLAN | VLAN 10 priorities (root SW1 4096, backup SW2 8192) and VLAN 20 priorities (root SW2 4096, backup SW1 8192); a ping within each VLAN | [`02-rapid-pvst-load-sharing-solution.pkt`](stp/02-rapid-pvst-load-sharing-solution.pkt) · [`02-rapid-pvst-load-sharing-solution.md`](stp/02-rapid-pvst-load-sharing-solution.md) |
| [`03-bpdu-guard-rogue-switch.pka`](stp/03-bpdu-guard-rogue-switch.pka) | **CCNA** 2.5 · guided | two configured switches, connected by a trunk, and a third, rogue one plugged into an access port: its priority 0 made it the root bridge | `spanning-tree portfast default` and `portfast bpduguard default` on both switches; ping between the legitimate PCs, and failed ping to the host behind the rogue switch | [`03-bpdu-guard-rogue-switch-solution.pkt`](stp/03-bpdu-guard-rogue-switch-solution.pkt) · [`03-bpdu-guard-rogue-switch-solution.md`](stp/03-bpdu-guard-rogue-switch-solution.md) |
| [`04-square-of-switches-challenge.pka`](stp/04-square-of-switches-challenge.pka) | **CCNA** 2.5, CCNP ENCOR 3.1 · challenge | challenge level: four switches in a square, VLANs and trunks in place, STP left to itself | the STP priorities and the protection of the PC ports; two pings, one per VLAN | [`04-square-of-switches-challenge-solution.pkt`](stp/04-square-of-switches-challenge-solution.pkt) · [`04-square-of-switches-challenge-solution.md`](stp/04-square-of-switches-challenge-solution.md) |
<!-- /tp:stp:en -->

<!-- tp:port-security:en -->
### Port security

Two labs: protect a switch's user ports with port security, which then allows only two MAC addresses on each, kept in the configuration (sticky), and drops and reports the frames from extra addresses (restrict). Then a challenge: harden a whole access switch (ports, PortFast and BPDU guard, DHCP snooping, unused ports closed). No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-port-security-sticky.pka`](port-security/01-port-security-sticky.pka) | **CCNA** 5.7 · guided | a switch, two PCs and a server on one network, addressed; the switch's ports left at their defaults | on both PC ports: `switchport mode access`, `switchport port-security`, `maximum 2`, `mac-address sticky`, `violation restrict`; pings to the server | [`01-port-security-sticky-solution.pkt`](port-security/01-port-security-sticky-solution.pkt) · [`01-port-security-sticky-solution.md`](port-security/01-port-security-sticky-solution.md) |
| [`02-hardened-access-switch-challenge.pka`](port-security/02-hardened-access-switch-challenge.pka) | **CCNA** 2.5, 5.7 · challenge | challenge level: a blank switch, two PCs using DHCP, a router that hands out the addresses | the VLANs, port security, PortFast and BPDU guard, DHCP snooping, and three of the unused ports; two pings, from the PCs to R1 | [`02-hardened-access-switch-challenge-solution.pkt`](port-security/02-hardened-access-switch-challenge-solution.pkt) · [`02-hardened-access-switch-challenge-solution.md`](port-security/02-hardened-access-switch-challenge-solution.md) |
<!-- /tp:port-security:en -->

<!-- tp:ipv6:en -->
### IPv6

Five IPv6-only labs: address a router (global and link-local addresses) and turn on IPv6 routing between two LANs, make three routers learn their routes with OSPFv3, write static and backup routes, configure RIPng and EIGRP for IPv6, then, as a challenge, make them communicate with a way out to the Internet. As Packet Tracer cannot assess an IPv6 ping in an activity, Check Results only checks the configuration there; the instructions have the pings tested by hand. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-ipv6-router-two-lans.pka`](ipv6/01-ipv6-router-two-lans.pka) | **CCNA** 1.8, 1.9 · guided | a blank router, two PCs with IPv6 addresses only | `ipv6 unicast-routing`, global and link-local addresses, enabled interfaces; no ping (Packet Tracer cannot assess IPv6): test by hand | [`01-ipv6-router-two-lans-solution.pkt`](ipv6/01-ipv6-router-two-lans-solution.pkt) · [`01-ipv6-router-two-lans-solution.md`](ipv6/01-ipv6-router-two-lans-solution.md) |
| [`02-ospfv3-three-routers.pka`](ipv6/02-ospfv3-three-routers.pka) | **CCNP ENCOR** 3.2 · guided | three routers in a line, addressed in IPv6, no dynamic routing | OSPFv3 process and router ID, passive interfaces, `ipv6 ospf 1 area 0` on each interface; no ping (Packet Tracer cannot assess IPv6): test by hand | [`02-ospfv3-three-routers-solution.pkt`](ipv6/02-ospfv3-three-routers-solution.pkt) · [`02-ospfv3-three-routers-solution.md`](ipv6/02-ospfv3-three-routers-solution.md) |
| [`03-static-and-floating-routes.pka`](ipv6/03-static-and-floating-routes.pka) | **CCNA** 3.3 · guided | a branch connected to the head office by two links, the head office to the Internet, everything addressed in IPv6, with no route | default and network routes, link-local or global next hop, backup routes; pings to test by hand | [`03-static-and-floating-routes-solution.pkt`](ipv6/03-static-and-floating-routes-solution.pkt) · [`03-static-and-floating-routes-solution.md`](ipv6/03-static-and-floating-routes-solution.md) |
| [`04-ripng-and-eigrp.pka`](ipv6/04-ripng-and-eigrp.pka) | **CCNP ENARSI** 1.9 · guided | three routers in a line and three PCs, addressed in IPv6, no dynamic routing | RIPng on the interfaces of one side, EIGRP for IPv6 on the other (ID, `no shutdown`, passive interface); pings to test by hand | [`04-ripng-and-eigrp-solution.pkt`](ipv6/04-ripng-and-eigrp-solution.pkt) · [`04-ripng-and-eigrp-solution.md`](ipv6/04-ripng-and-eigrp-solution.md) |
| [`05-ipv6-routing-challenge.pka`](ipv6/05-ipv6-routing-challenge.pka) | **CCNP ENARSI** 1.4, 1.9 · challenge | challenge level: a RIPng network in service, a middle router and a way out to the Internet that only have their IPv6 addresses | RIPng, EIGRP for IPv6, redistribution both ways, advertised default route; pings to test by hand | [`05-ipv6-routing-challenge-solution.pkt`](ipv6/05-ipv6-routing-challenge-solution.pkt) · [`05-ipv6-routing-challenge-solution.md`](ipv6/05-ipv6-routing-challenge-solution.md) |
<!-- /tp:ipv6:en -->

<!-- tp:gre:en -->
### GRE

Three labs: connect the private networks of two sites with a GRE tunnel, across a service provider that only knows their public addresses. Then headquarters and two branches: two tunnels in a star, with OSPF running inside. Finally, a challenge: three sites in a triangle. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-gre-tunnel.pka`](gre/01-gre-tunnel.pka) | **CCNP ENCOR** 2.2 · guided | two site routers and a service provider router that does not know the private networks; interfaces addressed, default routes | `Tunnel0` interface on both routers (address, `tunnel source`, `tunnel destination`), static route to the remote LAN through the tunnel; pings between the two LANs | [`01-gre-tunnel-solution.pkt`](gre/01-gre-tunnel-solution.pkt) · [`01-gre-tunnel-solution.md`](gre/01-gre-tunnel-solution.md) |
| [`02-hub-and-spoke-with-ospf.pka`](gre/02-hub-and-spoke-with-ospf.pka) | **CCNP ENCOR** 2.2, 3.2 · guided | three sites connected to the Internet, addresses and default routes in place, no tunnel | the four tunnel ends and OSPF on the three routers; three pings, one per pair of PCs | [`02-hub-and-spoke-with-ospf-solution.pkt`](gre/02-hub-and-spoke-with-ospf-solution.pkt) · [`02-hub-and-spoke-with-ospf-solution.md`](gre/02-hub-and-spoke-with-ospf-solution.md) |
| [`03-tunnel-triangle-challenge.pka`](gre/03-tunnel-triangle-challenge.pka) | **CCNP ENCOR** 2.2, CCNP ENARSI 1.9 · challenge | challenge level: three sites connected to the Internet, addresses and default routes in place, no tunnel | the six tunnel ends and EIGRP on the three routers; three pings, one per pair of sites | [`03-tunnel-triangle-challenge-solution.pkt`](gre/03-tunnel-triangle-challenge-solution.pkt) · [`03-tunnel-triangle-challenge-solution.md`](gre/03-tunnel-triangle-challenge-solution.md) |
<!-- /tp:gre:en -->

<!-- tp:vtp:en -->
### VTP

Two labs: create the VLANs only once, on a VTP server switch, and have them propagated to two client switches over the trunks. Then a challenge: a transparent switch in the middle of the domain. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-vtp-server-and-clients.pka`](vtp/01-vtp-server-and-clients.pka) | **Former CCNA** · guided | three switches in a star, trunks and PC ports in place, VLANs missing from the central switch | VTP domain, password and mode, VLANs created on the server and received by the clients; pings within each VLAN, across the server | [`01-vtp-server-and-clients-solution.pkt`](vtp/01-vtp-server-and-clients-solution.pkt) · [`01-vtp-server-and-clients-solution.md`](vtp/01-vtp-server-and-clients-solution.md) |
| [`02-transparent-switch-challenge.pka`](vtp/02-transparent-switch-challenge.pka) | **Former CCNA**, CCNA 2.1 · challenge | challenge level: four switches connected by trunks, without VLANs or VTP | VTP domain, password and mode, the VLANs created, and those received by SW3 and SW4; two pings, one per VLAN, both going through SW2 | [`02-transparent-switch-challenge-solution.pkt`](vtp/02-transparent-switch-challenge-solution.pkt) · [`02-transparent-switch-challenge-solution.md`](vtp/02-transparent-switch-challenge-solution.md) |
<!-- /tp:vtp:en -->

<!-- tp:ntp-syslog:en -->
### NTP and syslog

Two network services labs: set a router and a switch to the time of an NTP server, timestamp their messages and gather them on a syslog server. Then a challenge: a hierarchy of clocks that authenticate each other. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-ntp-and-syslog.pka`](ntp-syslog/01-ntp-and-syslog.pka) | **CCNA** 4.2, 4.5 · guided | a router, an addressed switch, an NTP and syslog server | NTP server, time zone, timestamps, syslog server, on the router and the switch; pings to the server and the switch | [`01-ntp-and-syslog-solution.pkt`](ntp-syslog/01-ntp-and-syslog-solution.pkt) · [`01-ntp-and-syslog-solution.md`](ntp-syslog/01-ntp-and-syslog-solution.md) |
| [`02-clock-hierarchy-challenge.pka`](ntp-syslog/02-clock-hierarchy-challenge.pka) | **CCNA** 4.2, 4.5, CCNP ENCOR 3.3 · challenge | challenge level: three routers with addresses and routes, a log server, clocks that all differ | the reference clock, authentication, the clients, the time zone and the logs; two pings, from the PCs to SRV, which already succeed: NTP itself is not graded, only its configuration | [`02-clock-hierarchy-challenge-solution.pkt`](ntp-syslog/02-clock-hierarchy-challenge-solution.pkt) · [`02-clock-hierarchy-challenge-solution.md`](ntp-syslog/02-clock-hierarchy-challenge-solution.md) |
<!-- /tp:ntp-syslog:en -->

<!-- tp:bgp:en -->
### BGP

Three labs: connect three autonomous systems in a line with eBGP, as Internet operators do, the middle one carrying the routes of the other two; then connect a company to two providers, so that it stays reachable if one of them fails. Finally, a challenge: four operators in a ring. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-ebgp-three-as.pka`](bgp/01-ebgp-three-as.pka) | **CCNP ENCOR** 3.2 · guided | three routers in a line, each in its own autonomous system, interfaces addressed, no routing | each AS's BGP process (`router bgp`), router IDs, eBGP neighbors (`neighbor … remote-as`), LAN advertisement (`network … mask`); pings between the three LANs | [`01-ebgp-three-as-solution.pkt`](bgp/01-ebgp-three-as-solution.pkt) · [`01-ebgp-three-as-solution.md`](bgp/01-ebgp-three-as-solution.md) |
| [`02-dual-homed-company.pka`](bgp/02-dual-homed-company.pka) | **CCNP ENARSI** 1.11 · guided | a company and its two providers, BGP in place on their side, OSPF inside; the edge router advertises nothing | two eBGP sessions, advertisement of the company network, default route and floating route advertised into OSPF; pings between the company and the Internet | [`02-dual-homed-company-solution.pkt`](bgp/02-dual-homed-company-solution.pkt) · [`02-dual-homed-company-solution.md`](bgp/02-dual-homed-company-solution.md) |
| [`03-ring-of-as-challenge.pka`](bgp/03-ring-of-as-challenge.pka) | **CCNP ENCOR** 3.2, CCNP ENARSI 1.11 · challenge | challenge level: four routers in a ring, one AS each, addresses in place, no routing | BGP on the four routers: ID, neighbors and advertised network; three pings, between neighboring and opposite networks | [`03-ring-of-as-challenge-solution.pkt`](bgp/03-ring-of-as-challenge-solution.pkt) · [`03-ring-of-as-challenge-solution.md`](bgp/03-ring-of-as-challenge-solution.md) |
<!-- /tp:bgp:en -->

<!-- tp:switch-management:en -->
### Switch management

Two labs: give a switch a management address, reachable from another network, then open it to remote administration over SSH only, with a local account. Then a challenge: open a router and a switch to the administrator's host only, over SSH. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-management-svi-and-ssh.pka`](switch-management/01-management-svi-and-ssh.pka) | **CCNA** 4.8, 5.3 · guided | a switch with no address, an addressed router and two addressed PCs, the administrator's in another network | the switch's management address (VLAN 1 SVI) and default gateway, encrypted passwords, local account, RSA key, SSH version 2, vty lines in SSH only; pings to the switch, from the same network and from another | [`01-management-svi-and-ssh-solution.pkt`](switch-management/01-management-svi-and-ssh-solution.pkt) · [`01-management-svi-and-ssh-solution.md`](switch-management/01-management-svi-and-ssh-solution.md) |
| [`02-remote-access-challenge.pka`](switch-management/02-remote-access-challenge.pka) | **CCNA** 4.8, 5.3, 5.6, CCNP ENCOR 5.1 · challenge | challenge level: a router with its addresses, a blank switch, no password anywhere | SW1's address, the accounts, SSH, the ADMINS list and the remote lines of both devices; two pings from ADMIN, to SW1 and to USER | [`02-remote-access-challenge-solution.pkt`](switch-management/02-remote-access-challenge-solution.pkt) · [`02-remote-access-challenge-solution.md`](switch-management/02-remote-access-challenge-solution.md) |
<!-- /tp:switch-management:en -->

<!-- tp:dhcpv6:en -->
### DHCPv6

One IPv6 lab: complement a router's advertisements with DHCPv6, stateless on one LAN (DNS server and domain name only), stateful on the other (addresses included). As Packet Tracer cannot assess an IPv6 ping in an activity, Check Results checks the router's configuration and the DNS server received by each PC; the instructions have the pings tested by hand. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-stateless-and-stateful-dhcpv6.pka`](dhcpv6/01-stateless-and-stateful-dhcpv6.pka) | **CCNP ENARSI** 4.4 · guided | a router routing IPv6 between two LANs, four PCs set to automatic configuration, with no DNS server | stateless and stateful DHCPv6 pools (prefix, DNS server, domain name), O and M flags and DHCPv6 service on the interfaces, DNS server received by each PC; no ping (Packet Tracer cannot assess IPv6): test by hand | [`01-stateless-and-stateful-dhcpv6-solution.pkt`](dhcpv6/01-stateless-and-stateful-dhcpv6-solution.pkt) · [`01-stateless-and-stateful-dhcpv6-solution.md`](dhcpv6/01-stateless-and-stateful-dhcpv6-solution.md) |
<!-- /tp:dhcpv6:en -->

<!-- tp:dhcp-snooping:en -->
### DHCP snooping

One lab: a rogue DHCP server hands out a false default gateway; the switch learns to accept DHCP replies only from the port of the real server. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-rogue-dhcp-server.pka`](dhcp-snooping/01-rogue-dhcp-server.pka) | **CCNA** 5.7 · guided | a router acting as DHCP server, two DHCP PCs, and a rogue DHCP server plugged into the same switch, announcing a false default gateway | DHCP snooping on VLAN 1, trusted port towards the router, option 82 removed, rate limit on the PC ports; pings from the PCs to a server in another network, which require the right default gateway | [`01-rogue-dhcp-server-solution.pkt`](dhcp-snooping/01-rogue-dhcp-server-solution.pkt) · [`01-rogue-dhcp-server-solution.md`](dhcp-snooping/01-rogue-dhcp-server-solution.md) |
<!-- /tp:dhcp-snooping:en -->

<!-- tp:floating-static-route:en -->
### Floating static route

One lab: connect two sites over a main link and a backup link, with static routes of different administrative distances, then cut the main link and watch the backup take over. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-backup-link.pka`](floating-static-route/01-backup-link.pka) | **CCNA** 3.3 · guided | two routers connected by two links, interfaces and PCs configured, no route | each router's main route and floating route (distance 10); pings between the PCs, both ways | [`01-backup-link-solution.pkt`](floating-static-route/01-backup-link-solution.pkt) · [`01-backup-link-solution.md`](floating-static-route/01-backup-link-solution.md) |
<!-- /tp:floating-static-route:en -->

<!-- tp:ppp:en -->
### PPP and CHAP

Two labs: open a serial link between two routers, encapsulated in PPP, where each end proves its identity to the other with CHAP. Then a challenge: headquarters and two branches, one with PAP, the other with CHAP. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-ppp-with-chap.pka`](ppp/01-ppp-with-chap.pka) | **Former CCNA** · guided | two routers connected by a serial cable, local networks, PCs and static routes configured, blank serial link | address, clock rate, PPP encapsulation, CHAP authentication and neighbor's account on each side of the link; ping from one site to the other | [`01-ppp-with-chap-solution.pkt`](ppp/01-ppp-with-chap-solution.pkt) · [`01-ppp-with-chap-solution.md`](ppp/01-ppp-with-chap-solution.md) |
| [`02-star-pap-and-chap-challenge.pka`](ppp/02-star-pap-and-chap-challenge.pka) | **Former CCNA** · challenge | challenge level: three routers in a star, LANs and routes in place, serial links blank | the accounts, the addresses, PPP, PAP and CHAP on both links; three pings, from the branches to headquarters and between them | [`02-star-pap-and-chap-challenge-solution.pkt`](ppp/02-star-pap-and-chap-challenge-solution.pkt) · [`02-star-pap-and-chap-challenge-solution.md`](ppp/02-star-pap-and-chap-challenge-solution.md) |
<!-- /tp:ppp:en -->

<!-- tp:ipsec-vpn:en -->
### IPsec VPN

Three labs: connect the private networks of two sites with an encrypted tunnel, across a provider that does not know them; then, as a challenge, run OSPF between the sites inside a GRE tunnel encrypted by IPsec. Finally, a second challenge: headquarters and two branches, two tunnels on the same interface. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-site-to-site-vpn.pka`](ipsec-vpn/01-site-to-site-vpn.pka) | **CCNP ENCOR** 2.2, CCNA 5.5 · guided | two sites behind a provider, addresses and default routes configured, security license active; the private networks cannot reach each other | IKE policy, pre-shared key, transform set, ACL and crypto map of both routers; pings between the sites, both ways, impossible without the tunnel | [`01-site-to-site-vpn-solution.pkt`](ipsec-vpn/01-site-to-site-vpn-solution.pkt) · [`01-site-to-site-vpn-solution.md`](ipsec-vpn/01-site-to-site-vpn-solution.md) |
| [`02-gre-over-ipsec-challenge.pka`](ipsec-vpn/02-gre-over-ipsec-challenge.pka) | **CCNP ENCOR** 2.2 · challenge | challenge level: the same two sites, addresses and license in place, with no tunnel, no routing and no encryption | GRE tunnel, OSPF across the tunnel, IPsec encrypting GRE, on both sides; pings between the sites | [`02-gre-over-ipsec-challenge-solution.pkt`](ipsec-vpn/02-gre-over-ipsec-challenge-solution.pkt) · [`02-gre-over-ipsec-challenge-solution.md`](ipsec-vpn/02-gre-over-ipsec-challenge-solution.md) |
| [`03-two-branches-challenge.pka`](ipsec-vpn/03-two-branches-challenge.pka) | **CCNP ENCOR** 2.2, CCNA 5.5 · challenge | challenge level: three sites, addresses, routes and licenses in place, no encryption at all | the policies, the keys, the lists and the maps of the three routers; four pings, between headquarters and each branch, in both directions | [`03-two-branches-challenge-solution.pkt`](ipsec-vpn/03-two-branches-challenge-solution.pkt) · [`03-two-branches-challenge-solution.md`](ipsec-vpn/03-two-branches-challenge-solution.md) |
<!-- /tp:ipsec-vpn:en -->

<!-- tp:aaa:en -->
### AAA and RADIUS

One lab: have logins to a router checked by a central RADIUS server, with a local fallback account for the day this server stops answering. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-radius-login-with-local-fallback.pka`](aaa/01-radius-login-with-local-fallback.pka) | **CCNP ENCOR** 5.1 · guided | a router manageable over SSH but with no account, the administrator's PC and a RADIUS server already set up | local fallback account, `aaa new-model`, RADIUS server (address, port, key), `group radius local` method list; pings to the router and the server | [`01-radius-login-with-local-fallback-solution.pkt`](aaa/01-radius-login-with-local-fallback-solution.pkt) · [`01-radius-login-with-local-fallback-solution.md`](aaa/01-radius-login-with-local-fallback-solution.md) |
<!-- /tp:aaa:en -->

<!-- tp:troubleshooting:en -->
### Troubleshooting

Twenty-three labs of a different kind, about one per protocol: a network already configured, but broken, and the description of its expected state. Find four or five errors and fix them. The first five mix several topics (VLANs and trunks, OSPF, a router's services, STP and EtherChannel, HSRP and EIGRP); the next ones take one protocol at a time. The hints tell where to look, not what to type; the solution page gives, for each symptom, its cause. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-vlans-and-trunks.pka`](troubleshooting/01-vlans-and-trunks.pka) | **CCNA** 2.1, 2.2 · troubleshooting | two switches, a router and four PCs, configured with four errors, one per device | the four faulty points (a port's VLAN, a trunk's VLANs, a subinterface's tag, a PC's default gateway), with diagnostic hints; pings within a VLAN and from one VLAN to the other | [`01-vlans-and-trunks-solution.pkt`](troubleshooting/01-vlans-and-trunks-solution.pkt) · [`01-vlans-and-trunks-solution.md`](troubleshooting/01-vlans-and-trunks-solution.md) |
| [`02-ospf.pka`](troubleshooting/02-ospf.pka) | **CCNA** 3.4 · troubleshooting | three routers in a line, one PC per router, OSPF configured with four errors: no neighbor, no ping | the faulty points (interface shut down, area, hello and dead intervals, network not advertised), with diagnostic hints; one ping per pair of PCs | [`02-ospf-solution.pkt`](troubleshooting/02-ospf-solution.pkt) · [`02-ospf-solution.md`](troubleshooting/02-ospf-solution.md) |
| [`03-dhcp-acl-and-nat.pka`](troubleshooting/03-dhcp-acl-and-nat.pka) | **CCNA** 4.1, 4.3, 5.6 · troubleshooting | a router providing three services (DHCP, filtering, NAT) to two PCs and a server, configured with four errors: the PCs reach nothing | the four faulty points (the DHCP pool's default gateway, an ACL's wildcard mask, the network to translate, the outside NAT interface), with diagnostic hints; pings to the internal server and to the Internet | [`03-dhcp-acl-and-nat-solution.pkt`](troubleshooting/03-dhcp-acl-and-nat-solution.pkt) · [`03-dhcp-acl-and-nat-solution.md`](troubleshooting/03-dhcp-acl-and-nat-solution.md) |
| [`04-stp-and-etherchannel.pka`](troubleshooting/04-stp-and-etherchannel.pka) | **CCNA** 2.4, 2.5, CCNP ENCOR 3.1 · troubleshooting | three switches in a triangle, configured with four errors, only one of which shows | the faulty points (bundling protocol, a trunk's VLANs, a link left in access mode, the root bridge), with diagnostic hints; one ping per VLAN | [`04-stp-and-etherchannel-solution.pkt`](troubleshooting/04-stp-and-etherchannel-solution.pkt) · [`04-stp-and-etherchannel-solution.md`](troubleshooting/04-stp-and-etherchannel-solution.md) |
| [`05-hsrp-and-eigrp.pka`](troubleshooting/05-hsrp-and-eigrp.pka) | **CCNP ENARSI** 1.9, CCNP ENCOR 3.3 · troubleshooting | two routers as a redundant gateway and a core router, configured with four errors: no PC reaches the server | the four faulty points (HSRP version, untracked interface, passive interface, network missing from EIGRP), with diagnostic hints; pings to the server | [`05-hsrp-and-eigrp-solution.pkt`](troubleshooting/05-hsrp-and-eigrp-solution.pkt) · [`05-hsrp-and-eigrp-solution.md`](troubleshooting/05-hsrp-and-eigrp-solution.md) |
| [`06-static-routing.pka`](troubleshooting/06-static-routing.pka) | **CCNA** 3.1, 3.3 · troubleshooting | four routers in a star, three hosts, static routes with four errors, including a loop: no ping between hosts | the faulty points (next hop, mask, default route, way back), with diagnostic hints; three pings, one per pair of hosts | [`06-static-routing-solution.pkt`](troubleshooting/06-static-routing-solution.pkt) · [`06-static-routing-solution.md`](troubleshooting/06-static-routing-solution.md) |
| [`07-rip.pka`](troubleshooting/07-rip.pka) | **Former CCNA** · troubleshooting | three routers in a line, one PC per router, RIP configured with four errors: no ping between PCs | the faulty points (version, network not advertised, passive interface, automatic summarization), with diagnostic hints; three pings, one per pair of PCs | [`07-rip-solution.pkt`](troubleshooting/07-rip-solution.pkt) · [`07-rip-solution.md`](troubleshooting/07-rip-solution.md) |
| [`08-eigrp-triangle.pka`](troubleshooting/08-eigrp-triangle.pka) | **CCNP ENARSI** 1.9 · troubleshooting | three routers in a triangle, one PC per router, EIGRP authenticated on one link, with four errors: no neighbor, no ping | the faulty points (autonomous system, subnet of the link, MD5 key, network not advertised), with diagnostic hints; three pings, one per pair of PCs | [`08-eigrp-triangle-solution.pkt`](troubleshooting/08-eigrp-triangle-solution.pkt) · [`08-eigrp-triangle-solution.md`](troubleshooting/08-eigrp-triangle-solution.md) |
| [`09-multi-area-ospf.pka`](troubleshooting/09-multi-area-ospf.pka) | **CCNP ENARSI** 1.10, CCNP ENCOR 3.2 · troubleshooting | four routers, three areas including a stub one, an authenticated link, OSPF configured with four errors: no neighbor | the faulty points (mask of the link, MD5 key, stub area, network in the wrong area), with diagnostic hints; three pings, one per pair of hosts | [`09-multi-area-ospf-solution.pkt`](troubleshooting/09-multi-area-ospf-solution.pkt) · [`09-multi-area-ospf-solution.md`](troubleshooting/09-multi-area-ospf-solution.md) |
| [`10-bgp.pka`](troubleshooting/10-bgp.pka) | **CCNP ENARSI** 1.11, CCNP ENCOR 3.2 · troubleshooting | a provider and three customers, each in its own AS, BGP configured with four errors: no session | the faulty points (AS number, neighbor address, undeclared neighbor, advertised network), with diagnostic hints; three pings, one per pair of PCs | [`10-bgp-solution.pkt`](troubleshooting/10-bgp-solution.pkt) · [`10-bgp-solution.md`](troubleshooting/10-bgp-solution.md) |
| [`11-route-redistribution.pka`](troubleshooting/11-route-redistribution.pka) | **CCNP ENARSI** 1.4 · troubleshooting | an EIGRP domain and an OSPF domain connected by R2, a way out to the Internet behind R3, with four errors | the faulty points (wildcard mask, `subnets`, redistribution metric, default route not advertised), with diagnostic hints; three pings, between the PCs and to the web server | [`11-route-redistribution-solution.pkt`](troubleshooting/11-route-redistribution-solution.pkt) · [`11-route-redistribution-solution.md`](troubleshooting/11-route-redistribution-solution.md) |
| [`12-ipv6-routing.pka`](troubleshooting/12-ipv6-routing.pka) | **CCNA** 1.8, 3.3, CCNP ENCOR 3.2 · troubleshooting | three IPv6-only routers, one half with static routes, the other with OSPFv3, with four errors | the faulty points (IPv6 routing off, prefix, OSPFv3 area, interface without OSPFv3), with diagnostic hints | [`12-ipv6-routing-solution.pkt`](troubleshooting/12-ipv6-routing-solution.pkt) · [`12-ipv6-routing-solution.md`](troubleshooting/12-ipv6-routing-solution.md) |
| [`13-ppp-and-chap.pka`](troubleshooting/13-ppp-and-chap.pka) | **Former CCNA** · troubleshooting | three routers connected by two serial links, PPP and CHAP configured with four errors: both links are down | the faulty points (encapsulation, password, router name, missing account), with diagnostic hints; three pings, one per pair of hosts | [`13-ppp-and-chap-solution.pkt`](troubleshooting/13-ppp-and-chap-solution.pkt) · [`13-ppp-and-chap-solution.md`](troubleshooting/13-ppp-and-chap-solution.md) |
| [`14-pppoe.pka`](troubleshooting/14-pppoe.pka) | **Former CCNA** · troubleshooting | a customer and its provider over PPPoE, with four errors: no session, no public address, no access to the web server | the faulty points (PPPoE missing on the port, pool number, CHAP password, default route), with diagnostic hints; two pings, between PC1 and the web server, in both directions | [`14-pppoe-solution.pkt`](troubleshooting/14-pppoe-solution.pkt) · [`14-pppoe-solution.md`](troubleshooting/14-pppoe-solution.md) |
| [`15-gre-hub-and-spoke.pka`](troubleshooting/15-gre-hub-and-spoke.pka) | **CCNP ENCOR** 2.2 · troubleshooting | headquarters and two branches connected by two GRE tunnels, with four errors: the tunnels are “up”, but nothing goes through | the faulty points (destination, source and address of a tunnel, route that avoids it), with diagnostic hints; three pings, one per pair of PCs | [`15-gre-hub-and-spoke-solution.pkt`](troubleshooting/15-gre-hub-and-spoke-solution.pkt) · [`15-gre-hub-and-spoke-solution.md`](troubleshooting/15-gre-hub-and-spoke-solution.md) |
| [`16-ipsec-vpn.pka`](troubleshooting/16-ipsec-vpn.pka) | **CCNP ENCOR** 2.2, CCNA 5.5 · troubleshooting | two sites and an IPsec VPN configured with four errors: the tunnel does not come up | the faulty points (traffic to protect, map not applied, Diffie-Hellman group, shared key), with diagnostic hints; two pings between the PCs, in both directions | [`16-ipsec-vpn-solution.pkt`](troubleshooting/16-ipsec-vpn-solution.pkt) · [`16-ipsec-vpn-solution.md`](troubleshooting/16-ipsec-vpn-solution.md) |
| [`17-vtp-and-switch-security.pka`](troubleshooting/17-vtp-and-switch-security.pka) | **CCNA** 2.1, 2.2, 5.7, Former CCNA · troubleshooting | two switches, two VLANs, three PCs using DHCP, with four errors: no PC has an address | the faulty points (VTP domain, VLANs of a trunk, trusted DHCP port, number of MAC addresses), with diagnostic hints; three pings, from each PC to the server | [`17-vtp-and-switch-security-solution.pkt`](troubleshooting/17-vtp-and-switch-security-solution.pkt) · [`17-vtp-and-switch-security-solution.md`](troubleshooting/17-vtp-and-switch-security-solution.md) |
| [`18-remote-management.pka`](troubleshooting/18-remote-management.pka) | **CCNA** 4.2, 4.5, 4.8, CCNP ENCOR 5.1 · troubleshooting | a router, a switch and a RADIUS, NTP and syslog server, managed remotely, with five errors | the faulty points (switch's default gateway, vty lines, RADIUS key, NTP and syslog servers), with diagnostic hints; two pings from ADMIN, to the server and to SW1 | [`18-remote-management-solution.pkt`](troubleshooting/18-remote-management-solution.pkt) · [`18-remote-management-solution.md`](troubleshooting/18-remote-management-solution.md) |
| [`19-zone-based-firewall.pka`](troubleshooting/19-zone-based-firewall.pka) | **Former CCNA Security** · troubleshooting | a firewall router between an internal network, the Internet and a DMZ, with four errors: it blocks almost everything | the faulty points (protocol missing from a class, interface without a zone, direction of a pair, action), with diagnostic hints; five pings: three that must succeed, and two, to PC1, that must fail | [`19-zone-based-firewall-solution.pkt`](troubleshooting/19-zone-based-firewall-solution.pkt) · [`19-zone-based-firewall-solution.md`](troubleshooting/19-zone-based-firewall-solution.md) |
| [`20-dhcpv6.pka`](troubleshooting/20-dhcpv6.pka) | **CCNP ENARSI** 4.4, CCNA 1.8 · troubleshooting | a DHCPv6 router, a stateless network and a stateful one, with four errors | the faulty points (advertisement flags, DNS server, pool of an interface), with diagnostic hints | [`20-dhcpv6-solution.pkt`](troubleshooting/20-dhcpv6-solution.pkt) · [`20-dhcpv6-solution.md`](troubleshooting/20-dhcpv6-solution.md) |
| [`21-ip-telephony.pka`](troubleshooting/21-ip-telephony.pka) | **Former CCNA Collaboration**, CCNA 2.1 · troubleshooting | two IP phones, each with a PC behind it, with four errors: the PCs reach each other, the phones have no number | the faulty points (voice VLAN, option 150, service address, assigned lines), with diagnostic hints; two pings, between the PCs and to R1, which already succeed: they check that the data network stays intact | [`21-ip-telephony-solution.pkt`](troubleshooting/21-ip-telephony-solution.pkt) · [`21-ip-telephony-solution.md`](troubleshooting/21-ip-telephony-solution.md) |
| [`22-asa-firewall.pka`](troubleshooting/22-asa-firewall.pka) | **Former CCNA Security** · troubleshooting | an ASA firewall, an internal network and a DMZ, with four errors: PC1 is cut off, and the exposed server reaches PC1 | the faulty points (security level, default route, NAT of the internal network, access list not applied), with diagnostic hints; four pings: from PC1 to PC2 and WEB, which must succeed; from WEB and PC2 to PC1, which must fail | [`22-asa-firewall-solution.pkt`](troubleshooting/22-asa-firewall-solution.pkt) · [`22-asa-firewall-solution.md`](troubleshooting/22-asa-firewall-solution.md) |
| [`23-wifi.pka`](troubleshooting/23-wifi.pka) | **CCNA** 2.1, 5.10 · troubleshooting | two access points, two laptops, two VLANs, with four errors: neither laptop has access to the network | the faulty points (key, SSID, VLAN of an access point, default gateway given by DHCP), with diagnostic hints; two pings, from each laptop to WEB | [`23-wifi-solution.pkt`](troubleshooting/23-wifi-solution.pkt) · [`23-wifi-solution.md`](troubleshooting/23-wifi-solution.md) |
<!-- /tp:troubleshooting:en -->

<!-- tp:small-business:en -->
### Capstones: complete company networks

Four labs that bring the others together, from requirements rather than step-by-step instructions: the network of a small business; headquarters and a branch, CCNA exam style, starting from blank devices; a redundant campus, where a cable or a switch can fail without the hosts noticing; the merger of two companies, CCNP style, one running OSPF, the other EIGRP. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-small-business-network.pka`](small-business/01-small-business-network.pka) | **CCNA** 2.1, 3.4, 4.1, 5.6 · capstone | devices cabled and named, with no configuration; provider and servers up and running, DHCP PCs | VLANs, trunk, subinterfaces, two DHCP pools, OSPF and advertised default route, PAT, extended ACL; pings to the Internet and to the internal server, the latter denied to the guests | [`01-small-business-network-solution.pkt`](small-business/01-small-business-network-solution.pkt) · [`01-small-business-network-solution.md`](small-business/01-small-business-network-solution.md) |
| [`02-ccna-practice-exam.pka`](small-business/02-ccna-practice-exam.pka) | **CCNA** 2.1, 2.4, 2.5, 3.3, 3.4, 4.1, 4.6, 4.8, 5.6, 5.7 · capstone | capstone: headquarters and a branch, cabled, with no configuration at all; only the provider is ready | VLANs, EtherChannel, STP, port security, addressing, OSPF, DHCP and relay, NAT, ACL and SSH; five pings: four that must succeed, and one, from PC2 to SRV, that must fail | [`02-ccna-practice-exam-solution.pkt`](small-business/02-ccna-practice-exam-solution.pkt) · [`02-ccna-practice-exam-solution.md`](small-business/02-ccna-practice-exam-solution.md) |
| [`03-redundant-campus.pka`](small-business/03-redundant-campus.pka) | **CCNP ENCOR** 1.1, 3.1, 3.2, 3.3, CCNA 1.2 · capstone | capstone: a campus with two blank distribution switches; access, provider and R1's addresses in place | VLANs, trunks, EtherChannel, HSRP, STP, routed ports, OSPF, DHCP relay and server, NAT; four pings, from each PC to the web server | [`03-redundant-campus-solution.pkt`](small-business/03-redundant-campus-solution.pkt) · [`03-redundant-campus-solution.md`](small-business/03-redundant-campus-solution.md) |
| [`04-merger-ccnp-practice.pka`](small-business/04-merger-ccnp-practice.pka) | **CCNP ENARSI** 1.4, 1.5, 1.9, 1.10, 1.11, CCNP ENCOR 3.2, 3.3 · capstone | capstone: four routers in a line and a provider, interfaces addressed, no routing | two-area OSPF and its authentication, EIGRP, the summaries, redistribution, BGP and NAT; four pings: between the two companies and to the Internet, which must succeed; from the Internet to PC2, which must fail | [`04-merger-ccnp-practice-solution.pkt`](small-business/04-merger-ccnp-practice-solution.pkt) · [`04-merger-ccnp-practice-solution.md`](small-business/04-merger-ccnp-practice-solution.md) |
<!-- /tp:small-business:en -->

<!-- tp:zone-based-firewall:en -->
### Zone-based firewall

Two labs: turn a router into a firewall that follows connections. The inside network reaches the outside, which can only reply. Then a challenge: a third zone, the DMZ, for a public server. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-zone-based-firewall.pka`](zone-based-firewall/01-zone-based-firewall.pka) | **Former CCNA Security** · guided | a 2911 router, security license active, between an inside network and the outside; everything passes both ways | zones, traffic class, `inspect` policy, zone pair and interfaces; pings that succeed from the inside to the outside and fail the other way | [`01-zone-based-firewall-solution.pkt`](zone-based-firewall/01-zone-based-firewall-solution.pkt) · [`01-zone-based-firewall-solution.md`](zone-based-firewall/01-zone-based-firewall-solution.md) |
| [`02-three-zones-challenge.pka`](zone-based-firewall/02-three-zones-challenge.pka) | **Former CCNA Security** · challenge | challenge level: a router with its addresses, security license active, no filtering at all | zones, classes, policies, zone pairs and interfaces; five pings: three allowed, two, to PC1, denied | [`02-three-zones-challenge-solution.pkt`](zone-based-firewall/02-three-zones-challenge-solution.pkt) · [`02-three-zones-challenge-solution.md`](zone-based-firewall/02-three-zones-challenge-solution.md) |
<!-- /tp:zone-based-firewall:en -->

<!-- tp:ip-telephony:en -->
### IP telephony

One lab: bring two IP phones into service, in their own VLAN, with a router as the call manager; the PCs, plugged in behind them, stay in the data VLAN. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-voice-vlan-and-ip-phones.pka`](ip-telephony/01-voice-vlan-and-ip-phones.pka) | **Former CCNA Collaboration**, CCNA 2.1 · guided | a 2811 router, a switch and two IP phones, a PC plugged in behind each of them; VLANs, trunk and default gateways in place, phones with no address and no number | voice VLAN of both ports, DHCP pool and option 150, call manager (`telephony-service`) and two numbers; pings from the PCs through the phones | [`01-voice-vlan-and-ip-phones-solution.pkt`](ip-telephony/01-voice-vlan-and-ip-phones-solution.pkt) · [`01-voice-vlan-and-ip-phones-solution.md`](ip-telephony/01-voice-vlan-and-ip-phones-solution.md) |
<!-- /tp:ip-telephony:en -->

<!-- tp:route-redistribution:en -->
### Route redistribution

Three labs, from guided to challenge: make networks that do not use the same routing protocol communicate. RIP and OSPF, step by step; EIGRP, OSPF and a static route, with their metrics; then three domains and a way out to the Internet, where the instructions set the goal without giving the commands. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-rip-and-ospf.pka`](route-redistribution/01-rip-and-ospf.pka) | **CCNP ENARSI** 1.4 · guided | guided level: a RIP network and an OSPF network, both configured, joined by a router that speaks neither of them yet | RIP and OSPF on the middle router, `redistribute` both ways (`subnets`, metric); pings from one network to the other | [`01-rip-and-ospf-solution.pkt`](route-redistribution/01-rip-and-ospf-solution.pkt) · [`01-rip-and-ospf-solution.md`](route-redistribution/01-rip-and-ospf-solution.md) |
| [`02-eigrp-ospf-and-static.pka`](route-redistribution/02-eigrp-ospf-and-static.pka) | **CCNP ENARSI** 1.4 · guided | intermediate level: an EIGRP network, an OSPF network and a router with no protocol, around a router that redistributes nothing | static route, `redistribute` into EIGRP (five metric values) and into OSPF (E1 and E2 types); pings between the three networks | [`02-eigrp-ospf-and-static-solution.pkt`](route-redistribution/02-eigrp-ospf-and-static-solution.pkt) · [`02-eigrp-ospf-and-static-solution.md`](route-redistribution/02-eigrp-ospf-and-static-solution.md) |
| [`03-three-domains-challenge.pka`](route-redistribution/03-three-domains-challenge.pka) | **CCNP ENARSI** 1.4 · challenge | challenge level: three domains (EIGRP, OSPF, RIP) and a way out to the Internet; the two middle routers only have their addresses | both routers' protocols and redistributions, the default route advertised everywhere; pings from end to end and to the Internet | [`03-three-domains-challenge-solution.pkt`](route-redistribution/03-three-domains-challenge-solution.pkt) · [`03-three-domains-challenge-solution.md`](route-redistribution/03-three-domains-challenge-solution.md) |
<!-- /tp:route-redistribution:en -->

<!-- tp:subnetting:en -->
### Subnetting

Three labs, from guided to challenge, on the calculation beginners dread: cut a network into four equal parts, step by step; give each network a mask of its own size (VLSM); then work out the address plan of three sites on your own. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-four-equal-subnets.pka`](subnetting/01-four-equal-subnets.pka) | **CCNA** 1.6 · guided | guided level: a router and three PCs, cabled, with no address at all | a /24 cut into four /26s: addresses and masks of the router and the PCs, default gateways; pings between the three parts | [`01-four-equal-subnets-solution.pkt`](subnetting/01-four-equal-subnets-solution.pkt) · [`01-four-equal-subnets-solution.md`](subnetting/01-four-equal-subnets-solution.md) |
| [`02-vlsm.pka`](subnetting/02-vlsm.pka) | **CCNA** 1.6 · guided | intermediate level: two routers, three LANs of very different sizes, RIPv2 in place, no address | a /24 cut into a /25, a /26, a /27 and a /30: addresses and masks of the routers and the PCs, default gateways; pings between the three LANs | [`02-vlsm-solution.pkt`](subnetting/02-vlsm-solution.pkt) · [`02-vlsm-solution.md`](subnetting/02-vlsm-solution.md) |
| [`03-address-plan-challenge.pka`](subnetting/03-address-plan-challenge.pka) | **CCNA** 1.6 · challenge | challenge level: three sites, six networks to carve out of a /22, RIPv2 in place, no address | the whole plan, from /23 to /30: addresses and masks of three routers and four PCs, default gateways; pings between the sites | [`03-address-plan-challenge-solution.pkt`](subnetting/03-address-plan-challenge-solution.pkt) · [`03-address-plan-challenge-solution.md`](subnetting/03-address-plan-challenge-solution.md) |
<!-- /tp:subnetting:en -->

<!-- tp:pppoe:en -->
### PPPoE

One lab: open a PPPoE session to a service provider, as behind an ADSL or fiber modem, and receive an address from it. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-pppoe-client.pka`](pppoe/01-pppoe-client.pka) | **Former CCNA** · guided | a customer and its service provider, already configured; R1 only has its local network | `Dialer1` interface (PPP, negotiated address, MTU, CHAP credentials), `pppoe-client` on the physical port, default route; pings to the Internet, both ways | [`01-pppoe-client-solution.pkt`](pppoe/01-pppoe-client-solution.pkt) · [`01-pppoe-client-solution.md`](pppoe/01-pppoe-client-solution.md) |
<!-- /tp:pppoe:en -->

<!-- tp:tftp-backup:en -->
### Backup and upgrade with TFTP

One lab about a router's life: back up its configuration on a TFTP server, restore that of a replaced router, and install a new version of IOS. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-backup-restore-upgrade.pka`](tftp-backup/01-backup-restore-upgrade.pka) | **CCNA** 4.9 · guided | a router in service that was never backed up, a new router replacing another one, and a TFTP server holding the former one's configuration | backup on the server, restored configuration, interface turned back on, IOS image copied and selected at startup; pings to the restored network | [`01-backup-restore-upgrade-solution.pkt`](tftp-backup/01-backup-restore-upgrade-solution.pkt) · [`01-backup-restore-upgrade-solution.md`](tftp-backup/01-backup-restore-upgrade-solution.md) |
<!-- /tp:tftp-backup:en -->

<!-- tp:asa-firewall:en -->
### ASA firewall

One lab on the device made for the job: a Cisco ASA 5506-X separates an inside network, a DMZ and the Internet, and only lets visits to the Web site in. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Everything is done from the command line, the *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-inside-dmz-outside.pka`](asa-firewall/01-inside-dmz-outside.pka) | **Former CCNA Security** · guided | a blank ASA 5506-X between an inside workstation, a Web server and the Internet | three zones and their levels, default route, dynamic and static object NAT, access list, inspection; pings allowed or refused depending on the zone | [`01-inside-dmz-outside-solution.pkt`](asa-firewall/01-inside-dmz-outside-solution.pkt) · [`01-inside-dmz-outside-solution.md`](asa-firewall/01-inside-dmz-outside-solution.md) |
<!-- /tp:asa-firewall:en -->

<!-- tp:wifi:en -->
### Wi-Fi

Two labs: secure an access point open to everyone with WPA2, step by step; then give guests a wireless network of their own, separated from the staff's by a VLAN and a filter. No article on the site for this topic: each activity's instructions and its solution page are self-contained. Access points and laptops are set up in their windows; the router and the switch, from the command line, their *Config* tab being locked.

| File | Level | Starting point | Checked by *Check Results* | Solution |
| :--- | :--- | :--- | :--- | :--- |
| [`01-wpa2-access-point.pka`](wifi/01-wpa2-access-point.pka) | **CCNA** 5.9, 5.10 · guided | guided level: an access point with no password, two company laptops and a stranger's, all connected | SSID, WPA2-PSK and key on the access point and both laptops; pings that succeed with the key and fail without it | [`01-wpa2-access-point-solution.pkt`](wifi/01-wpa2-access-point-solution.pkt) · [`01-wpa2-access-point-solution.md`](wifi/01-wpa2-access-point-solution.md) |
| [`02-staff-and-guest-networks.pka`](wifi/02-staff-and-guest-networks.pka) | **CCNA** 2.1, 5.10 · guided | intermediate level: two open access points and two laptops; VLANs, subinterfaces and DHCP are ready, but nothing separates the guests yet | one VLAN, one SSID and one WPA2 key per network, access list limiting guests to the Internet; pings allowed or refused depending on the network | [`02-staff-and-guest-networks-solution.pkt`](wifi/02-staff-and-guest-networks-solution.pkt) · [`02-staff-and-guest-networks-solution.md`](wifi/02-staff-and-guest-networks-solution.md) |
<!-- /tp:wifi:en -->
