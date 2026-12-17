.. slide::

.. GROUPE A
Chapitre 6 - Introduction à la Programmation Orientée Objet (POO)
=====================================
.. GROUPE B
Chapitre 7 - Introduction à la Programmation Orientée Objet (POO)
=====================================
.. FIN GROUPE

🎯 Objectifs du Chapitre
---------------------

.. important:: 
    - Découvrir la programmation orientée objet (POO) de manière progressive et intuitive.
    - Comprendre les concepts fondamentaux comme les classes, les objets, les attributs et les méthodes.
    - Apprendre à créer et manipuler des objets en Python.
    - Découvrir l'héritage : construire une classe à partir d'une autre.


.. slide::

📖 1. Qu’est-ce que la Programmation Orientée Objet ?
---------------------------------------------------

1.1 Définition
~~~~~~~~~~~~~~

La Programmation Orientée Objet (POO) est une manière de structurer un programme en organisant les données et les comportements en **objets**. Ces objets sont comme des "entités" qui regroupent :

- **Des données** (appelées **attributs**) : Ce que l'objet "possède".
- **Des comportements** (appelés **méthodes**) : Ce que l'objet "fait".

.. slide::
1.2 Une analogie simple
~~~~~~~~~~~~~~~~~~~~~~~

Imaginons que vous construisez un jeu qui simule un zoo. Dans ce zoo :

- Les animaux sont des **objets**.
- Chaque animal a des caractéristiques (**attributs**) comme un nom, une espèce et un âge.
- Chaque animal peut effectuer des actions (**méthodes**) comme manger, dormir ou émettre un son.

En POO, vous créez des "modèles" pour représenter ces animaux. Ces modèles sont appelés des **classes**.

.. slide::
1.3 Pourquoi utiliser la POO ?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- **Modéliser des concepts réels** : Facilite la représentation d'entités du monde réel (ex. : voiture, utilisateur).
- **Réutilisation du code** : Les classes peuvent être utilisées dans plusieurs parties d'un programme.
- **Modularité** : Le code est plus organisé et facile à comprendre.
- **Évolutivité** : Plus simple à maintenir et à étendre.

.. slide::
📖 2. Les concepts de base de la POO
---------------------------------

2.1 Classes et objets
~~~~~~~~~~~~~~~~~~~~~
.. note::
Une **classe** est un **modèle** ou un **plan** pour créer des objets. Par exemple, la classe "Animal" définit ce que chaque animal possédera comme attributs et méthodes.

.. note::
Un **objet** est une **instance** de cette classe. Par exemple, "Léo le lion" est un objet de la classe "Animal".

.. slide::
2.2 Attributs et méthodes
~~~~~~~~~~~~~~~~~~~~~~~~~
.. note::
Les **attributs** sont des **variables** qui stockent les **données** spécifiques à chaque objet.
.. warning::
Ex. : Le nom, l’âge ou la couleur d’un animal.
.. note::
Les **méthodes** sont des **fonctions** définies dans une classe, qui décrivent les **actions** possibles pour un objet.
.. warning::
Ex. : Manger, dormir ou rugir pour un animal.

.. slide::
📖 3. Première classe et premier objet
-----------------------------------

3.1 Définir une classe
~~~~~~~~~~~~~~~~~~~~~~
En Python, une classe est définie avec le mot-clé ``class``. Voici un exemple simple :
.. warning::
    Exemple de classe vide :
    .. code-block:: python

        # Définir une classe "Animal"
        class Animal:
            pass  # Pour l'instant, la classe est vide

.. slide::
3.2 Créer un objet
~~~~~~~~~~~~~~~~~~
Une fois la classe définie, vous pouvez créer un **objet** (ou **instance**) de cette classe en l’appelant comme une fonction.

.. warning::
    Exemple :
    .. code-block:: python

        # Créer un objet de la classe Animal
        mon_animal = Animal()
        print(mon_animal)
        
        >> <__main__.Animal object at 0x...>

.. slide::
3.3 Ajouter des attributs
~~~~~~~~~~~~~~~~~~~~~~~~~
Pour ajouter des **attributs** à un objet, on peut les affecter directement après la création de l'objet.
.. warning::
    Exemple :
    .. code-block:: python

        # Ajouter des attributs à l'objet
        mon_animal.nom = "Léo"
        mon_animal.age = 5

        # Afficher les attributs
        print(f"Nom : {mon_animal.nom}, Âge : {mon_animal.age}")
        >> Nom : Léo, Âge : 5

.. slide::
3.4 Ajouter un constructeur pour initialiser les attributs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Au lieu d’ajouter les attributs un par un, vous pouvez utiliser une méthode spéciale appelée **constructeur** pour les définir automatiquement à la création de l’objet. En Python, cette méthode est ``__init__``.

.. warning::
    Exemple :
    .. code-block:: python

        class Animal:
            def __init__(self, nom: str, age: int) -> None:
                self.nom = nom  # Attribut nom
                self.age = age  # Attribut âge

        # Créer un objet avec des attributs directement
        mon_animal = Animal("Léo", 5)
        print(f"Nom : {mon_animal.nom}, Âge : {mon_animal.age}")
        >> Nom : Léo, Âge : 5

.. slide::
3.5 Ajouter des méthodes
~~~~~~~~~~~~~~~~~~~~~~~~
Les **méthodes** sont des fonctions définies dans une classe qui décrivent les **actions d'un objet**. Elles utilisent toujours ``self`` comme premier paramètre pour accéder aux attributs de l'objet.

.. warning::
    Exemple :
    .. code-block:: python

        class Animal:
            def __init__(self, nom: str, age: int) -> None:
                self.nom = nom
                self.age = age

            def parler(self) -> None:
                print(f"{self.nom} fait un bruit.")

        # Créer un objet et appeler une méthode
        mon_animal = Animal("Léo", 5)
        mon_animal.parler()
        >> Léo fait un bruit.

