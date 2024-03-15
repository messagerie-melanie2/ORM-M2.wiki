[Retour doc ORM](https://github.com/messagerie-melanie2/ORM-M2/wiki) | [Retour doc Webmail](https://forge.dgfip.finances.rie.gouv.fr/dinsic/mce/doc/-/wikis/home)

Actuellement seules les bases de données PostgreSQL sont supportées par l'ORM et le schéma SQL.

## Initialisation de la base

L'initialisation de la base de données doit se fait avec le fichier [initial.sql](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/melanie2.initial.sql) disponible dans le dossier [schema/](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/)

## Mise à jour de la base

Des mises à jour de la base de données peuvent avoir lieu au fil des mises à jour de l'ORM. Ces mises à jour sont trouvables dans le dossier [schema/updates/](https://github.com/messagerie-melanie2/ORM-M2/tree/master/updates/)

## Liste des mises à jour

* [06-06-2022](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20220606.sql) Ajout d'un champ "version" dans les événements correspondant à la version du schéma pour simplifier les évolutions futures
* [24-02-2022](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20220224.sql) Ajout de la table pour la gestion des notifications dans le Bureau Numérique
* [14-12-2021](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20211214.sql) Ajout des trois index manquant pour les tables kronolith_sync, turba_sync et nag_sync (tables de synchronisation des événements, contacts et tâches)
* [07-12-2021](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20211207.sql) Ajouter les table News, NewsShare et Rss pour la gestion des informations dans le Bureau Numérique
* [08-04-2021](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20210408.sql) Ajout d'un index sur le tri des espaces de travail pour le Bureau Numérique
* [28-03-2021](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20210328.sql) Ajout d'un index sur le realuid d'un événement pour optimiser les requêtes
* [18-02-2021](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20210218.sql) Création des tables dédiés aux espaces de travail du Bureau Numérique
* [21-09-2020](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20200921.sql) Optimisations des triggers de synchronisation
* [24-09-2018](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20180924.sql) Création d'une table sync et d'un trigger pour la table des contacts (turba)
* [28-03-2018](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20180328.sql) Passage du champ event_id de 32 à 64 caractères dans la table des événements
* [02-10-2017](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20171002.sql) Création de nouveaux champs pour les événements
* [20-04-2017](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20170420.sql) Création des tables pamela_mailcount et pamela_tentativescnx pour la protection du brute force et de l'émission en masse
* [06-04-2017](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20170406.sql) Création des tables de sync et des triggers pour les événements et les tâches
* [01-03-2017](https://github.com/messagerie-melanie2/ORM-M2/tree/master/schema/updates/20170301.sql) Ajout d'une colonne sync pour les conteneurs

## Informations sur le schéma

Voici la liste des tables utilisées pour la MCE :

* **horde_datatree** : Liste les conteneurs de l'utilisateur `user_uid`. L'identifiant du conteneur est `datatree_name`. Les trois group_uid possibles sont `horde.shares.kronolith` pour les calendriers, `horde.shares.turba` pour les carnets d'adresses et `horde.shares.nag` pour les listes de tâches.
* **horde_datatree_attributes** : Attributs supplémentaires pour les conteneurs, le lien se fait sur `datatree_id`. Les attributs sont le nom `name`, le propriétaire `owner` (non utilisé par les outils actuellement) et les partages : `perm_users` et `perm_groups`. Pour les groupes, un script php permet de lister les membres et de générer une entrée `perm_usersfg` (from group) qui est utilisée par les outils MCE.
* **horde_histories** : Historique des actions sur une entrée de la base de données, pour un événement `kronolith`, un contact `turba` ou une tâche `nag`. Permet de savoir qui et quand l'entrée a été créée `add`, supprimée `delete` et sa dernière modification `modify`.
* **horde_prefs** : Préférences de l'utilisateur communes pour les applications de la MCE. Permet de définir le calendrier/carnet d'adresses/liste de tâches par défaut, les étiquettes, les catégories, ...
* **horde_vfs** : Virtual File System pour le stockage des pièces jointes dans les rendez-vous. Le lien se fait sur le `vfs_path` qui pointe sur le créateur et l'uid d'un événement.
* **kronolith_events** : Stockage des événements.
* **kronolith_sync** : Informations de synchronisation pour les événements (permet de synchroniser les derniers changements depuis un token donné). Utilisée par le serveur CalDAV via la mécanique SyncToken et par le serveur Z-Push.
* **lightning_attributes** : Attributs supplémentaires pour un événement, utilisé principalement par le serveur CalDAV. Cette table doit disparaitre à terme (remplacée par `event_properties_json` de la table `kronolith_events`).
* **nag_sync** : Informations de synchronisation pour les tâches (permet de synchroniser les derniers changements depuis un token donné). Utilisée par le serveur CalDAV via la mécanique SyncToken et par le serveur Z-Push.
* **nag_tasks** : Stockage des tâches.
* **turba_objects** : Stockage des contacts.
* **turba_sync** : Informations de synchronisation pour les contacts (permet de synchroniser les derniers changements depuis un token donné). Utilisée par le serveur CalDAV via la mécanique SyncToken et par le serveur Z-Push.