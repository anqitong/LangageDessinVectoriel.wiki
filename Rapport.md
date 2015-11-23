
#Langage de dessin vectoriel

#Rendu final

23/11/2015

Thomas Garesse

Anqi Tong

Xiaxing Shi


##Projet:

Conception d’un programme en java capable, grâce à des instructions utilisateur, de créer et visualiser un dessin vectoriel.

##Définition du langage de dessin : 

Nous avons utilisé trois langages de dessin:

- Le premier langage de dessin employé est Java, embarqué dans l’application codée elle-même en Java. L’utilisateur le saisira dans la classe Draw (des exemples y sont déjà incorporés).

- Le second est un langage Java de plus haut niveau. Celui-ci est plus intuitif et plus facile à manipuler pour un utilisateur. Il est à implémenter dans la classe Painting.

- Le troisième est une interface homme machine. Elle est encore plus facile à utiliser pour un utilisateur lambda et lui dédouane de tout code (même si le code produit est affiché et peut être modifier par l’utilisateur).

Même si en théorie chaque langage, que nous appellerons “input”, peut produire exactement les mêmes résultat, plus le langage est haut, plus l’utilisateur est contraint dans un certain sens et des actions sont automatiquement réalisés.

Cependant il est toujours possible d’arriver au même résultat, et c’est le but de la structure utilisée qui à un modèle fixé et des inputs (et outputs) qui sont interchangeables. C’est cela qui permet au logiciel d’être extensible.

Par exemple, dans le code java, on peut insérer une image dans une autre, ce qui n’est pas possible avec l’interface GUI, sauf en y modifiant le code affiché pour le fichier svg. Cependant, un résultat similaire peut être obtenu en y insérant les objets de l’image un par un pour obtenir un résultat similaire.

