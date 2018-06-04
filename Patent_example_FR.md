# Un exemple de classification hierarchique et multi-classe: la classification des brevets

Nous avions écrit en 2011 une introduction à la classification automatique des brevets (pour information [intro2011](http://srv3.olanto.org/download/documentation/Automated_Patent_Classification_2011_Guyot_Benzineb.pdf)). Pour suivre, l'exemple, nous donnerons toutes les informations nécessaires.


Nous avons décrit dans l'exemple [language détection par les mots](how_to_use_FR), nous avons vu que le processus suit les trois étapes suivantes:

- la constitution du corpus d'entrainement
- l'indexation des documents
- tests et validation du classifieur

Nous allons donc suivre cela.


## Le corpus d'entrainement

Pour ce premier test avec les brevets, nous allons utiliser un corpus publier par le wipo (pour information [alpha2003](http://www.wipo.int/classifications/ipc/en/ITsupport/Categorization/dataset/wipo-alpha-readme.html). Ce corpus est petit (70'000 documents). La classification est hiérarchique et il est multi-classe.

Exemple de lignes du catalogue:

     WO015635920010809	A01B001	A01C005	E02D001	E21B025	E21B049
     WO992646519990603	A01B001	A01M021
     WO995513519991104	A01B001	A01B001	B25G001
     WO990980019990304	A01B001	B25G003	B25G001	B21D053	B21D053	A01B001	E01H005

Hiérarchique signifie que la classe attribuée est décomposable en plusieurs niveaux, Dans ce cas, le symbole est sur 6 caractères. Avec les 4 niveaux suivant (pour A01B001):

- Section (caractère de 1 à 1) : **A**
- Classe  (caractère de 1 à 3) : **A01**
- Sous-Classe  (caractère de 1 à 4) : **A01B**
- Groupe principal  (caractère de 1 à 6) : **A01B001**

La signification des sections est encore valide. Mais les sous-niveaux ont pu changer dans les versions suivantes de l'iPC. Donc e corpus ne peut pas être utiliser pour la classification des brevets!

Le caractère multi-classe est évident. Un document peut être associé à plusieurs classes. Par rapport, à l'algorithme d'aprentissage, le document est considéré comme un exemple valide pour chacune des classes.









