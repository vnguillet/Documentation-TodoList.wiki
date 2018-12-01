Afin d'améliorer notre projet, nous avons audité le site d’un concurrent pour s'inspirer des éléments positifs du site et ne pas reproduire les éléments négatifs.
En nous servant des outils de développement du navigateur CHROME, nous avons eu les résultats suivants.

  
# La performance du site est faible. 
 
Non seulement l’affichage de la page à la connexion est un peu long mais en plus l’interactivité avec le visiteur n’est optimale qu’à partir de 17s.

En fait le site utilise beaucoup de petites images, ce qui entraîne le chargement de plusieurs fichiers et retarde ainsi l’affichage final de la page.

**Une solution :** utiliser un seul fichier image regroupant toutes les petites images utilisées et se servir du CSS pour afficher la partie de l’image nécessaire en fonction de l’élément HTML affiché.

Il est possible également de réduire tous les allers-retours d'appel au serveur en concaténant les fichiers JS et CSS, en utilisant les fichiers mis en cache chez le client.

Il y a également beaucoup de liens avec des API (publicité, réseaux sociaux).

**Une solution :**  voir pour un appel asynchrone à ces API. 



# L’accessibilité est moyenne
Cela est dû principalement au manque d’attributs pour certains éléments HTML : 
* Pour les éléments img : l'attribut alt
* Pour les éléments iframe : l'attribut title
* Pour les éléments input : il n'y a pas de label associé
* Pour l'élément html : l'attribut lang.

Il y a également un problème d’ID unique.

Au niveau visuel, il est relevé un problème de contraste des couleurs utilisées pour les fonds.

# Les meilleures pratiques sont utilisées
Le seul point négatif est la non utilisation du protocole sécurisé HTTPS.

L’utilisation d’une librairie comme JQUERY est également en cause dans le coté non sécuritaire du site.


# Le SEO est correct
Le principal reproche que l’on peut faire à ce site est qu’il n’est pas **responsive **et donc très difficilement lisible sur mobile.
Cependant le lien « Mobile » en bas de l’écran résout ce problème puisqu’il annonce une version **Application mobile** mais seulement pour système d'exploitation **IOS**.

# Quels enseignements retenir pour notre projet?
* Notre projet sera beaucoup moins impacté par le manque de performance du fait de l’absence d’image ou de lien avec une API. Nous devrons juste  penser à concaténer les fichiers CSS et JS pour gagner en rapidité de lecture du script.

* Pour ce qui est de l’accessibilité, seul le manque de contraste pourrait nous porter préjudice. Il sera donc nécessaire de modifier certaine couleur de fond.

* Notre code étant écrit en JS, nous n’avons pas de risque de sécurité dû à l’utilisation d’une librairie. Et si nous le souhaitons nous pouvons nous procurer un certificat HTTPS pour rendre notre site complètement sécurisé une fois en ligne.

* Notre projet de TodoList est responsive : l’affichage s’adapte en fonction de la taille de l’écran.