Les fonctions “dessiner”, “remplir”; “insérer” et “étiqueter” sont insérer dans le code sous la forme: “CreateDrawing”, et “insert” dans la classe Presentation (dans le paquet output) (pour “dessiner” et “insérer”.
“Fill” est défini dans Shape (paquet model) avec “setColor” et “étiqueter” est une des Shape (Text), qui permet de créer du text (On peut écrire avec des lignes, ou même arriver au même résultat en définissant un text qu’avec un Path, d’où la volonté d’avoir un objet Shape de type Text).

Le crayon est modélisé par la classe Pencil.java tandis que le Chemin est représenté par la classe Shape, modélisant une figure ou une ligne.

Les opérateurs de contrôle seront ceux du langage Java. (Pour les boucles, les if, …)
Ils n’ont pas été utilisés dans les exemples, mais sont totalement utilisables avec les deux premiers langages d’input (inutilisable avec le GUI par contre).

##Interprétation du langage : 

Deux interprétations ont été réalisés:
- La première interprétation consiste à créer un fichier SVG. Ce fichier SVG est modélisé par la classe SVGFile.java qui est essentiellement caractérisée par le nom du fichier et le contenu xml. A l’aide de java.io.File, un fichier SVG est créé à partir d’un nom donné et d’un contenu au préalable préparé. Lors de la création du fichier, une vérification est faite dans le dossier “files” afin de s’assurer qu’il n’existe pas d’autres fichiers portant le même nom. S’il n’y a pas de fichier portant le même nom, le fichier est correctement enregistré, sinon un avertissement est affiché pour que l’utilisateur change de nom de fichier.

- L’interprétation à l’aide de la bibliothèque awt de Java correspond à la deuxième interprétation du langage, ou deuxième output comme nous les avons appelés. Cette interprétation est réalisée par la classe AWTFrame qui est une sous-classe de Frame. La AWTFrame est caractérisée par le nom de Frame qui est une fenêtre Java Swing, et aussi par une liste de figure (Shape) à dessiner. Lorsque la méthode createDrawing est appelée, elle définit la taille et le titre de la fenêtre qui devient visible. Dans la fenêtre, il y a le dessin qui est identique avec le fichier SVG. Le contenu dans la fenêtre, soit le dessin mentionné, ne sera pas enregistrée. 

##Architecture logicielle :

L’image du graphique UML se trouve dans le dossier files/docs.
En effet, le projet est organisé en packages avec notamment une séparation selon le principe Model View Controller (MVC). Les classes métier sont dans le package “model” telles que Pencil, Shape. Dans le package “view” on retrouve la classe GUI, ainsi que la classe initiale Draw et la classe Painting, qui utilise un langage de plus haut niveau tout en étant similaire à Draw. Ce package est aussi le package input, utilisé et modifiable par l’utilisateur pour entrer ses commandes. Dans le package “controller/guiController” on retrouve les controllers du GUI.
Il y a le package model, qui reprend le model des objets utilisé, comme les différentes figures utilisés par toutes les interprétations de langage.
Enfin, il y a le package “output” qui comprend toutes les interprétations des commandes utilisateurs. Il les interprète pour en sortir une image, soir visuelle, soir en svg, ou plus si un nouveau package respectant les interfaces y est inséré.

L’implémentation de l’interface graphique suit également ce principe de MVC. En effet, la classe GUI.java représente la vue car elle regroupe tous les éléments graphique tels que JButton, JLabel, JTextField, JPanel … etc. Cette classe agrège les classes modèle : les classes héritant de Shape comme Circle, Ellipse, Line, Polygon, Polyline, Rectangle, Text. 
Les contrôleurs des éléments graphiques sont impélmentés dans un package séparé : controller/guiController. Par exemple, chaque JRadioButton a son propre contrôleur. 
Ainsi, la séparation Modèle Vue Contrôleur est appliqué dans la réalisation de l’interface graphique.

##Principes modulaires: 

L’organisation en MCV (Model View Controller) consiste à séparer les différentes couches afin de réduire les dépendances, permettant ainsi une meilleure modularité.
L’utilisation des interfaces telles que ShapesProperties consistent à regrouper les méthodes propres aux figures géométriques, ce qui faciliterait les extensions. On pourrait par exemple créer une autre classe implémentant ShapesProperties si on veut créer une autre catégorie de dessin vectoriel.
Si on est amené à ajouter d’autres formes géométriques plus complexes dans le futur, il suffirait de rajouter son nom dans ShapeName et d’implémenter la classe concrète correspondante.
Le model est le coeur de l’application et ne devrait pas vraiment être touché, sauf pour quelques modifications précises.
Seul les cas pour ajouter un langage de script ou une interprétation devraient être faits.

Ainsi, pour ajouter un type de langage, il suffit de rajouter une une classe dans le package langage.
Pour rajouter un interpréteur de sortie, il suffit de rajouter un package dans output en suivant la structure utilisé dans les deux output déjà définis.

##Patrons de conception: 

Les patrons de conception utilisés sont les suivants :

###Patron par héritage ascendant : 

Le principe est de factoriser les couches basses en les faisant hériter d’une couche haute qui pourrait être une interface ou une classe. Ici, on possède une interface, ShapesProperties, qui regroupe des fonctions telles que getColor(), getName(). La classe abstraite Shape implémente cette interface et est constituée d’un crayon, Pencil et d’une couleur, ColorRBG. Les couches basses sont les classes se trouvant dans model/specific_path telles que Circle, Ellipse, Line, … etc. Ces classes héritent de la classe abstraite Shape, réalisant ainsi le patron par héritage ascendant.

###Patron stratégie : 

Le fait d’avoir regroupé dans un package (output.xml) tout ce qui était relatif à la production d’une image en xml (en SVG) permet d’avoir ce patron de conception: Stratégie.
Il y a aussi un package output.awt, qui regroupe toutes les informations pour cette interprétation.
Ces deux packages sont des extensions interchangeables. Les deux utilisent les mêmes méthodes et les mêmes autres classes. Seul ce qui sera produit changera. Ainsi, il s’agit du patron stratégie, qui est utile dans notre cas pour pouvoir jongler entre les représentations des dessins produits.
Il s’agit de la même chose pour les langages input. Entre le langage de base java, le langage de plus haut niveau java ou le Gui, chacune de ces entrées est indépendante vis à vis des autres.

###Patron Bridge:

Un peu à la manière de Stratégie, le patron Bridge permet de séparer deux couches: la couche moteur, qui chez nous correspond à la définition géométrique des figures, et la partie interprétation, qui peut au besoin être changée sans changer la partie moteur. De plus du coté de l’utilisateur, le comportement ne changera pratiquement pas. Seul un argument, ou un objet différent sera appelé pour changer la partie interprétation. Tout le reste lui sera inchangé.

###Patron Iterator:

Par l’utilisation de java et du langage de communication par l’utilisateur des opérateurs de contrôle java, l’utilisateur a la possibilité d’itérer les figures qu’il insère dans sont dessin.

###Patron Singleton

Pour utiliser les bonnes figures, une classe enum a été crée avec le nom des figures, ligne et texte qui peuvent être ajouté à un dessin.


##Méthode pour étendre le langage et ajouter un interprétation:

Dans notre modèle, les figures sont représentées en fonction de leurs caractéristiques et non de leur représentation. Ainsi, peu importe la représentation, un cercle sera défini de la même façon. Ce qui change est la représentation grâce au patron de conception Stratégie. Ainsi pour étendre le langage, il suffit de rajouter les classes d’implémentation correspondants à la représentation de toutes les figures géométriques ainsi que la représentation du crayon (“pencil”) et de la représentation du dessin entier (son affichage, son exécution…)

##Guide d’utilisation :

Voir le Read-me de GitHub pour avoir le guide d’utilisation complet du logiciel.

Voir aussi le wiki de Github.
