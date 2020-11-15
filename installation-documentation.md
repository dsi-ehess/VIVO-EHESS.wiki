# Documentation d'installation Vivo FR / Vivo EHESS dans UQAM-DEV

Cette documentation ne comporte que les points qui divergent avec le guide UQAM DEV (https://wiki.uqam.ca/display/VIVOPUB/3.2.+Installing+UQAM-DEV+R.3)

## Liste des projets à installer

Depuis https://github.com/dsi-ehess et à la place des projets listés [ici](https://wiki.uqam.ca/display/VIVOPUB/3.3.+Local+VIVO+implementation+with+UQAM-DEV+R.3%3A+from+scratch+to+execution#id-3.3.LocalVIVOimplementationwithUQAM-DEVR.3:fromscratchtoexecution-2.CloningVIVOandVIVOinstallerrepositories) :+1: 

* vitro-EHESS
* vitro-fr_FR
* vitro-languages
* vitro-languages-EHESS
* vitro-project
* vivo-EHESS
* vivo-fr_FR
* vivo-installer-i18n
* vivo-languages
* vivo-languages-EHESS
* vivo-project

## Difficultés

### Fichier eclipse.ini

Parmi les paramètre indiqués [à la section 3.2 du guide d'installation UQAM-DEV](https://wiki.uqam.ca/display/VIVOPUB/3.2.+Installing+UQAM-DEV+R.3#id-3.2.InstallingUQAM-DEVR.3-1.3Setting-upEclipseinifile) notez que le paramètre : 

`--add-modules=ALL-SYSTEM `

peut empêcher le démarrage d'Eclipse.

Cf. https://stackoverflow.com/a/46810574

Il faut alors le retirer.

### Build path
Eclipse peut ne pas comporter les bons _build paths_ ce qui fait apparaître le code en souligné rouge.
* Vérifier les _source folders_

C'est souvent "src" qui est désigné comme source folder alors qu'il faudrait "src/main/java" : par exemple, sur vitro-api.

* Ajouter au projet le _runtime_ Tomcat 8.5 

https://howtodoinjava.com/eclipse/solved-the-superclass-javax-servlet-http-httpservlet-was-not-found-on-the-java-build-path-in-eclipse/

* Pour le reste, les propositions d'Eclipse ("fix setup") sont généralement les bonnes.
