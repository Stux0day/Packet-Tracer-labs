# Packet-Tracer-labs

Maquettes et activités Cisco Packet Tracer des articles réseau de
[slashroot.sh](https://sudo.servebeer.com/blog/reseaux/). Chaque fichier accompagne un article, qui en donne
l'énoncé, les commandes et les explications.

Les fichiers sont enregistrés avec **Packet Tracer 9.0.1** : une version plus ancienne refuse de les ouvrir.

## Routage statique

Article : [Comprendre le routage statique](https://sudo.servebeer.com/blog/reseaux/routage-statique/). Des
routeurs Cisco 2911, reliés par des câbles croisés, en quatre schémas de difficulté croissante.

| Fichier | Schéma | Au départ | Vérifié par *Check Results* |
| :------ | :----- | :-------- | :-------------------------- |
| [`routage-schema1-depart.pka`](routage-statique/routage-schema1-depart.pka) | 1 · deux routeurs | appareils câblés, PC adressés, routeurs vierges | noms, adresses d'interface et routes de R1 et R2 ; ping de PC1 vers PC2 |
| [`routage-schema2-depart.pka`](routage-statique/routage-schema2-depart.pka) | 2 · trois routeurs en ligne | le schéma 1 terminé, R3 et PC3 branchés, PC3 adressé | route par défaut de R1, troisième interface et route de R2, configuration de R3 ; pings entre les trois PC |
| [`routage-schema3-depart.pka`](routage-statique/routage-schema3-depart.pka) | 3 · deux sites, un lien de secours et Internet | appareils câblés, PC adressés, routeurs vierges | noms, adresses et routes des quatre routeurs, route résumée, route vers Null0 et routes flottantes comprises ; pings entre les PC et vers le FAI |
| [`routage-schema4-exercice.pka`](routage-statique/routage-schema4-exercice.pka) | 4 · exercice, quatre routeurs en anneau | maquette montée, interfaces configurées | les routes dont la solution est unique ; six pings, entre les PC et vers le FAI |

Ce sont des activités : elles s'ouvrent sur une fenêtre de consignes, dont le bouton *Check Results* évalue le
travail. Une ligne fausse ou absente s'affiche dans l'onglet *Assessment Items*, avec un indice. Un ping peut
échouer au premier essai, le temps que les appareils découvrent les adresses MAC de leurs voisins : on relance
alors la vérification.

## Configuration de base d'un routeur

Article : [Configurer un routeur Cisco](https://sudo.servebeer.com/blog/reseaux/configuration-de-base-routeur/).

| Fichier | Contenu |
| :------ | :------ |
| [`configurer-routeur-depart.pkt`](configuration-de-base-routeur/configurer-routeur-depart.pkt) | maquette montée : appareils câblés, PC1 adressé, routeur vierge |
| [`configurer-routeur-corrige.pkt`](configuration-de-base-routeur/configurer-routeur-corrige.pkt) | R1 configuré comme à la fin de l'article, avec les mots de passe des exemples (`mot_de_passe_admin` pour le compte `admin`, `mot_de_passe_enable` pour `enable`) |