.. slide::
.. warning::
    Exemple complet :
    .. code-block:: python
        class Animal:
            def __init__(self, nom: str, espece: str, age: int) -> None:
                self.nom = nom
                self.espece = espece
                self.age = age

            def manger(self) -> None:
                print(f"{self.nom} est en train de manger.")

            def se_presenter(self) -> None:
                print(f"Je suis {self.nom}, un {self.espece} de {self.age} ans.")

        # Créer des objets
        animal1 = Animal("Léo", "lion", 5)
        animal2 = Animal("Mimi", "chat", 2)

        # Utiliser les objets
        animal1.se_presenter() 
        animal2.manger()

        >> Je suis Léo, un lion de 5 ans.
        >> Mimi est en train de manger.

.. slide::
📖 4. Les attributs d'instance et le paramètre ``self``
-------------------------------------------------

4.1 Qu’est-ce que ``self`` ?
~~~~~~~~~~~~~~~~~~~~~~~~~~~
Dans une méthode d’une classe, ``self`` est une référence à l'objet sur lequel la méthode est appelée. Ce n'est pas un mot-clé de Python mais un simple nom de paramètre, que l'usage a fixé une fois pour toutes. Il permet d'accéder aux attributs et méthodes de l'objet à l'intérieur de la classe. 

.. note::
    - ``self`` doit être le **premier paramètre** de toutes les méthodes d'instance.  
    - Lorsque vous appelez une méthode sur un objet, Python passe automatiquement cet objet en tant qu'argument pour ``self``.

.. warning::
    Exemple :
    .. code-block:: python

        class Animal:
            def __init__(self, nom: str) -> None:
                self.nom = nom  # Attribut d'instance

            def parler(self) -> None:
                print(f"{self.nom} fait un bruit.")

        # Créer un objet
        chat = Animal("Mimi")
        chat.parler()

        >> Mimi fait un bruit.
        # Ici, "chat" est passé automatiquement à la méthode comme self.

.. slide::
4.2 Différence entre attributs d'instance et variables locales
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Un **attribut d’instance** est lié à l’objet (avec ``self.nom``). Il est accessible dans toutes les méthodes de l'objet.

Une **variable locale** est définie à l’intérieur d’une méthode : elle disparaît dès que la méthode se termine et n’est accessible nulle part ailleurs. Ce n’est pas un attribut : elle n’appartient pas à l’objet.

.. warning::
    Exemple :
    .. code-block:: python

        class Animal:
            def __init__(self, nom: str) -> None:
                self.nom = nom  # Attribut d'instance

            def description(self) -> None:
                variable_locale = "temporaire"  # Variable locale
                print(f"{self.nom} a une variable locale : {variable_locale}")

        chien = Animal("Rex")
        chien.description()
        >> Rex a une variable locale : temporaire

        print(variable_locale)
        # Erreur : variable_locale n'existe pas en dehors de la méthode.

.. slide::
📖 5. Méthodes spéciales : ``__str__`` pour personnaliser l'affichage
---------------------------------------------------------------

5.1 La méthode ``__str__``
~~~~~~~~~~~~~~~~~~~~~~~~~
La méthode spéciale ``__str__`` permet de définir ce qui sera affiché lorsque vous utilisez ``print()`` sur un objet.

.. warning::
    Exemple :
    .. code-block:: python

        class Animal:
            def __init__(self, nom: str, espece: str) -> None:
                self.nom = nom
                self.espece = espece

            def __str__(self) -> str:
                return f"{self.nom} est un {self.espece}."

        # Créer un objet
        chien = Animal("Rex", "chien")
        print(chien)
        >> Rex est un chien.

.. note::
    ``__str__`` **renvoie** le texte, elle ne l'affiche pas : c'est ``return``, pas ``print``. Avec un ``print`` à la place, Python s'arrête sur ``TypeError: __str__ returned non-string``.

.. slide::
5.2 Avantages de ``__str__``
~~~~~~~~~~~~~~~~~~~~~~~~~~~
- Rendre les objets plus lisibles et compréhensibles.
- Faciliter le débogage et l’affichage des informations.


.. slide::
📖 6. Variables et méthodes de classe
---------------------------------------------

6.1 Variables de classe
~~~~~~~~~~~~~~~~~~~~~~~~
.. note::
    Une **variable de classe** est une variable partagée par toutes les instances d’une classe. Contrairement aux **attributs d’instance**, qui sont propres à chaque objet, une variable de classe est unique pour la classe entière.

.. warning::
    Exemple :
    .. code-block:: python

        class Animal:
            population = 0  # Variable de classe

            def __init__(self, nom: str) -> None:
                self.nom = nom  # Attribut d'instance
                Animal.population += 1  # Incrémente la population

        # Créer des instances
        animal1 = Animal("Léo")
        animal2 = Animal("Mimi")

        print(f"Population totale : {Animal.population}")

        # La variable de classe est partagée par toutes les instances
        print(animal1.population)
        print(animal2.population)

        >> Population totale : 2
        >> 2
        >> 2

.. slide::
6.2 Méthodes de classe
~~~~~~~~~~~~~~~~~~~~~~~
.. note::
    Une **méthode de classe** agit sur la classe elle-même, pas sur une instance particulière. Pour définir une méthode de classe, on utilise le décorateur ``@classmethod`` et un paramètre ``cls`` (référence à la classe). Un **décorateur** s'écrit ``@nom`` sur la ligne qui précède un ``def`` : il enveloppe la fonction qui suit pour en modifier le comportement. Ici, ``@classmethod`` fait recevoir à la méthode la classe (``cls``) au lieu d'un objet (``self``).

