Avril 2026

Voici une sélection de développements les plus utiles actuellement pour La décadanse.

## ✨ Ajouter des fonctionnalités - UX, événements plus nombreux, gain de temps

### Agenda
- ["Mes événements"](https://github.com/agilare/ladecadanse/issues/98) - très utile, peut être une feature clé, fastidieux  
- [Agenda : instead of listing categories one after another, store it in tabs ?](https://github.com/agilare/ladecadanse/issues/107) - à valider mais pourrait grandement améliorer la navigation, simple
- [Agenda : display status of event (past, running, coming) compared of page loading time](https://github.com/agilare/ladecadanse/issues/51) - très utile, pas mal demandé, peut-être fastidieux
- [Event, lieu, organisateur forms : add flyer, photo, logo from URL](https://github.com/agilare/ladecadanse/issues/26) - utile (gain de temps), simple
- [Admin : send iCalendar files and allow to select their VEVENT components to import in evenement table](https://github.com/agilare/ladecadanse/issues/44) - très utile (gain de temps, davantage de fiabilité), complexe  
- [Use OpenAgenda API to get events of local agendas](https://github.com/agilare/ladecadanse/issues/128) - très utile, intéressant, complexe

### Images
- [Allow browser to cache images of events, lieux, organisateurs](https://github.com/agilare/ladecadanse/issues/109) - intéressant, simple
- [Consider increasing size of content images](https://github.com/agilare/ladecadanse/issues/84) - utile, délicat 

## 🩹 Corriger des défauts - UX 
- [In homepage, for small screens, add 2 tabs : events of today, latest events added](https://github.com/agilare/ladecadanse/issues/106) - simple
- ["Proposer un événement" form : prevent a not connected member from submitting their event, and encourage them to log in](https://github.com/agilare/ladecadanse/issues/47) - utile (défaut agaçant), fastidieux
- [Users : allow to login also with email](https://github.com/agilare/ladecadanse/issues/103) - très utile (résoudrait un problème récurrent)
- [When submit of a form is refused, preserve the files selected by user](https://github.com/agilare/ladecadanse/issues/78) - utile (résoudrait un problème récurrent), intéressant, complexe (?) 
- [Event copy form : prevent creating duplicate events](https://github.com/agilare/ladecadanse/issues/48) - utile pour certains utilisateurs, fastidieux  

## 🛡️ Renforcer la sécurité 
- [Add a system checking that URL added in contents are safe](https://github.com/agilare/ladecadanse/issues/87) - utile, complexe (?), intéressant  
- [Replace removed ReCaptcha](https://github.com/agilare/ladecadanse/issues/91) - intéressant, utile  

## 🧹 Maintenance diverse - confidentialité, cohérence  
- nettoyer les comptes users et données personnelles (en vue NLPD) - nécessaire, fastidieux

## ♻️ Refactoring - modernisation, qualité, efficacité

Travail important et de longue haleine, afin de quitter les années 2000, effectuer un refactoring progressif en suivant les projets :
1. [Modernization 1](https://github.com/users/agilare/projects/4) : nettoyer les classes et les fonctions, module utilisateurs, formulaires, CSS, sessions...
1. [Modernization 2](https://github.com/users/agilare/projects/2) : POO, architecture, patterns

Pour les parties qu'il vaut mieux refaire depuis zéro, on peut introduire leur nouvelle version en utilisant le *strangler pattern*  
Ce travail permettra de relancer ensuite les améliorations et les nouvelles fonctionnalités qui sont au ralenti depuis une dizaine d'années.