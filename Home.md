[Retour doc Webmail](https://github.com/messagerie-melanie2/Roundcube-Mel/wiki)

# Documentation

Pages de documentation sur la base de données MCE et l'ORM

## Base de données MCE

Cette base de données stocke toutes les données d'agendas, carnets d'adresses et listes de tâches des utilisateurs. Toutes les applications MCE souhaitant accéder à ces données utilisent l'ORM.

Actuellement seules les bases de données PostgreSQL sont supportées par l'ORM et le schéma SQL.

### Initialisation

La documentation d'initialisation de la base de données [se trouve ici](Initialisation-de-la-base-de-données-de-l'ORM)

## ORM

## A quoi ça sert

Cette lib ORM permet aux applications Web de la MCE (Roundcube, SabreDAV, Z-Push, Pacome, ...) 
d'accéder de manière uniforme aux données d'Agendas, de Contacts et de Tâches depuis la base de données MCE. 
Il y a plusieurs intérets à utiliser cette librairie plutôt que de lire les données directement depuis la base (que ce soit en SQL, via Doctrine ou un autre ORM) :
*  Les applications n'ont pas à connaitre le schéma de données (qui peut évoluer) et peuvent, de fait, être intégrées très facilement dans le système
*  Actuellement nous utilisons une base de données PostgreSQL, mais nous pourrions évoluer vers du MariaDB ou du MongoDB (ou autre) sans jamais avoir a modifier les applications
*  Le format des données peut être complexe, tout le traitement étant fait sur l'ORM, l'utilisation des données côté applicatif est simplifié au maximum
*  L'ORM sert également à lire l'annuaire LDAP, avec à terme, un point d'entrée unique de l'ORM pour tous les annuaires des différents ministères (pour simplifier également la lecture des données dans les applications)

### Installation

Désormais l'installation de l'ORM n'est plus nécessaire car cette librairie est directement intégrée dans tous les projets MCE qui l'utilisent. 

Néanmois, si besoin la documentation d'installation [se trouve ici](Installation-de-la-lib-ORM)

### Configuration

La configuration de l'ORM permet de configurer les accès à la base de données MCE et à l'annuaire LDAP. La documentation de configuration [se trouve ici](Configuration-de-la-lib-ORM-0.6)

### Changelog

Le changelog complet des versions de l'ORM est [disponible ici](https://github.com/messagerie-melanie2/ORM-M2/blob/master/CHANGELOG.md)

### Développement

La documentation pour l'utilisation de l'ORM en développement [se trouve ici](Utilisation-de-l'ORM-dans-une-application)