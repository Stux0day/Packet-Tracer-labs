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

Chaque exercice a aussi son corrigé, à ouvrir après avoir cherché : la maquette configurée (`…-corrige.pkt`) et les
commandes à taper, routeur par routeur (`…-solution.md`).

Les fichiers sont enregistrés avec **Packet Tracer 9.0.1** : une version plus ancienne refuse de les ouvrir.

### Routage statique

Cours : [Comprendre le routage statique](https://sudo.servebeer.com/blog/reseaux/routage-statique/). Des routeurs
Cisco 2911, reliés par des câbles croisés, en quatre schémas de difficulté croissante. Tout se fait en ligne de
commande : l'onglet *Config* des appareils est verrouillé ; les routeurs se configurent dans leur onglet *CLI*, et les
PC gardent leur invite de commandes pour tester.

| Fichier | Schéma | Au départ | Vérifié par *Check Results* | Corrigé |
| :------ | :----- | :-------- | :-------------------------- | :------ |
| [`routage-schema1-depart.pka`](routage-statique/routage-schema1-depart.pka) | 1 · deux routeurs | appareils câblés, PC adressés, routeurs vierges | noms, adresses d'interface et routes de R1 et R2 ; ping de PC1 vers PC2 | [`routage-schema1-corrige.pkt`](routage-statique/routage-schema1-corrige.pkt) · [`routage-schema1-solution.md`](routage-statique/routage-schema1-solution.md) |
| [`routage-schema2-depart.pka`](routage-statique/routage-schema2-depart.pka) | 2 · trois routeurs en ligne | le schéma 1 terminé, R3 et PC3 branchés, PC3 adressé | route par défaut de R1, troisième interface et route de R2, configuration de R3 ; pings entre les trois PC | [`routage-schema2-corrige.pkt`](routage-statique/routage-schema2-corrige.pkt) · [`routage-schema2-solution.md`](routage-statique/routage-schema2-solution.md) |
| [`routage-schema3-depart.pka`](routage-statique/routage-schema3-depart.pka) | 3 · deux sites, un lien de secours et Internet | appareils câblés, PC adressés, routeurs vierges | noms, adresses et routes des quatre routeurs, route résumée, route vers Null0 et routes flottantes comprises ; pings entre les PC et vers le FAI | [`routage-schema3-corrige.pkt`](routage-statique/routage-schema3-corrige.pkt) · [`routage-schema3-solution.md`](routage-statique/routage-schema3-solution.md) |
| [`routage-schema4-exercice.pka`](routage-statique/routage-schema4-exercice.pka) | 4 · exercice, quatre routeurs en anneau | maquette montée, interfaces configurées | les routes dont la solution est unique ; six pings, entre les PC et vers le FAI | [`routage-schema4-corrige.pkt`](routage-statique/routage-schema4-corrige.pkt) · [`routage-schema4-solution.md`](routage-statique/routage-schema4-solution.md) |

### Configuration de base d'un routeur

Cours : [Configurer un routeur Cisco](https://sudo.servebeer.com/blog/reseaux/configuration-de-base-routeur/).

| Fichier | Contenu |
| :------ | :------ |
| [`configurer-routeur-depart.pka`](configuration-de-base-routeur/configurer-routeur-depart.pka) | activité : appareils câblés, PC1 adressé, routeur vierge ; *Check Results* contrôle la configuration de R1 (nom, règles des mots de passe, console, interface, SSH et taille de sa clé, lignes VTY, enregistrement de la configuration), hors mots de passe, bannière et description, et lance un ping de PC1 vers R1 |
| [`configurer-routeur-corrige.pkt`](configuration-de-base-routeur/configurer-routeur-corrige.pkt) | corrigé : R1 configuré, avec les mots de passe des exemples (`mot_de_passe_admin` pour le compte `admin`, `mot_de_passe_enable` pour `enable`), rappelés dans une note sur le schéma |
| [`configurer-routeur-solution.md`](configuration-de-base-routeur/configurer-routeur-solution.md) | les commandes à taper, à lire après avoir cherché |

## English

Cisco Packet Tracer labs and activities from [slashroot.sh](https://sudo.servebeer.com/blog/reseaux/), by
GARIN Théophile.

Each activity (`.pka`) is self-contained: it opens on an instructions window, in French and English, with the
addressing table. Its *Check Results* button grades the work: a wrong or missing line shows up in the
*Assessment Items* tab, with a hint, and the *Connectivity Tests* tab gives the result of the pings. A ping may fail on
the first attempt, while the devices learn their neighbors' MAC addresses: just run the check again. The site's
articles, in French, give the explanations and the commands.

Each exercise also has its solution, to open after trying: the configured topology (`…-corrige.pkt`) and the commands
to type, router by router (`…-solution.md`).

The files are saved with **Packet Tracer 9.0.1**: older versions refuse to open them.

### Static routing

Lesson, in French: [Comprendre le routage statique](https://sudo.servebeer.com/blog/reseaux/routage-statique/).
Cisco 2911 routers, connected with crossover cables, in four diagrams of increasing difficulty. Everything is done from
the command line: the devices' *Config* tab is locked; the routers are configured in their *CLI* tab, and the PCs keep
their command prompt for testing.

| File | Diagram | Starting point | Checked by *Check Results* | Solution |
| :--- | :------ | :------------- | :------------------------- | :------- |
| [`routage-schema1-depart.pka`](routage-statique/routage-schema1-depart.pka) | 1 · two routers | devices cabled, PCs addressed, routers blank | names, interface addresses and routes of R1 and R2; ping from PC1 to PC2 | [`routage-schema1-corrige.pkt`](routage-statique/routage-schema1-corrige.pkt) · [`routage-schema1-solution.md`](routage-statique/routage-schema1-solution.md) |
| [`routage-schema2-depart.pka`](routage-statique/routage-schema2-depart.pka) | 2 · three routers in a line | diagram 1 completed, R3 and PC3 connected, PC3 addressed | R1's default route, R2's third interface and route, R3's configuration; pings between the three PCs | [`routage-schema2-corrige.pkt`](routage-statique/routage-schema2-corrige.pkt) · [`routage-schema2-solution.md`](routage-statique/routage-schema2-solution.md) |
| [`routage-schema3-depart.pka`](routage-statique/routage-schema3-depart.pka) | 3 · two sites, a backup link and the Internet | devices cabled, PCs addressed, routers blank | names, addresses and routes of the four routers, including the summary route, the route to Null0 and the floating routes; pings between the PCs and to the ISP (FAI) | [`routage-schema3-corrige.pkt`](routage-statique/routage-schema3-corrige.pkt) · [`routage-schema3-solution.md`](routage-statique/routage-schema3-solution.md) |
| [`routage-schema4-exercice.pka`](routage-statique/routage-schema4-exercice.pka) | 4 · exercise, four routers in a ring | topology built, interfaces configured | the routes that have a single right answer; six pings, between the PCs and to the ISP (FAI) | [`routage-schema4-corrige.pkt`](routage-statique/routage-schema4-corrige.pkt) · [`routage-schema4-solution.md`](routage-statique/routage-schema4-solution.md) |

### Basic router configuration

Lesson, in French: [Configurer un routeur Cisco](https://sudo.servebeer.com/blog/reseaux/configuration-de-base-routeur/).

| File | Content |
| :--- | :------ |
| [`configurer-routeur-depart.pka`](configuration-de-base-routeur/configurer-routeur-depart.pka) | activity: devices cabled, PC1 addressed, router blank; *Check Results* checks R1's configuration (name, password rules, console, interface, SSH and its key size, VTY lines, saved configuration), except the passwords, banner and description, and runs a ping from PC1 to R1 |
| [`configurer-routeur-corrige.pkt`](configuration-de-base-routeur/configurer-routeur-corrige.pkt) | solution: R1 configured, with the example passwords (`mot_de_passe_admin` for the `admin` account, `mot_de_passe_enable` for `enable`), recalled in a note on the diagram |
| [`configurer-routeur-solution.md`](configuration-de-base-routeur/configurer-routeur-solution.md) | the commands to type, to read after trying |
