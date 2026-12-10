🏋️ Exercices supplémentaires
=========================
.. slide::
Sur cette page se trouvent des exercices supplémentaires pour vous entraîner. Ils sont classés par niveau de difficulté :
.. discoverList::
    * Facile : 🍀
    * Moyen : ⚖️
    * Difficile : 🌶️

.. GROUPE A
🍀 Exercice Sup. 13 : Résolution d’un système de n équations à n inconnues
---------------------------------------------------------------
.. GROUPE B
🍀 Exercice Sup. 16 : Résolution d’un système de n équations à n inconnues
---------------------------------------------------------------
.. FIN GROUPE

Soit un système de n équations linéaires à n inconnues, représenté sous la forme :  
.. math::
    A \cdot X = B

Vous devez écrire un programme en Python qui permet de résoudre ce système d’équations pour trouver les ``n`` inconnues. Pour cela, il faudra demander à l’utilisateur de saisir la valeur de ``n`` et les coefficients de chacune des ``n`` variables pour chacune des ``n`` équations ainsi que le résultat de chaque équation. À la fin, le programme doit afficher la valeur de chaque variable arrondie à deux chiffres après la virgule.  

**Remarque** : Il faut également traiter le cas où la matrice $$A$$ n’est pas inversible (le système n'a alors pas de solution unique).

**Astuces**
.. spoiler::
    - $$A$$ est une matrice ``n×n`` contenant les coefficients du système.
    - $$X$$ est un vecteur colonne contenant les ``n`` inconnues.
    - $$B$$ est un vecteur colonne contenant les résultats des équations.
    - Cherchez comment faire un produit scalaire et calculer l’inverse d’une matrice avec ``numpy``. 

**Exemple de résultat attendu** :
.. spoiler::
        
    Si ``n = 3`` et que le système d'équations est le suivant :
    .. math::
        \begin{cases}
        2x + 3y - z = 5 \\
        -x + 7y + 2z = 3 \\
        4x - 2y + 5z = -1
        \end{cases}

    Le programme devra afficher :
    .. code-block:: python
        >> Entrez la valeur de n (nombre d équations et d inconnues) : 3
        >> Entrez les coefficients pour chaque équation :
        >> Coefficient de la variable 1 pour l équation 1 : 2
        >> Coefficient de la variable 2 pour l équation 1 : 3
        >> Coefficient de la variable 3 pour l équation 1 : -1
        >> Coefficient de la variable 1 pour l équation 2 : -1
        >> Coefficient de la variable 2 pour l équation 2 : 7
        >> Coefficient de la variable 3 pour l équation 2 : 2
        >> Coefficient de la variable 1 pour l équation 3 : 4
        >> Coefficient de la variable 2 pour l équation 3 : -2
        >> Coefficient de la variable 3 pour l équation 3 : 5
        >> Entrez les résultats pour chaque équation :
        >> Résultat de l équation 1 : 5
        >> Résultat de l équation 2 : 3
        >> Résultat de l équation 3 : -1
        >> Valeur de la variable 1 : 1.00
        >> Valeur de la variable 2 : 0.77
        >> Valeur de la variable 3 : -0.69


.. GROUPE A
🍀 Exercice Sup. 14 : Jeu de la Loterie
---------------------------------------------------------------
.. GROUPE B
🍀 Exercice Sup. 17 : Jeu de la Loterie
---------------------------------------------------------------
.. FIN GROUPE

Dans ce jeu, un joueur choisit 6 numéros distincts parmi les 49 disponibles. Une fois les numéros choisis, un tirage aléatoire de 6 numéros gagnants est effectué.
.. step:: reset
    Simulez le tirage des 6 numéros gagnants.
.. step::
    Simulez les choix de 1 000 joueurs, chacun choisissant 6 numéros distincts.
.. step::
    Pour chaque joueur, comparez ses numéros avec ceux du tirage gagnant et calculez combien de numéros il a correctement devinés (0, 1, 2, ... 6).
.. step::
    Affichez, pour 0, 1, 2, ..., 6 numéros corrects, la proportion des 1000 joueurs qui les ont obtenus (en pourcentage) : c'est une estimation de la probabilité de chaque résultat.

**Exemple de résultat attendu**
.. spoiler::
    .. code-block:: bash
        >> Numéros gagnants : [6, 11, 21, 33, 38, 47]

        >> Résultats de la loterie :
        >> 0 numéros corrects : 43.00%
        >> 1 numéros corrects : 41.20%
        >> 2 numéros corrects : 13.90%
        >> 3 numéros corrects : 1.80%
        >> 4 numéros corrects : 0.10%
        >> 5 numéros corrects : 0.00%
        >> 6 numéros corrects : 0.00%

.. GROUPE A
⚖️ Exercice Sup. 15 : Chaîne de Markov simple
---------------------------------------------------------------
.. GROUPE B
⚖️ Exercice Sup. 18 : Chaîne de Markov simple
---------------------------------------------------------------
.. FIN GROUPE

**Consignes** :

Un robot se déplace dans un environnement composé de plusieurs salles, numérotées de 0 à \( n-1 \). Le robot commence dans une salle initiale, et à chaque étape, il choisit sa salle suivante selon les probabilités définies par une **matrice de transition** \( P \). 

La matrice \( P \) est une matrice carrée où chaque ligne \( i \) représente la salle actuelle du robot, et chaque colonne \( j \) contient la probabilité de passer de la salle \( i \) à la salle \( j \).

**Données d'entrée** :

1. **Matrice de transition \( P \)** : 
   Saisie par l'utilisateur, c'est une matrice de taille \( n \times n \). Chaque ligne doit contenir \( n \) probabilités (des nombres flottants entre 0 et 1), et la somme des probabilités sur chaque ligne doit être égale à 1.

2. **Nombre d'étapes de simulation (\( N \))** : 
   Saisi par l'utilisateur, c'est le nombre total de déplacements du robot dans l'environnement.

3. **Nombre d'étapes pour estimer les probabilités stationnaires (\( M \))** : 
   Saisi par l'utilisateur, c'est le nombre de déplacements utilisé pour estimer les probabilités d'être dans chaque salle après un grand nombre d'étapes.

**Etapes à réaliser** : 

.. step:: reset
    **Simulation des déplacements** :  
    Simuler le déplacement du robot pendant \( N \) étapes, en choisissant la salle suivante selon les probabilités de la matrice \( P \). Le robot commence dans la salle \( 0 \).

.. step::
    **Comptage des visites** :  
    Afficher combien de fois le robot a visité chaque salle pendant les \( N \) étapes de la simulation.

.. step::
    **Estimation des probabilités stationnaires** :  
    Simuler un très grand nombre d'étapes (\( M \)) et estimer la probabilité d'être dans chaque salle en calculant la proportion de temps passé dans chaque salle.

.. step::
    **Test du programme** :  
    Testez votre programme avec la matrice de transition \( P \) suivante :

    .. math::

        P = \begin{bmatrix}
        0.2 & 0.5 & 0.3 \\
        0.1 & 0.6 & 0.3 \\
        0.4 & 0.3 & 0.3
        \end{bmatrix}

    et \( N = 100 \), le programme doit :

    - Simuler les déplacements du robot pendant 100 étapes.
    - Afficher combien de fois chaque salle a été visitée.
    - Estimer les probabilités stationnaires après \( M = 10\,000 \) étapes.

**Exemple de résultat attendu** :
.. spoiler::
    .. code-block:: text

        >> Entrez la matrice de transition P (les probabilités de transition).
        >> Combien de salles (taille de la matrice carrée) ? 3
        >> Entrez les 3 lignes de la matrice (avec 3 probabilités chacune) :
        >> Ligne 1 : 0.2 0.5 0.3
        >> Ligne 2 : 0.1 0.6 0.3
        >> Ligne 3 : 0.4 0.3 0.3
        >> 
        >> Matrice de transition P :
        >>  [[0.2 0.5 0.3]
        >>  [0.1 0.6 0.3]
        >>  [0.4 0.3 0.3]]
        >> 
        >> Entrez le nombre total d'étapes pour simuler les déplacements : 100
        >> 
        >> Nombre de visites dans chaque salle après 100 étapes :
        >> Salle 0: 29 visites
        >> Salle 1: 43 visites
        >> Salle 2: 28 visites
        >> 
        >> Entrez le nombre d'étapes pour estimer les probabilités : 10000
        >> 
        >> Probabilités stationnaires (après 10000 étapes) :
        >> Salle 0: 0.2130
        >> Salle 1: 0.4887
        >> Salle 2: 0.2983

.. GROUPE A
.. slide::
⚖️ Exercice Sup. 16 : Encore un peu de ``numpy``
-------------------------------------------------

**Consigne** : Ces questions prolongent l'Exercice 14. Comme dans celui-ci, n'utilisez pas de boucle ``for`` ou ``while``, appelez ``numpy.random.seed(42)`` une seule fois au début de votre programme, et consultez la documentation de ``numpy`` pour trouver les fonctions nécessaires.

.. step:: reset
    Créer un array 2D de taille (6, 6) dont chaque ligne contient les nombres entiers allant de 0 à 5. Créer ensuite un array 2D aléatoire de taille (10, 10), puis échanger ses 3ᵉ et 6ᵉ lignes (indices 2 et 5).

.. step::
    Créer un array et le rendre immuable (non modifiable).
.. FIN GROUPE

.. GROUPE A
.. slide::
⚖️ Exercice Sup. 17 : Dessiner avec ``numpy``
----------------------------------------------

Une image en noir et blanc est un array 2D : la case de la ligne ``i`` et de la colonne ``j`` vaut 1 si le pixel est allumé, 0 s'il est éteint. **Aucune boucle** ``for`` **ou** ``while`` n'est autorisée pour construire les images.

.. step:: reset
    Créer une image de taille (15, 15) dans laquelle un pixel est allumé si $$(i - 7)^2 + (j - 7)^2 \leq 36$$ (un disque de rayon 6 centré au milieu de l'image). L'afficher avec ``#`` pour un pixel allumé et ``.`` pour un pixel éteint.

.. step::
    Créer une seconde image (15, 15) dont les pixels allumés vérifient $$j \leq i$$ (un triangle). Afficher l'image des pixels allumés à la fois dans le disque et dans le triangle, puis cette même image retournée de haut en bas.

.. step::
    L'aire d'un disque de rayon $$r$$ vaut $$\pi r^2$$. Compter les pixels allumés d'un disque de rayon 500 centré dans une image de taille (1001, 1001), puis en déduire une estimation de $$\pi$$.

**Exemple de résultat attendu** :
.. spoiler::
    .. code-block:: bash
        >> Disque :
        >> ...............
        >> .......#.......
        >> ....#######....
        >> ...#########...
        >> ..###########..
        >> ..###########..
        >> ..###########..
        >> .#############.
        >> ..###########..
        >> ..###########..
        >> ..###########..
        >> ...#########...
        >> ....#######....
        >> .......#.......
        >> ...............
        >> Disque et triangle :
        >> ...............
        >> ...............
        >> ...............
        >> ...#...........
        >> ..###..........
        >> ..####.........
        >> ..#####........
        >> .#######.......
        >> ..#######......
        >> ..########.....
        >> ..#########....
        >> ...#########...
        >> ....#######....
        >> .......#.......
        >> ...............
        >> Retourné de haut en bas :
        >> ...............
        >> .......#.......
        >> ....#######....
        >> ...#########...
        >> ..#########....
        >> ..########.....
        >> ..#######......
        >> .#######.......
        >> ..#####........
        >> ..####.........
        >> ..###..........
        >> ...#...........
        >> ...............
        >> ...............
        >> ...............
        >> Pixels allumés : 785349
        >> Estimation de pi : 3.1414

.. slide::
🌶️ Exercice Sup. 18 : Le jeu de la vie
---------------------------------------

Le jeu de la vie se joue sur une grille de cellules, vivantes (1) ou mortes (0). À chaque génération, chaque cellule compte ses 8 voisines vivantes :

.. discoverList::
    * une cellule vivante qui a 2 ou 3 voisines vivantes survit, sinon elle meurt ;
    * une cellule morte qui a exactement 3 voisines vivantes devient vivante.

La grille se referme sur elle-même : la dernière colonne est voisine de la première, et la dernière ligne de la première. **Aucune boucle** ne doit parcourir les cases de la grille : on travaille sur l'array entier.

.. step:: reset
    Créer une grille (8, 8) de cellules mortes, puis y placer un « planeur » : les cellules (0, 1), (1, 2), (2, 0), (2, 1) et (2, 2) sont vivantes.

.. step::
    Écrire une fonction ``voisins(grille: np.ndarray) -> np.ndarray`` qui renvoie, pour chaque case, le nombre de ses voisines vivantes.

.. step::
    Écrire une fonction ``generation_suivante(grille: np.ndarray) -> np.ndarray`` qui applique les règles du jeu à toute la grille.

.. step::
    Afficher la grille de départ, puis la grille après 4 générations (seule la répétition des générations peut utiliser une boucle). Que constatez-vous ?

**Exemple de résultat attendu** :
.. spoiler::
    .. code-block:: bash
        >> Génération 0 :
        >> .#......
        >> ..#.....
        >> ###.....
        >> ........
        >> ........
        >> ........
        >> ........
        >> ........
        >> Génération 4 :
        >> ........
        >> ..#.....
        >> ...#....
        >> .###....
        >> ........
        >> ........
        >> ........
        >> ........
.. FIN GROUPE
