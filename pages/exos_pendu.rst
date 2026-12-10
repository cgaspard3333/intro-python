.. Exercice « Jeu du pendu amélioré », repris par deux pages :
   exos_sup_chap6 pour le groupe B (exercice supplémentaire),
   chap6 pour le groupe A (exercice du chapitre).
   Ce fichier n'est construit nulle part seul : on l'édite ici, une seule fois.

.. slide::
.. GROUPE A
✏️ Exercice 18 : Jeu du pendu amélioré
--------------------------------------

Pour terminer ce chapitre, deux programmes plus conséquents qui combinent la lecture et l'écriture de fichiers, les modules et les fonctions.

.. GROUPE B
⚖️ Exercice Sup. 20 : Jeu du pendu amélioré
-------------------------------------------
.. FIN GROUPE

Dans cet exercice, vous allez développer une version avancée du jeu du pendu. Le programme sera divisé en plusieurs modules pour garantir une structure claire et organisée.

**Objectifs** :

1. Deviner un mot parmi une liste stockée dans un fichier.
2. Gérer les scores des joueurs en fonction des tentatives restantes.
3. Ajouter des niveaux de difficulté :
   - *Facile* : Plus de tentatives, mots courts.
   - *Difficile* : Moins de tentatives, mots longs.
4. Enrichir l'expérience avec des illustrations ASCII du pendu pour chaque tentative incorrecte.

**Consignes** :

.. step:: reset
    **Fichier principal (``main.py``)** :

    - Coordonne les différents modules du programme.
    - Affiche un menu principal permettant :
        - De lancer une nouvelle partie.
        - D'afficher les scores des joueurs.
        - De quitter.
    - Au lancement d'une nouvelle partie, demande le nom du joueur puis le niveau de difficulté.
    - Affiche le score final une fois la partie terminée.

.. step::
    **Fichier de gestion des données (``data.py``)** :

    Ce fichier contient les fonctions pour :

    - **Charger les mots** : Lire une liste de mots depuis un fichier texte (``mots.txt``).
        - Mots courts (3 à 5 lettres) pour le niveau facile.
        - Mots longs (6 lettres ou plus) pour le niveau difficile.
    - **Sauvegarder les scores** : Enregistrer les scores dans un fichier texte (``scores.txt``).

.. step::
    **Fichier des fonctions du jeu (``jeu.py``)** :

    Ce fichier contient les fonctions principales du jeu du pendu :

    1. Sélectionner un mot : En fonction du niveau de difficulté.
    2. Affichage progressif : Montrer les lettres découvertes et masquer les autres par `_`.
    3. Gestion des entrées : Valider les lettres proposées par le joueur.
    4. Gestion des erreurs : Diminuer les tentatives restantes pour chaque erreur.
    5. Illustrations ASCII : Afficher une représentation graphique du pendu à chaque étape.

.. step::
    **Fichier de gestion des scores (``score.py``)** :

    Ce fichier contient les fonctions pour :

    1. Ajouter un score pour un joueur après une partie.
    2. Afficher les scores classés par ordre décroissant.
    3. Gérer les statistiques globales de la classe, par exemple :
        - Score moyen.
        - Joueur avec le meilleur score.

**Règles du jeu** :


- **Objectif** : Deviner un mot en proposant des lettres une par une.
- **Le joueur a un nombre limité de tentatives** :
    - Niveau *facile* : 10 tentatives.
    - Niveau *difficile* : 6 tentatives.
- Chaque tentative incorrecte réduit le nombre de coups restants.
- Si le mot est deviné avant que toutes les tentatives soient utilisées, le joueur gagne des points :
    - **Score** : Nombre de coups restants à la fin.
- Le score est sauvegardé dans ``scores.txt``.

**Organisation des fichiers** :


1. ``main.py`` : Gestion principale et menu interactif.
2. ``data.py`` : Gestion des fichiers (*mots.txt* et *scores.txt*).
3. ``jeu.py`` : Logique du jeu (affichage, vérification des lettres, etc.).
4. ``score.py`` : Gestion des scores et des statistiques.

**Exemple de résultat attendu** :
.. spoiler::
    .. code-block:: text
        >> === Jeu du Pendu === 
        >> 1. Nouvelle Partie
        >> 2. Afficher les Scores
        >> 3. Quitter
        >> Choix : 1 
        >> Entrez votre nom : Alice 
        >> Choisissez un niveau de difficulté : 
        >> 1. Facile 
        >> 2. Difficile
        >> Choix : 1 
        >> Mot à deviner : _ _ _ _ _ 
        >> Entrez une lettre : a 
        >> Mot à deviner : a _ _ _ _ 
        >> Nombre de tentatives restantes : 10 
        >> Entrez une lettre : z 
        >> Mot à deviner : a _ _ _ _ 
        >> Nombre de tentatives restantes : 9 

        # ... (Suite du jeu) 

        >> === Fin de la Partie === Alice, votre score est : 6
