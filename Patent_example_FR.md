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
- Groupe principal  (caractère de 1 à 7) : **A01B001**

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


En ouvrant le projet `myclass` dans votre IDE. vous trouverez le code associé à notre exemple dans le package `org.olanto.demo.myfirst`. Trois classes sont utilisées pour l'indexation:

- `ConfigurationForCat `: [Paramètres d'indexation](Indexing_annexe)

- `TokenCatNative `: [Définition des mots (token)](Token_annexe)
 
- `CreateIndexForCat`: Programme réalisant l'indexation

Dans le paramétrage, nous indiquons un fichier qui contient les mots outils 

       IDX_DONTINDEXTHIS = SenseOS.getMYCLASS_ROOT()+ "MYCLASS_MODEL/config/dontindexthiswords.txt";

Le tokeniser est modifié pour ne pas indexer les balises mais seulement les textes.

           while (!(Character.isLetter((char) c)) && (c != EOF)) {  // skip non letter
                if ((char) c == '<') { // skip tag
                    while ((c != EOF) && ((char) c != '>')) {
                        c = a.in.read();
                        a.poschar++;
                    }
                }
                c = a.in.read();
                a.poschar++;
            }

La structure de dossier doit exister avant l'indexation. 
 
Par convention, les structures sont dans le dossier `data`. Le projet `myfirst` contient un dossier `sto0 `et un dossier `mnn`.

### Indexons notre corpus

Nous avons vu plus haut que le programme `CreateIndexForCat` va effectuer l'indexation.

Dans le log, on trouve les statistiques suivantes:

     STATISTICS global:
     wordmax: 262144, wordnow: 178462, used: 68%
     documax: 262144, docunow: 75251, used: 28%
     docIdx: 75251 docValid: 75251, valid: 100%
     totidx: 0

Dans notre cas, 178462 mots différents pour 75251 documents.

## Premier entrainement et test

Le programme à utiliser pour faire le training et le test est `ExperimentManual`.
L'ensemble des paramètres est décrit dans [Paramètres d'entrainement et de test](Training_annexe)

Nous définissons ici les catalogues. Le catalogue de test est vide car nous utilisons un test 80/20 à partir du catalogue d'entrainement. Nous chargeons les catalogues avec une classification sur sept caractères (**NNOneN.CAT_MAINGROUP7**).

 
        // define path to catalog
        String fntrain = SenseOS.getMYCLASS_ROOT() + "MYCLASS_MODEL/sample/alpha/MAINGROUP_TRAIN.cat";
        String fntest = SenseOS.getMYCLASS_ROOT() + "MYCLASS_MODEL/sample/alpha/EMPTY.cat";
        // load catalog at the specified level (NNOneN.CAT_MAINGROUP7 = 7 chars codification in this case)
        NNBottomGroup BootGroup = new NNBottomGroup(id, fntrain, fntest, NNOneN.CAT_MAINGROUP7, false, false);

Notre test est effectué sur les trois premières prédictions. Nous effectuons les tests en Mono  et Multi classement 
 
        // TEST -- parameters for the test
                3, // int Nfirst,
                true, // boolean maintest,
                true, // boolean maintestGroupdetail,
                true, // boolean maintestDocumentdetail,
                true, // boolean multitest,
                true, // boolean multitestGroupdetail ,
                false // boolean multitestOtherdetail 

Comme la classification est hiérarchique, nous pouvons faire un test à chaque niveau en modifiant le paramètre du niveau de classification.

- **NNOneN.CAT_SECTION** - Section (caractère de 1 à 1) : **A**
- **NNOneN.CAT_CLASS** - Classe  (caractère de 1 à 3) : **A01**
- **NNOneN.CAT_SUB** - Sous-Classe  (caractère de 1 à 4) : **A01B**
- **NNOneN.CAT_MAINGROUP7** - Groupe principal  (caractère de 1 à 7) : **A01B001**


Voici quelques résultats

### Section (8)

Les résultats Mainclass ont la signification suivante: on considère que le premier symbole dans la liste du catalogue correspond à une classe principale et donc le test est fait en ignorant les autres symboles de la liste.

Mainclass1000.0,1.06,2,300.0,300.0,9545,454,7443,1664,437
detail in: C:/MYCLASS_MODEL/experiment/first/detailalphaMan-MainDetail-Class.txt

Rappelons que la ligne de résultat s'interprète comme suit:

- `Mainclass1000.0,1.06,2,300.0,300.0,`: paramètre d'entrainement
- `9545,`: la somme de la précision des trois premières prédiction (95.45%)
- `454,`: la somme des erreurs des trois premières prédiction (4.54%)
- `7443,`: précision de la premières prédiction (74.43%)
- `1664,`: précision de la deuxième prédiction (1664%.)
- `437`: précision de la troisième prédiction (4.37%)

