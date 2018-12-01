Cette application fonctionne avec un code Java-Script organisé selon une architecture MVC i.e. Modèle Vue Contrôleur. Elle possède également des fichiers de test basé sur le framework Jasmine. Ainsi l’application se découpe en trois dossiers principaux :

**Dossier JS :** nous retrouvons les fichiers en .js reprenant le code de l’application selon l’architecture MVC

**Dossier Test :** nous retrouvons les fichiers correspondant à l’écriture des tests et la visualisation de ceux-ci grâce à Jasmine.

**Dossier node_modules :** il contient les modules de NODE.JS nécessaires à l’application dont le fichier correspondant au framework Jasmine.

# Dossier JS
Il comprend les fichiers suivants : 
* app.js
* controller.js
* view.js
* helpers.js
* template.js
* model.js
* store.js

L’organisation de notre code étant faite selon l’architecture MVC, nous avons :
* **Pour le Modèle** : les fichiers _model.js_ et _store.js_.
Ces deux fichiers nous permettent de créer des données, de réaliser des mise à jour de ces données (lecture, modification, annulation, comptage)[_model.js_] et de gérer en même temps leur stockage (recherche, enregistrement)[_store.js_].
* **Pour la vue** : les fichiers _view.js_, _template.js_ et _helpers.js_.
Le fichier _view.js_ permet l’affichage des données aidé de _template.js_ (pour la mise en forme en code html) et de _helpers.js_ (pour la sélection des éléments html à modifier).
* **Pour le contrôleur** : le fichier _controller.js_.
Ce dernier, en faisant appel au fichier _model.js_ et _view.js_, permet d’adapter l’affichage de l’application et de mettre à jour les données  en fonction des actions faites par l’utilisateur sur l’écran. Une méthode du fichier _controller.js_ appellera presque tout le temps une méthode de _model.js_ pour gérer les données et une méthode de _view.js_ pour appliquer l’affichage correspondant à l’action utilisateur.

Le fichier _app.js_ regroupe les objets précédemment définis et lance l’application.

# Dossier test
Il comprend les fichiers suivants : 
* ControllerSpec.js
* SpecRunner.html

Après avoir exécuté, dans la console, la commande **npm install** dans le répertoire contenant les fichiers de l’application, l’ouverture du fichier _SpecRunner.html_ dans le navigateur permet de visualiser les résultats de l’exécution des tests écrits dans le fichier _ControllerSpec.js_.

# Dossier node_modules
Il comprend les fichiers des modules de NODE.JS nécessaires à l’exécution de l’application ou des tests.
 
