Avril 2025

Voici une sélection de développements les plus utiles, plus ou moins rendues fastidieux à cause du vieux code mais qui peuvent être intéressants (j'ai complété chaque tâche par qq adjectifs)

## Ajouter des fonctionnalités: améliorer la navigation, faciliter alimentation en données ou l'export 

- [Events : display status of event (past, running, coming) compared of page loading time](https://github.com/agilare/ladecadanse/issues/51) - très utile, peut-être fastidieux  
- [Read iCalendar files and allow to select VEVENT to import as events](https://github.com/agilare/ladecadanse/issues/44) - très utile, complexe  
- [Event : add export to more calendars](https://github.com/agilare/ladecadanse/issues/57) - utile, simple  
- ["Mes événements"](https://github.com/agilare/ladecadanse/issues/98) - très utile, fastidieux  
- [Add handling upload of images format webp](https://github.com/agilare/ladecadanse/issues/32) - utile, simple  
- [Consider increasing size of content images](https://github.com/agilare/ladecadanse/issues/84) - utile, délicat  
- [Events : complete quick change of status](https://github.com/agilare/ladecadanse/issues/49) - utile, simple  
- [Events : add a sixth category "Danse" ?](https://github.com/agilare/ladecadanse/issues/56) - utile, intéressant  

## Corriger des défauts - UX  
- ["Proposer un événement" form : prevent a not connected member from submitting their event, and encourage them to log in](https://github.com/agilare/ladecadanse/issues/47) - fastidieux, utile  
- [Copier un événement form : prevent creating duplicate events](https://github.com/agilare/ladecadanse/issues/48) - fastidieux  
- [When submit of a form is refused, preserve the files selected by user](https://github.com/agilare/ladecadanse/issues/78) - utile, intéressant, complexe (?) 

## Renforcer la sécurité 
- [Add a system checking that URL added in contents are safe](https://github.com/agilare/ladecadanse/issues/87) - utile, complexe (?), intéressant  
- [Replace removed ReCaptcha](https://github.com/agilare/ladecadanse/issues/91) - intéressant, utile  

## Maintenance diverse - confidentialité, cohérence  
- [Replace Google Analytics by Matomo](https://github.com/agilare/ladecadanse/issues/92) - fastidieux, utile
- [Replace Google Maps by Leaflet](https://github.com/agilare/ladecadanse/issues/95) - simple, éthique, intéressant  
- purger vieux comptes users, données personnelles (en vue NLPD) - fastidieux, utile  

## Refactoring - modernisation, qualité logicielle, productivité et facilité du dév, sécurité, perf  
- [Replace Chosen select box by a maintained alternative](https://github.com/agilare/ladecadanse/issues/17) - simple, intéressant  
- [Replace Magnific Popup deprecated lightbox tool](https://github.com/agilare/ladecadanse/issues/96) - simple  

Plus ambitieux, afin de quitter les années 2000 :  
- effectuer un refactoring progressif le projet [Modernization](https://github.com/users/agilare/projects/2)  
- pour les parties qu'il vaut mieux refaire depuis zéro, on peut introduire leur nouvelle version en utilisant le *strangler pattern*  
Cela permettra de mettre fin au "gel" des améliorations qui dure depuis une dizaine d'années  