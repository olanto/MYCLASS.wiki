# Un exemple de classification hierarchique et multi-classe: la classification des brevets

Nous avions écrit en 2011 une introduction à la classification automatique des brevets (pour information [intro2011](http://srv3.olanto.org/download/documentation/Automated_Patent_Classification_2011_Guyot_Benzineb.pdf)). Pour suivre, l'exemple, nous donnerons toutes les informations nécessaires.


Nous avons décrit dans l'exemple [language détection par les mots](how_to_use_FR), nous avons vu que le processus suit les trois étapes suivantes:

- la constitution du corpus d'entrainement
- l'indexation des documents
- tests et validation du classifieur

Nous allons donc suivre cela.


## Le corpus d'entrainement

### le catalogue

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

### les documents

Les documents sont dans un format .xml. Les parties textuelles sont l'identité du déposant, le titre et le résumé du brevet.

     #####WO015635920010809#####
     <record cy="WO" an="AU0100080" pn="WO015635920010809" dnum="0156359" kind="A1">
     <prs><pr prn="AU20000203 PQ 5409"/></prs>
     <ipcs ed="7" mc="A01B00100"><ipc ic="A01C00502"></ipc><ipc ic="E02D00104"></ipc><ipc ic="E21B02500"></ipc><ipc ic="E21B04902"></ipc></ipcs>
     <pas><pa>MORRISON, Michael, Joseph</pa></pas>
     <tis><ti xml:lang="EN">SOIL MANIPULATING TOOL</ti></tis>
     <abs><ab xml:lang="EN">A soil manipulating tool is disclosed which has a handle (12) and a soil penetrating portion (14). The soil penetrating portion (14) is formed from a helical or spiral rod or wire (13) which defines a cavity (18). The rod or wire (13) may be hollow so that fertilizer or other liquid material can pass through the hollow rod wire (13) into the soil in which the tool is to be used. The tool may also include an abutment member for limiting the amount of penetration of the tool into the soil to facilitate churning up of the soil and a blade may also be provided across one of the spirals of the portion (14) to provide a chopping of soil so that a hole can be formed by removal of a plug of soil but at the same time leaving loosened soil at the bottom of the hole. The tool has particular application in aerating and manipulating composted material and the removal of composted material from a compost bin as well as garden applications for the formation of holes, and the aeration of soil facilitating plant growth.</ab>
     </abs>
     </record>

Dans le dossier `MYCLASS_MODEL\sample\alpha` contient les catalogues et le corpus pour la suite de travail.


## L'indexation des documents

L'entrainement du réseaux de neurones se fait sur un corpus de document qui est indexé.

L'indexation permet d'organiser le plus efficacement la structure linguistique (le texte) en une structure numérique. Dans notre cas, nous utilisons des BOW (Bag Of Words), litéralement des sacs de mots. Chaque mot du documents est remplacés par l'identifiant du mot et le nombre d'occurence dans le document. On peut aussi effectuer des traitements supplémentaires:

- Eliminer les mots outils (le, la, une, ...) qui non pas de pouvoir classifiant en général. Sauf dans notre cas particulier, en effet ils sont un bon marqueur pour la détection des langues.

- En définissant la notion de "mot" lors de l'indexation. Doit-on conserver les majuscules, les chiffres, …?

- Lemmatiser les mots: Chercher la racine du mot. (global, globlalement, globalisation, ...). Ceci permet de rassembler sous un seul terme plusieurs forme du même concept.

- Filter par le nombre d'occurences minimun et maximun dans tous le corpus.

Pour indexer le corpus, nous utilisons le même indexeur que celui de MYCAT (le code de l'indexeur peut être [ici](https://github.com/olanto/MYCAT)).

En ouvrant le projet `myclass` dans votre IDE. vous trouverez le code associé à notre exemple dans le package `org.olanto.demo.langdetect_word`. Trois classes sont utilisées pour l'indexation:

- `ConfigurationForCat `: [Paramètres d'indexation](Indexing_annexe)

- `TokenCatNative `: [Définition des mots (token)](Token_annexe)
 
- `CreateIndexForCat`: Programme réalisant l'indexation

### Structure des dossier d'index

La structure de dossier doit exister avant l'indexation. 
 
![Ready to experiment](https://github.com/olanto/EDUCATION/blob/master/imageMYCLASS/filestructure.png)

Par convention, les structures sont dans le dossier `data`.

Chaque projet possède son dossier. Chaque dossier contient un dossier `sto0 `et un dossier `mnn`.

La création de la structure de l'index se fait lors du premier lancement du programme. Pour vider l'index, on efface manuellement les fichiers. (ces opérations manuelles sont pour éviter des accidents qui efface un index qui a pris beaucoup de temps calcul pour être construit.