Les résultats Manyclass ont la signification suivante: On teste si la première prédiction est dans la liste des résultats attendu. Si c'est le cas, on considère que prédiction est juste et on ne teste pas les suivantes. Sinon on considère la prédiction comme erronée et l'on teste la prochaine prédiction (Ceci évite que plusieurs prédictions peuvent être comptée comme juste pour un même test).

Manyclass1000.0,1.06,2,300.0,300.0,9701,298,8116,1249,334
detail in: C:/MYCLASS_MODEL/experiment/first/detailalphaMan-ManyDetail-Class.txt


Rappelons que la ligne de résultat s'interprète comme suit:

- `9701,`: la somme de la précision des trois premières prédiction (97.01%)
- `8116,`: précision de la premières prédiction parmi toutes les classes  (81.16%)
- `1249,`: précision de la deuxième prédiction toutes les classes si la première décision était fausse (12.49%.)
- `334`: précision de la troisième prédiction toutes les classes si la deuxième décision était fausse (3.34%)

En modifiant le niveau de classification, nous obtenons les résultats suivant pour les autres niveaux

### Classe (114)

Manyclass1000.0,1.06,2,300.0,300.0,8892,1107,7114,1315,461
detail in: C:/MYCLASS_MODEL/experiment/first/detailalphaMan-ManyDetail-Class.txt

### Sous-Classe (451)

Manyclass1000.0,1.06,2,300.0,300.0,8107,1892,6175,1386,546
detail in: C:/MYCLASS_MODEL/experiment/first/detailalphaMan-ManyDetail-Class.txt

### Main-Groupe (1847)

Manyclass1000.0,1.06,2,300.0,300.0,6807,3192,4859,1312,636
detail in: C:/MYCLASS_MODEL/experiment/first/detailalphaMan-ManyDetail-Class.txt

En regroupant tout nos résultat dans un tableur, nous obtenons le graphe suivant:

![Ready to experiment](https://github.com/olanto/EDUCATION/blob/master/imageMYCLASS/patentClassification.png)

## Liste d'expérience dans un fichier

Il peut être fastidieux de lancer chaque expérience manuellement. Un autre mode `ExperimentFromFile` permet de mettre les paramètre dans un fichier. 
Les paramètres sont dans le même ordre que l'appel manuel. L'ensemble des paramètres est décrit dans [Paramètres d'entrainement et de test](Training_annexe)

Dans `/experiment/first/`, on trouve le fichier `fullalpha.txt` qui contient les expériences pour chaque niveau.

Le programme à utiliser pour faire le training et le test est `ExperimentFromFile`. Comme dans la version manuelle, nous définissons aussi les catalogues. Et Nous chargeons les catalogues avec une classification sur sept caractères (**NNOneN.CAT_MAINGROUP7**).

Les deux lignes suivantes construisent la listes des expériences et les exécutent.

        List<Experiment> list = Experiment.loadSetOfExperiment(SenseOS.getMYCLASS_ROOT()+ "MYCLASS_MODEL/experiment/first/fullalpha.txt");
        Experiment.runSetOfExperiment(list);

Les résultats se trouve dans fullalpha.txt.res, on trouve un fichier de valeurs séparées par des tabulateurs. ( voir [Fichier de résultat](result_file_annexe))

Les résultats sont similaires à ceux des expériences manuelles.

## Une autre expérience

Utilisons la liste des expériences pour examiner l'impact du nombre d'exemples du training sur la précision

Dans le fichier `sizetrainingimpact.txt`, nous créons une expérience tous les 5% de la totalité du training. Nous fixons que toutes les expériences se font au niveau classe. Nous modifions le programme (le nom de fichier). Et nous exécutons le programme.


Nous avons récupéré le résultat dans un tableur et nous avons établi le graphique suivant:

![Ready to experiment](https://github.com/olanto/EDUCATION/blob/master/imageMYCLASS/sizeImpact.png)

Nous pouvons constater que le nombre d'exemples améliore la précision. Par contre l'impact devient de plus en plus faible.

## résumé

Nous avons vu:

- comment utiliser une classification hiérarchique
- comment faire le training et le test à chaque niveau de la hiérarchie
- comment organiser une ensemble de tests dans un fichier
- comment exploiter les résultats des tests

Nous allons poursuivre avec le même exemple et examiner comment créer un réseaux de neurone pour chaque noeud de la hierarchie. Et comment utiliser l'ensemble de ces NN dans une application [Hierarchie de réseaux de neurones](MNN_example_FR).


