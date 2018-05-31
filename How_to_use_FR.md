# Un premier exemple: détection des langues

Pour notre premier exemple, nous allons construire un classifieur qui détecte la langue d'un document (ou d'une phrase). Ce cas est simple car les documents sont classés avec un seul symbole (Mono-classement) etle classement est défini par un seul niveau.

Le prototypage d'un classifieur a trois étapes

- la constitution du corpus d'entrainement
- l'indexation des documents
- tests et validation du classifieur

La mise en production est complétée par:

- construction et stockage des réseaux de neurones des classifieurs de la hiérarchie de classification.
- publication du classifieur avec un WebService
- élaboration des applications clientes.

## Le corpus d'entrainement

Le corpus d'entrainement est défini par:
- les documents.
- le catalogue.

Cette séparation permet de manipuler les catalogues indépendamment des documents.

### Les documents

Le classifieur pour apprendre à prédire la langue d'une phrase doit posséder des exmples de phrases pour chaque langue.

Nous avons établi un format pour le corpus de documents (.mflf Many FiLe Format). Ce format permet de rendre compact l'ensemble des documents (en effet si chaque document se trouve dans un fichier séparé, le temps d'accès et le volume de stockage va considérablement augmenter. Il faut compter 10ms pour ouvrir un fichier sur un disque. Les corpus peuvent avoir plusieurs millions de documents.

### Format mflf

Chaque document est séparé par une ligne qui commence et se termine avec la séquece de caratère #####. Le texte entre les deux séquences est l'identifiant du document.

Exemple de fichier documents:

     ####CS1#####
     o podmínkách a pravidlech přijetí Bulharské republiky a Rumunska do Evropské unie.
     #####DA1#####
     om vilkårene og de nærmere bestemmelser for optagelse af Republikken Bulgarien og Rumænien i den Europæiske Union.
     #####DE1#####
     über die Bedingungen und Einzelheiten der Aufnahme der Republik Bulgarien und Rumäniens in die Europäische Union.
     #####EL1#####
     σχετικά με τους όρους και τις λεπτομέρειες της προσχώρησης της Δημοκρατίας της Βουλγαρίας και της Ρουμανίας στην Ευρωπαϊκή Ένωση.
     ...

### Format cat

Le catalogue détermine la classe du documents (ou les classes).
Chaque ligne décrit le classement d'un document avec la forme suivante:

IDDOC CLASS1 CLASS2 ... CLASSn

Exemple de fichier catalogue:

     CS1	CS
     DA1	DA
     DE1	DE
     EL1	EL
     ...


### Choix du corpus d'entrainement et préparation

Comme source du corpus d'entrainement, nous avons choisi un extrait de 1000 phrases du DGT2014 (corpora of the european committee (voir [DGT2014](https://ec.europa.eu/jrc/en/language-technologies/dgt-translation-memory)) containing 85 million sentences from 24 languages).

La construction du corpus nécessite toujours un travail d'adaptation au format .mflf et .cat

Dans le dossier `MYCLASS_MODEL\sample\langdetect` contient les catalogues et le corpus pour la suite de travail.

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

### Indexons notre corpus

Nous avons vu plus haut que le programme `CreateIndexForCat` va effectuer l'indexation.

    public static void main(String[] args) {
        id = new IdxStructure("NEW", new ConfigurationForCat());  // build a new structure        
        // first pass to count words
        id.indexdirOnlyCount(SenseOS.getMYCLASS_ROOT() + "MYCLASS_MODEL/sample/langdetect"); 
        id.flushIndexDoc();  //  flush buffers       
        // seconde pass to build BOW
        id.indexdirBuildDocBag(SenseOS.getMYCLASS_ROOT() + "MYCLASS_MODEL/sample/langdetect");
        id.flushIndexDoc();  //  flush buffers     
        id.Statistic.global(); //  display statistic
        id.close(); //  close index
      }

L'indexation se fait en deux passes:
- compter les mots pour pouvoir les filtrer
- construire les BOW pour chaque document

Le log de l'indexation est un fichier assez complet [voir log de l'indexation](Log_Indexing_annexe).

Ces lignes donnent des statistiques sur le corpus.

     STATISTICS global:
     wordmax: 1048576, wordnow: 401448, used: 38%
     documax: 262144, docunow: 21537, used: 8%
     docIdx: 21537 docValid: 21537, valid: 100%
     totidx: 0

Dans notre cas, 401448 mots différents pour 21537 documents.

## Premier entrainement et test

Le programme à utiliser pour faire le training et le test est `ExperimentManual`.
L'ensemble des paramètres est décrit dans [Paramètres d'entrainement et de test](Training_annexe)

Nous définissons ici les catalogues. Le catalogue de test est vide car nous utilisons un test 80/20 à partir du catalogue d'entrainement. Nous chargeons les catalogues avec une classification sur deux caractères.

        // define path to catalog
        String fntrain = SenseOS.getMYCLASS_ROOT() + "MYCLASS_MODEL/sample/langdetect/corpus_dgt2014.cat";
        String fntest = SenseOS.getMYCLASS_ROOT() + "MYCLASS_MODEL/sample/langdetect/EMPTY.cat";
        // load catalog at the specified level (2 char codification in this case)
        NNBottomGroup BootGroup = new NNBottomGroup(id, fntrain, fntest, 2, false, false);

Notre test est effectué sur les trois premières prédictions. Nous effectuons les tests en Mono classement (Maintest)
 
        // TEST -- parameters for the test
                3, // int Nfirst,
                true, // boolean maintest,
                true, // boolean maintestGroupdetail,
                false, // boolean maintestDocumentdetail,
                false, // boolean multitest,
                false, // boolean multitestGroupdetail ,
                false // boolean multitestOtherdetail 

Notre test est complété par le calcul de matrice de confusion.

      // display a Confusion Matrix
      NNOneN.ConfusionMatrix(false);

Finalement, nous demandons la liste des mots (features) les plus déterminantes de chaque classe.

      // display top features
      NNOneN.explainGroup(20, true);

Le log de l'exécution du test manuel est assez complet [voir log des tests](Log_Test_annexe).

## Annexe
* [Paramètres d'indexation](Indexing_annexe)
* [Définition des mots (token)](Token_annexe)
* [Examiner le log de l'indexation](Log_Indexing_annexe)
* [Paramètres d'entrainement et de test](Training_annexe)
* [Examiner le log des tests](Log_Test_annexe).


