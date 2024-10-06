# Fonctionnement

Rédigé en 2016, nécessite une mise à jour

* [événements](https://github.com/agilare/ladecadanse/wiki/%C3%89v%C3%A9nements)
* [lieux](https://github.com/agilare/ladecadanse/wiki/Lieux) et [organisateurs](https://github.com/agilare/ladecadanse/wiki/Organisateurs)
* [utilisateurs du site](https://github.com/agilare/ladecadanse/wiki/Utilisateurs)
* [plusieurs régions](https://github.com/agilare/ladecadanse/wiki/Site-dans-plusieurs-r%C3%A9gions-(cantons))

# Développement

## Organisation

Jusqu'à aujourd'hui les fonctionnalités et la maintenance ont été principalement réalisées le créateur de l'application, avec l'aide ponctuelle (et louable) de tiers.

Ce travail est fait de manière épisodique, principalement selon la disponibilité (et la motivation) de son principal contributeur. En général j'essaie de maintenir le code à jour selon les évolutions de ses dépendances et l'entretien de base nécessaire; ça se concrétise avec 2-3 versions par an. Il arrive que certaines périodes me permettent de faire des mises à jour plus fréquentes et/ou des développements plus importants.

Quand une nouvelle version se profile, les tests manuels et automatiques usuels sont effectués et les changements qui ont une qualité satisfaisante sont envoyé sur le dépôt princial en ligne (GithHub) dans la branche `master`, avec le `CHANGELOG.md` à jour.
Après un certain délai, qui peu durer plusieurs semaines, un moment opportun est trouvé pour déployer ce code sur l'instance actuellement active (ladecadanse.ch), à l'aide de Git-ftp. D'éventuels hotfix peuvent sûr suivre peu après.

### Branches workflow
- master : est passé en prod une fois vérifié et testé
- develop (bientôt) : branche de travail, mergée dans master quand qualité suffisante - déploiement auto vers http://staging.ladecadanse.darksite.ch/

### Versioning 
- x.x.1 : fixes, small improvements, updates…
- x.1 : idem x.x.1 + features

### Gestion du code

PHP
- dépendances : avec Composer
- compatibilité avec nouvelles versions de PHP : PHPCompatibility, Rector, manuelle
- analyse (erreurs, qualité) : PHPCS, PHPStan

JS
- dépendances : manuelle
- analyse (erreurs, qualité) : ESLint (en cours)

# Architecture

## Répartition et utilisation des fichiers

### Répartition : répertoires
- `app/` : configuration et amorçage de l'appli
- `librairies/` : moteur du site, classes utilitaires et métier (sécurité, formulaires, base de données, dates, texte...)
- `var/`, `docker/`, `resources/`, `tests/` : fichiers de "travail" (exploitation et développement)
- `web/` : annexes de l'interface (`scripts/`, `styles/`, `images/`) et contenu (`uploads/`)
- les pages du site sont directement à la racine, sauf le back-office (`admin/`, accès réservé) et quelques pages (`articles/`) avec peu de code, qui devraient être remplacées par un système de type CMS 
  - Les "modules" sont regroupés avec un début de nom commun `evenement-` (agenda), `user-` (autentification, comptes), etc. avec en général quelques pages de consultation (publiques) et d'autres d'édition (front-office). Quelques fichiers, débutant avec `_` sont des morceaux de page, réutilisées dans plusieures pages	

### Utilisation : construction d'une page
Une page standard débute avec `bootstrap.php` qui inclus : 
- l'environnement `app/.env` : statut de l'app, clés d'accès aux services
- l'autoload
- la configuration `app/config.php` : données utiles pour le métier (agenda, catégories, régions, status, pagination) et paramètres de l'infra (dates, stockage fichiers)
- crée les objets services communs (session, logger, connexion DB, validateur...) qui sont très utilisés.
	
La plupart des pages, en HTML, inclueront en plus ces morceaux de page :
- l'en-tête : css, etc. Peut-être personnalisé pour chaque page en affectant les variables `$page_titre $page_description $extra_css`;
- le pied de page :  charge et setup des services JS internes et externes

Les classes de `librairies/` seront chargées et instanciées selon le type de page affichée (navigation, formulaire...) et le métier (événements, lieux, utilisateurs...

## Résumé conceptuel

La décadanse est une application au format assez classique d'une base de données d'éléments de la vie culturelle d'une région, présentés avec une navigation et des outils d'administration de base

### Listes d'items (une principale et/ou avec des annexes)
- types : filtre prédéfini & tri avec ou sans navigation comme pages home, agenda, lieux, organisateurs; API, RSS; menus lieux & organisateurs
- items : events, lieux, organisateurs, users
- navigation
	filtres : selon le temps (events), mots-clés (recherche), région, categorie, offset (pagination)
	tri : derniers, heure
- actions : dans l'admin, remplacer plusieurs events

### Items (events, etc.)
- types : page d'item ou au sein de listes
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
- publique or 
- connecté avec plusieures possibilités (ci-dessus) selon son niveau (admin, acteur culturel)



## Plan de l'application legacy & pistes de modernisation

Estimation de la qualité du code : 
- a : potable
- b : médiocre
- c : mauvaise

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
- configurations a -> a config lib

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

