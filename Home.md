# Fonctionnement (en partie obsolète)

* [événements](https://github.com/agilare/ladecadanse/wiki/%C3%89v%C3%A9nements)
* [lieux](https://github.com/agilare/ladecadanse/wiki/Lieux) et [organisateurs](https://github.com/agilare/ladecadanse/wiki/Organisateurs)
* [utilisateurs du site](https://github.com/agilare/ladecadanse/wiki/Utilisateurs)
* [plusieurs régions](https://github.com/agilare/ladecadanse/wiki/Site-dans-plusieurs-r%C3%A9gions-(cantons))

# Développement

## Branches workflow
- master : est passé en prod une fois vérifié et testé
- develop (bientôt) : branche de travail, mergée dans master quand qualité suffisante - déploiement auto vers http://staging.ladecadanse.darksite.ch/

## Versioning 
- x.x.1 : fixes, small improvements, updates…
- x.1 : idem x.x.1 + features

## Gestion du code

PHP
- dépendances : avec Composer
- compatibilité avec nouvelles versions de PHP : PHPCompatibility, Rector, manuelle
- analyse (erreurs, qualité) : PHPCS, PHPStan

## JS
- dépendances : manuelle
- analyse (erreurs, qualité) : ESLint (en cours)

## Legacy & modernisation