.. warning::
    Exemple :
    .. code-block:: python

        class Animal:
            population = 0  # Variable de classe

            def __init__(self, nom: str) -> None:
                self.nom = nom
                Animal.population += 1

            @classmethod
            def afficher_population(cls) -> None:
                print(f"Population totale : {cls.population}")

        # Appeler la méthode de classe
        Animal.afficher_population()
        lion = Animal("Léo")
        Animal.afficher_population()

        >> Population totale : 0
        >> Population totale : 1

.. slide::
📖 7. Héritage
--------------

7.1 Qu’est-ce que l’héritage ?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
.. note::
    L’**héritage** permet de créer une nouvelle classe (appelée **classe enfant**) à partir d’une classe existante (appelée **classe parent**). La classe enfant hérite des attributs et méthodes de la classe parent, mais peut aussi ajouter ou modifier des fonctionnalités.

.. slide::
7.2 Exemple simple d’héritage
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Imaginons une classe parent ``Animal`` et une classe enfant ``Chien``.

.. warning::
    Exemple :
    .. code-block:: python

        class Animal:
            def __init__(self, nom: str) -> None:
                self.nom = nom

            def parler(self) -> None:
                print(f"{self.nom} fait un bruit.")

        # Classe enfant
        class Chien(Animal):
            def __init__(self, nom: str) -> None:
                super().__init__(nom)

            def parler(self) -> None:
                print(f"{self.nom} aboie.")

        # Créer des objets
        animal = Animal("Léo")
        chien = Chien("Rex")

        animal.parler()  
        chien.parler()

        >> Léo fait un bruit.
        >> Rex aboie.

.. GROUPE A
.. slide::
7.3 Compléter une méthode du parent avec ``super()``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Une classe enfant peut **redéfinir** une méthode du parent, comme ``parler`` ci-dessus. Mais souvent, on veut seulement **compléter** ce que fait le parent : on appelle alors sa méthode avec ``super()``, puis on ajoute ce qui est propre à l'enfant. C'est déjà ce que fait ``super().__init__(nom)`` dans le constructeur.

.. warning::
    Exemple :
    .. code-block:: python

        class Animal:
            def __init__(self, nom: str) -> None:
                self.nom = nom

            def decrire(self) -> str:
                return f"Je m'appelle {self.nom}"

        class Chien(Animal):
            def __init__(self, nom: str, race: str) -> None:
                super().__init__(nom)  # le parent s'occupe du nom
                self.race = race       # l'enfant ajoute la race

            def decrire(self) -> str:
                return super().decrire() + f" et je suis un {self.race}"

        rex = Chien("Rex", "labrador")
        print(rex.decrire())

        >> Je m'appelle Rex et je suis un labrador

.. slide::
7.4 Le polymorphisme
~~~~~~~~~~~~~~~~~~~~
.. note::
    Le **polymorphisme** permet d'appeler la même méthode sur des objets de classes différentes : chaque objet exécute **sa propre version** de la méthode. Le code qui appelle la méthode n'a pas besoin de connaître la classe exacte de l'objet.

.. warning::
    Exemple :
    .. code-block:: python

        class Animal:
            def __init__(self, nom: str) -> None:
                self.nom = nom

            def parler(self) -> None:
                print(f"{self.nom} fait un bruit.")

        class Chien(Animal):
            def parler(self) -> None:
                print(f"{self.nom} aboie.")

        class Chat(Animal):
            def parler(self) -> None:
                print(f"{self.nom} miaule.")

        animaux = [Chien("Rex"), Chat("Mimi"), Animal("Léo")]
        for animal in animaux:
            animal.parler()  # chaque objet utilise sa propre version de parler

        >> Rex aboie.
        >> Mimi miaule.
        >> Léo fait un bruit.

Ici, ``Chien`` et ``Chat`` n'ont pas de constructeur : ils utilisent celui de ``Animal``, dont ils héritent.

.. slide::
7.5 Tester la classe d'un objet avec ``isinstance``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
La fonction ``isinstance(objet, Classe)`` renvoie ``True`` si l'objet est une instance de cette classe **ou de l'une de ses classes enfants** : un chien est donc aussi un animal.

