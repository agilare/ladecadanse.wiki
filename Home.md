- 1.2 : janvier 2026
- 1.1 : novembre 2025
- 1.0 : avril 2025

# Fonctionnement de l'application

Bientôt... en attendant je peux vous envoyer le guide administrateur, qui explique cela brièvement; [contactez-moi](https://www.ladecadanse.ch/misc/contacteznous.php)

# Développement

## Organisation

Depuis 2003 les fonctionnalités et la maintenance ont été principalement réalisées par le créateur de l'application, avec l'aide ponctuelle et louable de tiers (pull requests, discussions...) Ce travail est fait de manière épisodique, selon la disponibilité (et la motivation) de son principal contributeur.

![agilare's Commits](https://github.com/user-attachments/assets/7ab79b22-e03f-4f97-bd2c-8187668e7c98)

En général j'essaie de maintenir le code à jour selon les évolutions de ses dépendances et l'entretien de base requis; ça se concrétise avec 2-3 versions par an, bien qu'il arrive que certaines périodes me permettent de faire plus de mises à jour et/ou des développements plus importants.

Quand une nouvelle release se profile :
1. je fais les tests manuels et [automatiques](https://github.com/agilare/ladecadanse/blob/master/CONTRIBUTING.md#tests) usuels 
2. si les changements qui ont une qualité satisfaisante ils sont envoyés sur le dépôt princial en ligne (GithHub) dans la branche `master`, avec le `CHANGELOG.md` à jour
3. après un certain délai, un moment opportun est trouvé pour déployer ce code sur l'instance actuelle [www.ladecadanse.ch](https://www.ladecadanse.ch), à l'aide de [Git-ftp](https://github.com/agilare/ladecadanse/tree/master?tab=readme-ov-file#avec-git-ftp)
4. des hotfixes peuvent suivre peu après

Il peut y avoir également des déploiements de commits avant que ces derniers soient officilement dans une version : bugfixes, tests...

Ce travail étant actuellement accompli par pratiquement une seule personne, de l'[aide est bienvenue](https://github.com/agilare/ladecadanse/blob/master/CONTRIBUTING.md)

### Workflow des branches
- `master` : déployé une fois vérifié et testé
- (bientôt) `develop` : branche de travail, mergée dans `master` quand sa qualité est suffisante - déploiement auto. sur [staging](https://staging.ladecadanse.ch/)

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%

gitGraph
       commit
       commit
       branch develop
       commit
       commit
       commit
       checkout master
       commit
       commit
       merge develop
       commit
       commit id: "Normal" tag: "v3.5.6"
```

### Versioning 
- x.x.1 : fixes, nettoyage, petites améliorations, mises à jour...
- x.1 : idem x.x.1 + refactorings & fonctionnalités significatifs

### Gestion du code

PHP
- dépendances : avec [Composer](https://getcomposer.org/)
- analyse 
	- adaptation aux nouvelles versions : [PHPCompatibility](https://github.com/PHPCompatibility/PHPCompatibility), [Rector](https://getrector.com/), manuelle
	- qualité, erreurs : [PHPStan](https://phpstan.org/), [Psalm](https://psalm.dev/), [PHPCS](https://github.com/squizlabs/PHP_CodeSniffer)
- tests : E2E avec [Selenium IDE](https://www.selenium.dev/selenium-ide/), API avec [Codeception](https://codeception.com/)

JavaScript
- dépendances : manuelle
- (bientôt) analyse (erreurs, qualité) : [ESLint](https://eslint.org/)

# Architecture

## Répartition et utilisation des fichiers

### Répartition : répertoires

```
.
├── admin --------- pages du backoffice (accès privé)
├── app  ---------- configuration et amorçage de l'application
├── articles ------ pages de contenu
├── docker
├── event --------- module métier
├── librairies ---- moteur du site, classes utilitaires et un peu de métier (sécurité, formulaires, base de données, dates, texte...)
├── lieu ---------- module métier
├── misc
├── resources
├── organisateur -- module métier
├── tests 
├── var 
└── web ----------- annexe des pages
    ├── content --- contenu interne 
    ├── css 
    ├── interface - icônes
    ├── js
    └── uploads --- contenu externe
```

Les répertoires `var/`, `docker/`, `resources/`, `tests/` contiennent les fichiers de "travail" (exploitation et développement).

Les pages du site (avec une page = un script php) sont regroupées en "modules" dans des répertoires : `admin`, `events`, etc. Celles qui n'y sont pas encore sont encore anciennes et doivent être nettoyées (les formulaires, les pages `user-`).

Chacun de ces modules a en général quelques pages de consultation (publiques) et d'autres d'édition (front-office pour les membres). Quelques fichiers, débutant avec `_` sont des morceaux de page réutilisés dans plusieures pages (`_header.inc.php`, etc)

### Utilisation : construction d'une page
Une page standard débute avec `bootstrap.php` qui : 
- inclus les valeurs d'environnement `app/.env` : statut de l'app, clés d'accès aux services
- appelle l'autoload
- définit la configuration `app/config.php` : données utiles pour le métier (agenda, catégories, régions, status, navigation) et paramètres de l'infra (dates, stockage fichiers)
- crée les objets services communs (session, logger, connexions DB, templating...) qui sont largement utilisés
	
La plupart des pages, en HTML, inclueront en plus ces morceaux de page :
- `_header.inc.php` : css, etc. Des balises courantes du `<head>` peuvent être personnalisées pour chaque page en affectant les variables `$page_titre $page_description $extra_css`;
- `_footer.inc.php` : charge et setup des services JS internes et externes

Les classes de `librairies/` seront chargées et instanciées selon le type de page affichée (navigation, formulaire...) et le métier (événements, lieux, utilisateurs...).

## Résumé conceptuel

La décadanse est une application de forme assez classique, consistant en une base de données d'éléments de la vie culturelle d'une région, présentés avec une navigation et des outils d'administration de base

### Liste d'items 
Liste avec filtre et tri prédéfini, avec ou sans navigation, comme dans : 
- les pages agenda, lieux, organisateurs; et dans l'admin : événements, utilisateurs 
- l'API, les RSS

en tant que contenu principal ou secondaire de la page.

L'utilisateur consulte des **items** : events, lieux, organisateurs, users; avec lesquelles il **navigue** en
  - filtrant : selon le jour/la semaine (events), des mots-clés (recherche), une région, une categorie, un offset (pagination)
  - triant : les derniers, par heure
- effectuant des **actions** sur celles-ci (dans l'admin, outil pour remplacer plusieurs events)

### Item (event, etc.)
L'utilisateur focus sur un item dans une page dédiée (ou au sein d'une liste) depuis laquelle il peut naviguer (par ex. les préc/suiv. dans Événement), voir des sous items (salle, description, image...) et éventuellement faire des actions : 
- formulaire
    - ajouter (nouvel event, lieu, etc., création compte)
    - modifier
    - copier (event)
    - meta-actions (event : envoyer, signaler erreur, etc.)
- boutons dépublier, supprimer

### Deux modes utilisateurs avec chacun des niveaux de droits
- public : consultation
- connecté avec plusieures possibilités (ci-dessus) selon son niveau (admin, acteur culturel) : édition

## Plan de l'application avec évaluation du legacy & pistes de modernisation

Estimation de la qualité du code : 
- 🟢 : bonne
- 🔵 : assez bien
- 🟡 : potable
- 🟠 : médiocre
- 🔴 : mauvaise

Priorité : 1 à 3

### Pages & actions

#### Modules
- events 
	- search 🟡
	- event 🟡
		- actions 🟡
		- copy 🔴
		- edit 🟠
		- send 🟡
		- ics 🟡 -> librairie
- lieux
	- liste 🟡
	- lieu 🟡
		- edit 🟠
		- salle-edit 🔵
		- text-edit 🟠
- organisateurs
	- liste 🟡 
	- orga 🟡
		- edit 🟠
- users
	- user 🔴
		- edit 🔴
		- login 🟠
		- register 🟠
		- reset-pwd 🔴

#### Inter-modules

- home 🟡
- api 🟡 -> API platform ?
- rss 🟡
- admin 🟡 -> librairie "admin panel" ?

### Composants

"" = pas implémenté en tant que tel, concept à implanter

#### Core 
- security (authentification, authorizations) 🟠 (2) -> Symfony Security ou autre
- "models" 🔴 (1)
- "DTOs" 🔴
- configurations 🟠 -> a config library

#### Gateway
- repositories 🟠 (1)
- "routing" 🔴 -> Slim, etc.
- forms 🟠 (2) -> Symfony forms, etc 
- validation (query params, forms...) 🟠 (1) -> Symfony validation, etc.
- navigation (menus, calendar, regions, tri, pagination) 🟠 (1) -> APIplatform, Pagerfanta, Fullcalendar, Carbon, etc.
- "template system" : inclusions, pages meta, styles 🟠 (2) -> Twig ou Blade
- "i18n" 🟠 -> Symfony Translation
- articles 🟡 -> a micro CMS
- dev (Whoops) 🟡 -> Clockwork, Browsersync, Glitchtip...

#### Infra
- mailing 🟡
- dbconnector 🟠 (1) -> Aura, DBAL, etc.
- uploads process storage 🟠 (1) -> recycle code from ladecadanse4, look for libraries
- dates 🟠 (1) -> php, calendar lib...
- session 🟠 (1) -> Aura, Symfony, etc.
- external : maps, stats, rich text editor... 🟡 -> markdown editor...
- logging 🟡 -> Monolog

#### View
 - document structure (html, json...) 🔵
 - scripts 🔵 -> modules, builder, manager
 - styles (css & icons) 🟠 (2) -> modernization, standards 
 - accessibility 🟠
 - meta : Opengraph, Schema.org, microformats