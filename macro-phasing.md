# Macro-phasing du projet


* **Mise en place des nouveaux repos et migration vers UQAM-dev** > OK

* **Déploiement Vivo2 sur serveurs** -> 80%

Vivo renvoie encore une petite erreur sur la qa et Fabien n'a pas déployé en prod. L'environnement de prod est semble-t-il disponible.

* **Draft de la nouvelle ontologie** -> 80%

Il reste quelques point à analyser.
   
   * J. Malois (direction de la recherche) demande qu'on planche sur la représentation des instances (CA,CS) et des responsabilités (chargés de mission, membre du bureau...)
   * Michel approfondir la question des prédicats Vitro (genre vitro:hiddenFromDisplayBelowRoleLevelAnnot) et la "classe institutionnelle interne".
   * Il y a plusieurs points à discuter (par exemple, Michel doute de nos "equivalentClass" avec les classes Vivo) et des choses qui manquent (des inférences)

   * Les noms de classe en camelcase sont remplacés par des codes similaires à ceux d'OBO : 
     * PRS_XXXXXXX pour les catégories de personnes
     * FNC_XXXXXXX pour les fonctions
     * MMB_XXXXXXX pour les appartenances
     * PRP_XXXXXXX pour les prédicats
     * ORG_XXXXXXX pour les structures

On peut basculer l'affichage sur les labels dans Topbraid en cliquant sur le "petit bonhomme" dans la barre du haut.
Window -> preferences -> Topbraid composer -> preferred language of RDFS labels : "fr fr-FR"

* **Validation nouvelle ontologie** -> 0%

Il faut organiser une réunion entre nous pour en discuter.
On ne fera pas l'économie d'une revue par des acteurs issus d'autres universités.
Mais on n'attendra pas ces validations extérieures pour avancer sur les autres chantiers.

* **Insertion de la nouvelle ontologie dans le code de Vivo** -> 0%

Fabien, si tu pouvais mettre les deux fichiers dans le code de Vivo quelque part, que ça constitue là référence et qu'on puisse y travailler en gestion de version.

* **Lancement de l'animation projet** -> 80%

    * Planification des réunions de sprint tous les mardi à 15H.
    * Une liste Sympa vivo-users a été créée.


* **Maquettes d'interfaces** -> 50%

    * Les maquettes création/édition des fonctions sont présentées et validées en sprint
    * Les autres maquettes (évolutions moteurs de recherche, page structure) sont encore à réaliser.

* **Alimentation en données** -> 0%
    * Évolution sur Sangam / Chargement d'un Vivo en développement / Partage d'un jeu de données dans la nouvelle ontologie.
  
Cela conditionne le développement des nouvelles interfaces.

* **Développement des interfaces** -> 0%
Il faudra nous répartir sur les différents chantiers.
  * Chantier 1 : création, édition, affichage des fonctions
  * Chantier 2 : création, édition, affichage des appartenances
  * Chantier 3 : listing/affichage des structures
  * Chantier 4 : listing/affichage des personnes
  * Chantier 5 : impact sur les autres écrans (accueil, carte des expertises...) et les graphismes