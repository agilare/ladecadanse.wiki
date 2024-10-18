# Fonctionnement de l'application

Se référer à la page [How it works](https://tools.ladecadanse.ch/doc/Administration/How_it_works.html) du guide administrateur (accès privé, [demandez-moi](https://github.com/agilare/ladecadanse?tab=readme-ov-file#contact) l'accès)

# Développement

## Organisation

Jusqu'à aujourd'hui les fonctionnalités et la maintenance ont été principalement réalisées le créateur de l'application, avec l'aide ponctuelle (et louable) de tiers. Ce travail est fait de manière épisodique, principalement selon la disponibilité (et la motivation) de son principal contributeur.

![agilare's Commits](https://github.com/user-attachments/assets/398cccac-b52b-4252-82d5-2e1c9def876d)

En général j'essaie de maintenir le code à jour selon les évolutions de ses dépendances et l'entretien de base requis; ça se concrétise avec 2-3 versions par an. Il arrive que certaines périodes me permettent de faire des mises à jour plus fréquentes et/ou des développements plus importants.

Quand une nouvelle version se profile, les tests manuels et [automatiques](https://github.com/agilare/ladecadanse/blob/master/CONTRIBUTING.md#tests) usuels sont effectués et les changements qui ont une qualité satisfaisante sont envoyé sur le dépôt princial en ligne (GithHub) dans la branche `master`, avec le `CHANGELOG.md` à jour.
Après un certain délai, qui peut durer plusieurs semaines, un moment opportun est trouvé pour déployer ce code sur l'instance actuellement active [darksite.ladecadanse.ch](https://ladecadanse.darksite.ch), à l'aide de [Git-ftp](https://github.com/agilare/ladecadanse/tree/master?tab=readme-ov-file#avec-git-ftp). D'éventuels hotfix peuvent suivre peu après.

Ce travail étant actuellement accompli par une seule personne, et de l'aide est bienvenue. Le fichier [CONTRIBUTING](https://github.com/agilare/ladecadanse/blob/master/CONTRIBUTING.md) décrit plus précisément comment faire.

### Branches workflow
- `master` : est passé en prod une fois vérifié et testé
- (bientôt) `develop` : branche de travail, mergée dans `master` quand sa qualité suffisante - déploiement auto. sur [staging](https://staging.ladecadanse.darksite.ch/)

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
- x.1 : idem x.x.1 + refactorings & fonctionnalités

### Gestion du code

PHP
- dépendances : avec [Composer](https://getcomposer.org/)
- compatibilité avec nouvelles versions de PHP : [PHPCompatibility](https://github.com/PHPCompatibility/PHPCompatibility), [Rector](https://getrector.com/), manuelle
- analyse (erreurs, qualité) : [PHPCS](https://github.com/squizlabs/PHP_CodeSniffer), [PHPStan](https://phpstan.org/)
- tests : [Codeception](https://codeception.com/)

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
├── articles ------ pages simples
├── docker
├── librairies ---- moteur du site, classes utilitaires et un peu de métier (sécurité, formulaires, base de données, dates, texte...)
├── resources 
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

Les pages du site sont directement à la racine (avec une page = un script php) et regroupées en "modules" avec dans leur nom un préfixe commun comme `evenement-` (agenda), `user-` (autentification, comptes), etc. Chacun de ces modules a en général quelques pages de consultation (publiques) et d'autres d'édition (front-office pour les membres). Quelques fichiers, débutant avec `_` sont des morceaux de page réutilisés dans plusieures pages (`_header.inc.php`, etc)

### Utilisation : construction d'une page
Une page standard débute avec `bootstrap.php` qui : 
- inclus les valeurs d'environnement `app/.env` : statut de l'app, clés d'accès aux services
- appelle l'autoload
- définit la configuration `app/config.php` : données utiles pour le métier (agenda, catégories, régions, status, pagination) et paramètres de l'infra (dates, stockage fichiers)
- crée les objets services communs (session, logger, connexion DB, validateur...) qui sont largement utilisés.
	
La plupart des pages, en HTML, inclueront en plus ces morceaux de page :
- `_header.inc.php` : css, etc. Des balises du `<head>` peuvent être personnalisées pour chaque page en affectant les variables `$page_titre $page_description $extra_css`;
- `_footer.inc.php` : charge et setup des services JS internes et externes

Les classes de `librairies/` seront chargées et instanciées selon le type de page affichée (navigation, formulaire...) et le métier (événements, lieux, utilisateurs...).

## Résumé conceptuel

La décadanse est une application de forme assez classique, consistant en une base de données d'éléments de la vie culturelle d'une région, présentés avec une navigation et des outils d'administration de base

### Listes d'items 
Liste avec filtre et tri prédéfini, avec ou sans navigation comme les pages home, agenda, lieux, organisateurs; API, RSS; menus lieux & organisateurs
En tant que contenu principal de la page ou secondaire

- items : events, lieux, organisateurs, users
- navigation
  - filtres : selon le temps (events), mots-clés (recherche), région, categorie, offset (pagination)
  - tri : derniers, heure
- actions : dans l'admin, outil pour remplacer plusieurs events

### Items (events, etc.)
Item dans une page dédiée ou au sein d'une liste
- navigation : préc/suiv
- sous-items : salle, description, fichier (flyers, etc.)
- actions :
  - delete
  - forms
    - add (nouvel event, lieu, etc., register user)
    - edit
    - copy (event)
    - meta-actions (event : send, report etc.)

### 2 modes utilisateurs avec des niveaux de droits
- public
- connecté avec plusieures possibilités (ci-dessus) selon son niveau (admin, acteur culturel)

## Plan de l'application legacy & pistes de modernisation

Estimation de la qualité du code : 
- 🔵 a : potable
- 🟡 b : médiocre
- 🔴 c : mauvaise

### Pages & actions

#### Modules
- events 
	- agenda c
	- search c
	- event b
		- actions b
		- copy c
		- edit c 
		- email b
		- report c
		- ics b -> librairie
- lieux b
	- lieu c
		- edit c
		- salle-edit c
		- text-edit c
- orgas b
	- orga c
		- edit c
- users
	- user c
		- edit c
	- login b
	- register b
	- reset c

#### Inter-modules

- home b
- api b -> API platform ?
- rss b
- multi-suppr c
- admin c -> librairie "admin panel" 

### Components

#### Core
- security (authentification, authorizations) b -> Symfony Security ou autre
- "models" c
- "DTOs" c
- logging b -> Monolog
- configurations a -> a config library

#### Gateway
- "routing" c -> Slim, etc.
- forms c -> Symfony forms, etc
- validation (query params, forms...) c -> Symfony validation, etc.
- navigation (menus, calendar, regions, tri, pagination) c -> APIplatform, Pagerfanta, Fullcalendar, Carbon, etc.
- "template system" : inclusions, pages meta, styles c -> Twig ou Blade
- "i18n" c -> Symfony Translation
- articles c -> a micro CMS
- dev (whoops) b

#### Infra
- mailing b
- dbconnector et repositories -> DBAL, etc.
- uploads process storage c -> recycle code from ladecadanse4, look for libraries
- dates -> php, calendar lib...
- session -> Symfony, etc.
- external : maps, analytics, tinymce... -> Openstretmap, Matomo, markdown editor...

#### View
 - structure (html, json...) b
 - accessibility c
 - scripts b
 - styles (css & icons) c -> UIKit, etc.