.. warning::
    Exemple (avec les classes de l'exemple précédent) :
    .. code-block:: python

        rex = Chien("Rex")
        print(isinstance(rex, Chien))
        print(isinstance(rex, Animal))
        print(isinstance(rex, Chat))

        >> True
        >> True
        >> False

.. note::
    Préférez le polymorphisme à une suite de ``if isinstance(...)`` : ``isinstance`` sert surtout quand une action n'a de sens que pour certaines classes.

.. slide::
7.6 Des objets qui contiennent des objets
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Un attribut peut contenir un autre objet, ou une liste d'objets : on parle de **composition**. Par exemple, un refuge contient des animaux.

.. warning::
    Exemple (avec les classes de l'exemple précédent) :
    .. code-block:: python

        class Refuge:
            def __init__(self, nom: str) -> None:
                self.nom = nom
                self.animaux = []  # une liste d'objets Animal

            def accueillir(self, animal: Animal) -> None:
                self.animaux.append(animal)

            def faire_parler(self) -> None:
                for animal in self.animaux:
                    animal.parler()

        refuge = Refuge("Les Pattes Douces")
        refuge.accueillir(Chien("Rex"))
        refuge.accueillir(Chat("Mimi"))
        refuge.faire_parler()

        >> Rex aboie.
        >> Mimi miaule.

L'héritage exprime une relation « est un » (un chien **est un** animal) ; la composition exprime une relation « a un » (un refuge **a des** animaux).
.. FIN GROUPE

.. slide::
.. GROUPE A
✏️ Exercice 20 : Classe Personne
------------------------------------------
.. GROUPE B
✏️ Exercice 17 : Classe Personne
------------------------------------------
.. FIN GROUPE

.. step:: reset
    Définissez une classe ``Personne`` avec les attributs ``nom`` et ``age``.
.. step::
    Ajoutez une méthode ``se_presenter`` qui affiche : "Je m'appelle [nom] et j'ai [age] ans."
.. step::
    Créez deux objets ``Personne`` et appelez leur méthode ``se_presenter``.
.. step::
    Ajoutez une méthode ``est_majeur`` qui renvoie ``True`` si l’âge est supérieur ou égal à 18, sinon ``False``.
.. step::
    Créez un objet et affichez un message indiquant si la personne est majeure.

.. slide::
.. GROUPE A
✏️ Exercice 21 : Classe Voiture
-------------------------------
.. GROUPE B
✏️ Exercice 18 : Classe Voiture
-------------------------------
.. FIN GROUPE

.. step:: reset
    Définissez une classe ``Voiture`` avec les attributs ``marque``, ``modele`` et ``annee``.
.. step::
    Ajoutez une méthode ``decrire`` qui affiche les informations sur la voiture.
.. step::
    Créez un objet ``Voiture`` et utilisez la méthode ``decrire``.
.. step::
    Ajoutez à chaque voiture un attribut ``distance``, initialisé à 0 dans le constructeur, pour stocker la distance qu'elle a parcourue.
.. step::
    Ajoutez une méthode ``avancer`` qui augmente cette distance d'un nombre de kilomètres donné.
.. step::
    Affichez la distance totale parcourue après plusieurs appels à ``avancer``.

.. GROUPE B
.. slide::
✏️ Exercice 19 : Gestion d’une bibliothèque
---------------------------------------------

.. step:: reset
    Créez une classe ``Livre`` avec les attributs ``titre``, ``auteur`` et ``disponible`` (booléen).
.. step::
    Ajoutez les méthodes :

        - ``emprunter`` : marque le livre comme emprunté si disponible.
        - ``retourner`` : marque le livre comme disponible.
.. step::
    Testez en créant plusieurs livres et en appelant ces méthodes.

.. slide::
✏️ Exercice 20 : Classe Compte Bancaire
----------------------------------------

.. step:: reset
    Créez une classe ``CompteBancaire`` avec :

        - Un attribut ``titulaire`` pour le nom du titulaire.
        - Un attribut ``solde`` initialisé à 0.
.. step::
    Ajoutez les méthodes :

        - ``deposer`` pour ajouter de l'argent au solde.
        - ``retirer`` pour retirer de l'argent si le solde est suffisant.
        - ``afficher_solde`` pour afficher le solde actuel.
.. step::
    Testez la classe avec plusieurs opérations.
.. FIN GROUPE

.. slide::
.. GROUPE A
✏️ Exercice 22 : Classe Employe avec variable de classe
-------------------------------------------------------
.. GROUPE B
✏️ Exercice 21 : Classe Employe avec variable de classe
----------------------------------------
.. FIN GROUPE

.. step:: reset
    Créez une classe ``Employe`` avec les attributs ``nom`` et ``salaire``.
.. step::
    Ajoutez une **variable de classe** ``nombre_employes``, initialisée à 0.
.. step::
    Dans le constructeur, augmentez la variable ``nombre_employes`` de 1 à chaque création d’un employé.
.. step::
    Ajoutez une méthode ``afficher_nombre_employes`` (méthode de classe) qui affiche le nombre total d’employés.
.. step::
    Créez plusieurs employés et utilisez la méthode pour afficher le nombre total d’employés créés.

.. slide::
.. GROUPE A
✏️ Exercice 23 : Usine de jouets
--------------------------------
.. GROUPE B
✏️ Exercice 22 : Usine de jouets
--------------------------------
.. FIN GROUPE

.. step:: reset
    Créez une classe ``Jouet`` avec :

        - Un attribut ``nom`` (le nom du jouet).
        - Une méthode ``description()`` qui affiche : ``"Ceci est un jouet nommé [nom]"``.
.. step:: 
    Créez deux classes enfants ``Peluche`` et ``Voiture`` qui héritent de ``Jouet`` :

    .. note::
        Vous avez déjà écrit une classe ``Voiture`` à l'exercice précédent. Dans un même fichier, cette nouvelle définition remplacerait l'ancienne sans prévenir : travaillez dans un fichier séparé.

        - **Classe ``Peluche``** :
            - Ajoutez un attribut ``matiere`` (par exemple : ``"coton"``).
            - Ajoutez une méthode ``serrer()`` qui affiche : ``"Vous serrez [nom] en peluche, en [matiere], c'est si doux !"``.

        - **Classe ``Voiture``** :
            - Ajoutez un attribut ``vitesse_max`` (en km/h).
            - Ajoutez une méthode ``conduire()`` qui affiche : ``"Vous conduisez [nom], elle peut aller jusqu'à [vitesse_max] km/h !"``.
.. step:: 
    Testez votre code :

        - Créez un objet de chaque classe enfant.
        - Appelez les méthodes ``description()``, ``serrer()`` et ``conduire()``.

Exemple de sortie attendue :

.. code-block:: text

    >> Ceci est un jouet nommé Ours
    >> Vous serrez Ours en peluche, en coton, c'est si doux !
    >> Ceci est un jouet nommé Ferrari
    >> Vous conduisez Ferrari, elle peut aller jusqu'à 300 km/h !

.. GROUPE A
.. slide::
✏️ Exercice 24 : Personnages de jeu
-----------------------------------

Dans cet exercice, vous allez créer les personnages d'un petit jeu de combat. Écrivez les classes dans un fichier ``personnages.py`` et le reste (fonction de combat et tests) dans un fichier ``main.py`` qui les importe : l'exercice suivant réutilisera ``personnages.py``.

.. step:: reset
    **La classe parent** : créez une classe ``Personnage`` avec :

        - Un constructeur ``__init__(self, nom: str, pv: int, force: int)`` qui crée les attributs ``nom``, ``pv`` (points de vie), ``pv_max`` (les PV de départ) et ``force``.
        - Une méthode ``__str__`` qui renvoie par exemple ``"Conan (46/60 PV)"``.
        - ``est_vivant(self) -> bool`` : renvoie ``True`` si les PV sont strictement positifs.
        - ``recevoir_degats(self, degats: int) -> None`` : retire les dégâts des PV, sans descendre sous 0, et affiche ``"[nom] perd [degats] PV, il lui en reste [pv]."``.
        - ``attaquer(self, cible: "Personnage") -> None`` : affiche ``"[nom] attaque [nom de la cible]."``, puis inflige ``force`` dégâts à la cible.

.. step::
    **Le guerrier** : la classe ``Guerrier`` hérite de ``Personnage``. Son constructeur ne prend que le nom (60 PV, force 12) et ajoute un attribut ``armure`` qui vaut 4. Redéfinissez ``recevoir_degats`` : l'armure retire ``armure`` aux dégâts reçus, mais le guerrier perd toujours au moins 1 PV. Affichez ``"L'armure de [nom] absorbe [x] dégâts."``, où ``[x]`` est la différence entre les dégâts reçus et ceux qui passent — elle vaut ``armure``, sauf quand le plancher d'un PV s'applique. Puis appelez la méthode du parent avec ``super()``.

.. step::
    **Le mage** : la classe ``Mage`` (50 PV, force 6) a un attribut ``mana`` qui vaut 30. Redéfinissez ``attaquer`` : tant qu'il lui reste au moins 10 de mana, le mage en dépense 10 pour lancer une boule de feu qui inflige 3 fois sa force (``"[nom] lance une boule de feu sur [cible] !"``). Sinon, il fait l'attaque normale du parent.

.. step::
    **L'archer** : la classe ``Archer`` (50 PV, force 8) compte ses tirs. Une attaque sur trois est un tir critique qui inflige le double de sa force (``"[nom] tire sur [cible] : tir critique !"``) ; les autres sont des attaques normales.

.. step::
    **Le combat** : dans ``main.py``, écrivez une fonction ``combat(a: Personnage, b: Personnage) -> Personnage`` qui fait combattre deux personnages tour par tour (``a`` attaque, puis ``b`` riposte s'il est encore vivant) jusqu'à ce que l'un d'eux tombe, et renvoie le gagnant. Cette fonction ne doit jamais tester la classe des personnages : grâce au polymorphisme, chacun attaque et encaisse à sa façon.

.. step::
    Créez un guerrier, un mage et un archer, affichez-les, puis faites combattre le guerrier et le mage. Essayez aussi les autres combinaisons.

.. note::
    Les guillemets de ``cible: "Personnage"`` sont nécessaires : à l'intérieur de la classe ``Personnage``, cette classe n'est pas encore entièrement définie.

**Exemple de résultat attendu** :
.. spoiler::
    .. code-block:: text
        >> Conan (60/60 PV)
        >> Merlin (50/50 PV)
        >> Robin (50/50 PV)
        >>
        >> === Conan (60/60 PV) contre Merlin (50/50 PV) ===
        >> --- Tour 1 ---
        >> Conan attaque Merlin.
        >> Merlin perd 12 PV, il lui en reste 38.
        >> Merlin lance une boule de feu sur Conan !
        >> L'armure de Conan absorbe 4 dégâts.
        >> Conan perd 14 PV, il lui en reste 46.
        >> --- Tour 2 ---
        >> Conan attaque Merlin.
        >> Merlin perd 12 PV, il lui en reste 26.
        >> Merlin lance une boule de feu sur Conan !
        >> L'armure de Conan absorbe 4 dégâts.
        >> Conan perd 14 PV, il lui en reste 32.
        >> --- Tour 3 ---
        >> Conan attaque Merlin.
        >> Merlin perd 12 PV, il lui en reste 14.
        >> Merlin lance une boule de feu sur Conan !
        >> L'armure de Conan absorbe 4 dégâts.
        >> Conan perd 14 PV, il lui en reste 18.
        >> --- Tour 4 ---
        >> Conan attaque Merlin.
        >> Merlin perd 12 PV, il lui en reste 2.
        >> Merlin attaque Conan.
        >> L'armure de Conan absorbe 4 dégâts.
        >> Conan perd 2 PV, il lui en reste 16.
        >> --- Tour 5 ---
        >> Conan attaque Merlin.
        >> Merlin perd 12 PV, il lui en reste 0.
        >> Conan remporte le combat !

.. slide::
✏️ Exercice 25 : Le Donjon
--------------------------

Pour terminer ce chapitre, vous allez écrire un petit jeu de rôle : votre héros traverse les salles d'un donjon, combat des monstres, ramasse des objets et doit vaincre le dragon qui garde la sortie. Ce programme réutilise les personnages de l'exercice 24 et mobilise tout le chapitre : héritage, ``super()``, polymorphisme, ``isinstance`` et composition.

**Organisation des fichiers** :

.. code-block:: bash
    .                     # Répertoire de travail (Exercice25/)
    │
    ├── personnages.py    # Personnage, Heros, Guerrier, Mage, Archer
    ├── monstres.py       # Monstre, Gobelin, Squelette, Dragon
    ├── objets.py         # Objet, Potion, Arme, Armure
    ├── lieux.py          # Salle, Donjon
    └── main.py           # Création du héros et du donjon, boucle de jeu

**Hiérarchie des classes** :

.. code-block:: text
    Personnage                 Objet
    ├── Heros                  ├── Potion
    │   ├── Guerrier           ├── Arme
    │   ├── Mage               └── Armure
    │   └── Archer
    └── Monstre
        ├── Gobelin
        ├── Squelette
        └── Dragon

**Consignes** :

.. step:: reset
    **Les héros (``personnages.py``)** : reprenez le fichier ``personnages.py`` de l'exercice 24. Ajoutez une classe ``Heros`` qui hérite de ``Personnage``, et faites hériter ``Guerrier``, ``Mage`` et ``Archer`` de ``Heros`` au lieu de ``Personnage``. Écrivez son constructeur ``__init__(self, nom: str, pv: int, force: int)`` : il passe les trois paramètres au parent avec ``super()``, puis crée l'attribut ``inventaire``, une liste d'objets vide. C'est lui que les ``super().__init__(nom, 60, 12)`` des trois classes de héros appelleront désormais. Un héros a aussi les méthodes :

        - ``ramasser(self, objet: "Objet") -> None`` : ajoute l'objet à l'inventaire et affiche ``"[nom] ramasse : [objet]."``.
        - ``afficher_inventaire(self) -> None`` : affiche les objets numérotés à partir de 1, ou ``"Inventaire vide."``.
        - ``utiliser(self, numero: int) -> bool`` : utilise l'objet n° ``numero``. L'objet ne quitte l'inventaire que s'il a servi : la méthode renvoie alors ``True``, sinon ``False``.

.. step::
    **Les monstres (``monstres.py``)** : une classe ``Monstre`` hérite de ``Personnage`` et ajoute une méthode ``apparaitre(self) -> None`` qui affiche ``"[nom] surgit ! [monstre]"``. Ses classes enfants n'ont aucun paramètre :

        - ``Gobelin`` (20 PV, force 5) : un monstre ordinaire, qui ne redéfinit rien.
        - ``Squelette`` (20 PV, force 7) : la première fois que ses PV tombent à 0, il se relève avec 10 PV. Redéfinissez ``recevoir_degats`` en appelant d'abord la méthode du parent.
        - ``Dragon`` (50 PV, force 10) : une attaque sur trois, il crache du feu et inflige le double de sa force.

.. step::
    **Les objets (``objets.py``)** : une classe ``Objet`` avec les attributs ``nom`` et ``description``, une méthode ``__str__`` qui renvoie par exemple ``"Potion (rend 30 PV)"``, et une méthode ``utiliser(self, heros: Heros) -> bool`` qui affiche que l'objet ne sert à rien et renvoie ``False``. Chaque classe enfant redéfinit ``utiliser`` et renvoie ``True`` quand l'objet a servi :

        - ``Potion(soin: int = 30)`` : rend ``soin`` PV au héros, sans dépasser ses PV maximum.
        - ``Arme(nom: str, bonus: int)`` : augmente la force du héros de ``bonus``.
        - ``Armure(nom: str, bonus: int)`` : augmente l'armure du héros de ``bonus``. Seul un guerrier peut la porter (utilisez ``isinstance``) : pour les autres héros, elle est « trop lourde » et reste dans l'inventaire.

.. step::
    **Le donjon (``lieux.py``)** :

        - ``Salle(nom: str, description: str, monstre: Monstre | None = None, objet: Objet | None = None)`` : une salle contient au plus un monstre et un objet. Sa méthode ``decrire(self) -> None`` affiche son nom et sa description.
        - ``Donjon(salles: list[Salle])`` : le héros parcourt les salles dans l'ordre. Le donjon mémorise la salle où il se trouve et propose les méthodes ``salle_actuelle(self) -> Salle``, ``avancer(self) -> None`` et ``est_termine(self) -> bool``.

.. step::
    **Le jeu (``main.py``)** :

        - Demandez le nom du héros et sa classe (guerrier, mage ou archer), puis créez le donjon ci-dessous.
        - Dans chaque salle, affichez la description. S'il y a un monstre, lancez un combat ; une fois le monstre vaincu, le héros ramasse l'objet de la salle s'il y en a un.
        - Un combat se joue au tour par tour : le joueur choisit d'attaquer ou d'utiliser un objet de son inventaire, puis le monstre riposte s'il est encore vivant. Une action qui n'a pas eu lieu (objet refusé, choix invalide) ne coûte pas de tour.
        - La partie s'arrête quand le héros meurt, ou quand il sort du donjon après avoir vaincu le dragon.

    .. code-block:: python
        donjon = Donjon([
            Salle("L'entrée", "Une lourde porte se referme derrière vous.", objet=Potion()),
            Salle("Le couloir", "Des traces de griffes couvrent le sol.", monstre=Gobelin(), objet=Potion()),
            Salle("L'armurerie", "Des râteliers poussiéreux longent les murs.", objet=Arme("Épée", 4)),
            Salle("La crypte", "Des ossements craquent sous vos pas.",
                  monstre=Squelette(), objet=Armure("Cotte de mailles", 3)),
            Salle("Le repaire du dragon", "Une chaleur étouffante vous saisit.", monstre=Dragon()),
        ])

.. step::
    **Bonus** :

        - Ajoutez un nouveau héros (par exemple un ``Voleur`` qui esquive une attaque sur deux) et un nouveau monstre, sans modifier le code du combat.
        - Décrivez le donjon dans un fichier texte, une salle par ligne, et créez-le en lisant ce fichier.
        - Permettez de sauvegarder la partie dans un fichier pour la reprendre plus tard.

**Exemple de résultat attendu** (une partie complète avec un mage) :
.. spoiler::
    .. code-block:: text
        >> === Le Donjon ===
        >> Nom de votre héros : Merlin
        >> 1. Guerrier  2. Mage  3. Archer
        >> Classe : 2
        >>
        >> == L'entrée ==
        >> Une lourde porte se referme derrière vous.
        >> Merlin ramasse : Potion (rend 30 PV).
        >>
        >> == Le couloir ==
        >> Des traces de griffes couvrent le sol.
        >> Gobelin surgit ! Gobelin (20/20 PV)
        >> Merlin (50/50 PV) contre Gobelin (20/20 PV)
        >> 1. Attaquer  2. Utiliser un objet : 1
        >> Merlin lance une boule de feu sur Gobelin !
        >> Gobelin perd 18 PV, il lui en reste 2.
        >> Gobelin attaque Merlin.
        >> Merlin perd 5 PV, il lui en reste 45.
        >> Merlin (45/50 PV) contre Gobelin (2/20 PV)
        >> 1. Attaquer  2. Utiliser un objet : 1
        >> Merlin lance une boule de feu sur Gobelin !
        >> Gobelin perd 18 PV, il lui en reste 0.
        >> Gobelin est vaincu !
        >> Merlin ramasse : Potion (rend 30 PV).
        >>
        >> == L'armurerie ==
        >> Des râteliers poussiéreux longent les murs.
        >> Merlin ramasse : Épée (+4 de force).
        >>
        >> == La crypte ==
        >> Des ossements craquent sous vos pas.
        >> Squelette surgit ! Squelette (20/20 PV)
        >> Merlin (45/50 PV) contre Squelette (20/20 PV)
        >> 1. Attaquer  2. Utiliser un objet : 2
        >> 1. Potion (rend 30 PV)
        >> 2. Potion (rend 30 PV)
        >> 3. Épée (+4 de force)
        >> Numéro de l'objet : 3
        >> Merlin s'équipe : Épée. Sa force passe à 10.
        >> Squelette attaque Merlin.
        >> Merlin perd 7 PV, il lui en reste 38.
        >> Merlin (38/50 PV) contre Squelette (20/20 PV)
        >> 1. Attaquer  2. Utiliser un objet : 1
        >> Merlin lance une boule de feu sur Squelette !
        >> Squelette perd 30 PV, il lui en reste 0.
        >> Les os du Squelette se rassemblent : il se relève avec 10 PV !
        >> Squelette attaque Merlin.
        >> Merlin perd 7 PV, il lui en reste 31.
        >> Merlin (31/50 PV) contre Squelette (10/20 PV)
        >> 1. Attaquer  2. Utiliser un objet : 1
        >> Merlin attaque Squelette.
        >> Squelette perd 10 PV, il lui en reste 0.
        >> Squelette est vaincu !
        >> Merlin ramasse : Cotte de mailles (+3 d'armure, guerrier seulement).
        >>
        >> == Le repaire du dragon ==
        >> Une chaleur étouffante vous saisit.
        >> Dragon surgit ! Dragon (50/50 PV)
        >> Merlin (31/50 PV) contre Dragon (50/50 PV)
        >> 1. Attaquer  2. Utiliser un objet : 2
        >> 1. Potion (rend 30 PV)
        >> 2. Potion (rend 30 PV)
        >> 3. Cotte de mailles (+3 d'armure, guerrier seulement)
        >> Numéro de l'objet : 3
        >> Cotte de mailles est trop lourde : seul un guerrier peut la porter.
        >> Merlin (31/50 PV) contre Dragon (50/50 PV)
        >> 1. Attaquer  2. Utiliser un objet : 1
        >> Merlin attaque Dragon.
        >> Dragon perd 10 PV, il lui en reste 40.
        >> Dragon attaque Merlin.
        >> Merlin perd 10 PV, il lui en reste 21.
        >> Merlin (21/50 PV) contre Dragon (40/50 PV)
        >> 1. Attaquer  2. Utiliser un objet : 1
        >> Merlin attaque Dragon.
        >> Dragon perd 10 PV, il lui en reste 30.
        >> Dragon attaque Merlin.
        >> Merlin perd 10 PV, il lui en reste 11.
        >> Merlin (11/50 PV) contre Dragon (30/50 PV)
        >> 1. Attaquer  2. Utiliser un objet : 2
        >> 1. Potion (rend 30 PV)
        >> 2. Potion (rend 30 PV)
        >> 3. Cotte de mailles (+3 d'armure, guerrier seulement)
        >> Numéro de l'objet : 1
        >> Merlin boit la potion et récupère 30 PV.
        >> Le Dragon crache du feu sur Merlin !
        >> Merlin perd 20 PV, il lui en reste 21.
        >> Merlin (21/50 PV) contre Dragon (30/50 PV)
        >> 1. Attaquer  2. Utiliser un objet : 1
        >> Merlin attaque Dragon.
        >> Dragon perd 10 PV, il lui en reste 20.
        >> Dragon attaque Merlin.
        >> Merlin perd 10 PV, il lui en reste 11.
        >> Merlin (11/50 PV) contre Dragon (20/50 PV)
        >> 1. Attaquer  2. Utiliser un objet : 2
        >> 1. Potion (rend 30 PV)
        >> 2. Cotte de mailles (+3 d'armure, guerrier seulement)
        >> Numéro de l'objet : 1
        >> Merlin boit la potion et récupère 30 PV.
        >> Dragon attaque Merlin.
        >> Merlin perd 10 PV, il lui en reste 31.
        >> Merlin (31/50 PV) contre Dragon (20/50 PV)
        >> 1. Attaquer  2. Utiliser un objet : 1
        >> Merlin attaque Dragon.
        >> Dragon perd 10 PV, il lui en reste 10.
        >> Le Dragon crache du feu sur Merlin !
        >> Merlin perd 20 PV, il lui en reste 11.
        >> Merlin (11/50 PV) contre Dragon (10/50 PV)
        >> 1. Attaquer  2. Utiliser un objet : 1
        >> Merlin attaque Dragon.
        >> Dragon perd 10 PV, il lui en reste 0.
        >> Dragon est vaincu !
        >>
        >> Victoire ! Merlin a vaincu le dragon et sort du donjon avec 11 PV.
.. FIN GROUPE

.. MASQUER
.. slide::
✅ Récapitulatif de Chapitre
----------------------------

.. recap::

    .. carte:: ``self``, l'objet courant

        .. code-block:: python

            class Compteur:
                def __init__(self):
                    self.n = 0

                def ajouter(self):
                    self.n += 1

            c = Compteur()
            c.ajouter()
            print(c.n)

            >> 1

        ``self`` désigne l'objet sur lequel la méthode est appelée. Premier paramètre de chaque méthode, il ne s'écrit jamais à l'appel.

    .. carte:: Attribut ou variable locale

        .. code-block:: python

            class Panier:
                def __init__(self):
                    self.total = 0

                def ajouter(self, x):
                    self.total += x
                    n = x * 2

            panier = Panier()
            panier.ajouter(5)
            print(panier.total)

            >> 5

        ``self.total`` appartient à l'objet et se retrouve d'un appel à l'autre. ``n``, écrit sans ``self.``, disparaît dès que la méthode se termine.

    .. carte:: Variable de classe

        .. code-block:: python

            class Chat:
                nombre = 0

                def __init__(self):
                    Chat.nombre += 1

            Chat()
            Chat()
            print(Chat.nombre)

            >> 2

        Une variable de classe est partagée par tous les objets ; un attribut d'instance n'appartient qu'à un seul.

    .. carte:: Méthode de classe

        .. code-block:: python

            class Chat:
                nombre = 0

                @classmethod
                def combien(cls):
                    return cls.nombre

            Chat.combien()

        ``@classmethod`` est un décorateur : il fait recevoir à la méthode la classe (``cls``) au lieu d'un objet (``self``). Elle s'appelle sur la classe, sans créer d'objet.

    .. carte:: L'héritage

        .. code-block:: python

            class Animal:
                def parler(self):
                    print("Un bruit.")

            class Chien(Animal):
                def parler(self):
                    print("Ouaf !")

        L'enfant reçoit tout ce que le parent sait faire. Redéfinir une méthode du même nom remplace la version du parent pour ses objets à lui.

.. GROUPE A
    .. carte:: Compléter le parent

        .. code-block:: python

            # dans la classe Chien
            def decrire(self):
                d = super().decrire()
                return d + " (chien)"

        ``super()`` donne accès au parent : on reprend ce qu'il fait, puis on ajoute. C'est déjà ce que fait ``super().__init__(nom)`` dans un constructeur.

    .. carte:: Le polymorphisme

        .. code-block:: python

            class Chat(Animal):
                def parler(self):
                    print("Miaou !")

            zoo = [Chien(), Chat()]

            for a in zoo:
                a.parler()

            >> Ouaf !
            >> Miaou !

        Le même appel exécute la version de chaque classe. Le code qui appelle n'a pas besoin de savoir à quelle classe l'objet appartient.

    .. carte:: Tester la classe d'un objet

        .. code-block:: python

            rex = Chien()

            isinstance(rex, Chien)
            isinstance(rex, Animal)
            isinstance(rex, Chat)

        Les deux premiers appels rendent ``True``, le troisième ``False`` : c'est vrai aussi pour les classes parentes, un chien est aussi un animal. À garder pour les cas où une action n'a de sens que pour certaines classes ; ailleurs, le polymorphisme fait mieux.

    .. carte:: Hériter ou contenir

        .. code-block:: python

            class Refuge:
                def __init__(self):
                    self.animaux = []

            r = Refuge()
            r.animaux.append(rex)

        L'héritage dit « est un » : un chien **est un** animal. La composition dit « a un » : un refuge **a des** animaux, rangés dans un de ses attributs.
.. FIN GROUPE

    .. carte:: Pièges à éviter

        * ``self`` oublié en premier paramètre d'une méthode : Python lève un ``TypeError`` à l'appel.
        * Une variable écrite sans ``self.`` dans une méthode : elle est perdue dès que la méthode se termine.
        * ``__str__`` qui affiche au lieu de renvoyer : c'est ``return``, pas ``print``.
        * ``self.nombre += 1`` sur une variable de classe : cela crée un attribut d'instance au lieu de modifier la valeur commune. Écrire ``Chat.nombre += 1``.

    .. carte:: Anatomie d'une classe

        .. code-block:: python

            class Chien:
                espece = "canidé"

                def __init__(self, nom: str) -> None:
                    self.nom = nom

                def aboyer(self) -> None:
                    print(f"{self.nom} aboie.")

                def __str__(self) -> str:
                    return f"{self.nom} ({Chien.espece})"

            rex = Chien("Rex")
            rex.aboyer()
            print(rex)

            >> Rex aboie.
            >> Rex (canidé)

        +-----------------------+----------------------------------------------------------------------------------------------+
        | ``espece = "canidé"`` | Variable de classe : une seule valeur, partagée par tous les chiens                          |
        +-----------------------+----------------------------------------------------------------------------------------------+
        | ``__init__``          | Le constructeur : Python l'appelle à la création et pose les attributs                       |
        +-----------------------+----------------------------------------------------------------------------------------------+
        | ``self.nom``          | Attribut d'instance : chaque objet a le sien                                                 |
        +-----------------------+----------------------------------------------------------------------------------------------+
        | ``aboyer``            | Une méthode : une action de l'objet, qui reçoit ``self`` en premier                          |
        +-----------------------+----------------------------------------------------------------------------------------------+
        | ``__str__``           | Ce que ``print`` affiche de l'objet : la méthode **renvoie** le texte, elle ne l'affiche pas |
        +-----------------------+----------------------------------------------------------------------------------------------+
        | ``Chien("Rex")``      | Crée l'objet, ce qui appelle ``__init__``                                                    |
        +-----------------------+----------------------------------------------------------------------------------------------+
.. FIN MASQUER

.. slide::
🏋️ Exercices supplémentaires
----------------------------

Refaites les exercices supplémentaires des chapitres précédents en utilisant la Programmation Orientée Objet.
