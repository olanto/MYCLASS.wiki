# Comment construire et utiliser une hiérarchie de réseaux de neurones

Dans [Exemple sur les brevets](Patent_example_FR), nous avons vu comment faire le training et le test d'une classification hiérachique.

## Tous les nœuds de classification de la hiérarchie

Dans l'illustration ci-dessous, on voit qu'il existe beaucoup de possibilités pour effectuer une classification d'un document. On peut directement demander la classification au niveau le plus fin ou bien demander la classification à un niveau intermédiaire, guider le choix et continuer depuis ce niveau. On peut même demander une classification à chaque niveau.

![HierarchyOfNN](https://github.com/olanto/EDUCATION/blob/master/imageMYCLASS/HierarchyOfNN.png)

Pour notre exemple sur la collection alpha du Wipo, on doit construire:

- depuis la racine: 4 classifieurs
- depuis le niveau section: 8*3 classifieur pour tous les niveaux suivant
- depuis le niveau classe: 114*2 classifieur pour tous les niveaux suivant
- depuis le niveau sous-classe: 451 classifieur pour le niveau suivant

On doit donc construire 707 classifieurs pour couvrir tous les cas.

## Calculer le HNN

Le programme à utiliser pour faire le training et le test est `BuildMNN`.

L'ensemble des paramètres est décrit dans [Paramètres pour construire la hiérarchie des classifieurs](BuildMNN_annexe)

Par convention, les structures sont dans le dossier `data`. Le projet `myfirst` contient un dossier `mnn` qui contiendra le résultat des calculs.

Exécutons le programme.

Le log enregistre la construction de tous les NN. La fin du log doit ressembler à ceci

     recording NN: 7.C09G @706
     START [2018/06/20 13:31:52] : compress MNN file
     ............
     STOP [2018/06/20 13:32:48]: compress MNN file - 55481 ms
     end of NNmany save
     #NN:707#NN-cat:8977
     STOP [2018/06/20 13:32:49]: global time -------------------------------- - 134115 ms
     BUILD SUCCESSFUL (total time: 2 minutes 25 seconds)

On y voit l'enregistrement du dernier NN (`7.C09G @706`), la compression des NN. 
Un résumé des ressources utilisées `#NN:707#NN-cat:8977` soit 707 NN et un total de 8977 classes.

## les fichiers du HNN

le dossier  `mnn` contient les fichiers suivants

- `alpha.mnn` (37M) : le fichier donnant toutes informations sur tous les NN de la hiérarachie.
- `alpha.cmnn` (43M) : le fichier compressé de tous les NN.
- `alpha.rmnn` 511M) : le fichier intermédiaire de travail pour contruire tous les NN.

Le fichier .rmnn est assez volumineux. Sa taille est le produit du nombre de features par le total des classes du HNN. Mais après la compression, il peut être supprimé.

## application utilisant le HNN

Nous allons voir une application qui utilise le HNN.

Pour cela nous utilisons une classe (`classify`) qui permet d'utiliser la hiérarchie de NN.
L'initialisation demande d'accéder à l'index pour identifier les termes avec les mêmes numéros et d'ouvrir le HNN. Le fichier produit .mnn est utilisé. On doit impérativement indiquer le même nombre de classe maximum. Les trois derniers paramètres permettent de régler le cache.

     public static void init() {  // init class
     if (id == null) {
          System.out.println("-------- init indexer and HNN");
          id = new IdxStructure("QUERY", new ConfigurationForCat());
          id.Statistic.global();         
          MM = new Categorizer(nnfile,
               false, // load all in memory
               10000, // maxclass
               2000, // cache size
               16, // start level
               4 // free cache
          );
     }

Le processus de classification se décompose en:

- Initialier le HNN.
- Parser le document à classifier (construire le BOW du document)
- Classifier le document.

La méthode que nous allons utiliser est `advise(text, startWith, levelOfClassification)`.

     public static String advise(String p, String starWith, String level) {
          init();
          ClassifierRequest rq = parse(p, "3", "EN");
          return guessSimple(rq, starWith, level);
     }

Le programme de test est le suivant:


    public class ApplicationText2Class {   
        public static void main(String[] args) {
        msg("init clssifier ...");
        Classify.init();       
        String patentAbstract="The invention is a suspension for motor vehicles and the like which adjustably controls the wheel height of the vehicle relative to the chassis during turns. Sensors convert vehicle turn angle and velocity information into electrical signals for initiating pressure changes in selected expansible springs for adjustably offsetting the centrifugal force occurring during turns.\n";
        
       // from root
      System.out.println("from root to section"+Classify.advise(patentAbstract, "", "1")); // to section
      System.out.println("from root to class"+Classify.advise(patentAbstract, "", "3")); // to class
      System.out.println("from root to subclass"+Classify.advise(patentAbstract, "", "4")); // to subclass
      System.out.println("from root to maingroup"+Classify.advise(patentAbstract, "", "7")); // to maingroup

      // from section
      System.out.println("from section to class"+Classify.advise(patentAbstract, "B", "3")); // to class
      System.out.println("from section to subclass"+Classify.advise(patentAbstract, "B", "4")); // to subclass
      System.out.println("from section to maingroup"+Classify.advise(patentAbstract, "B", "7")); // to maingroup
     
      // from class
      System.out.println("from class to subclass"+Classify.advise(patentAbstract, "B60", "4")); // to subclass
      System.out.println("from class to maingroup"+Classify.advise(patentAbstract, "B60", "7")); // to maingroup
     
      // from subclass
      System.out.println("from subclass to maingroup"+Classify.advise(patentAbstract, "B60G", "7")); // to maingroup
      msg("end ...");
    }    
    }

La classification attendue pour le document est `B60G17/0162`. On voit que l'on a testé toutes les possibilités de classification.

En exécutant le programme on obtient les résultats suivant:


Chaque test montre trois prédictions. Pour chaque prédiction, nous avons le symbole de la classe ainsi que le score associé à la classe. Au dessus de 1000 est considéré statisiquement comme un bon score. Le score peut être associé à la confiance dans la prédiction.

from root to section	  choice:1	  **B**	  1298	  choice:2	  G	  651	  choice:3	  A	  579

from root to class	  choice:1	  **B60**	  1429	  choice:2	  G01	  802	  choice:3	  B62	  701

from root to subclass	  choice:1	  **B60G**	  873	  choice:2	  B60R	  785	  choice:3	  B62D	  779

from root to maingroup	  choice:1	  B60G011	  723	  choice:2	  **B60G017**	  712	  choice:3	  G05D001	  688

from section to class	  choice:1	  **B60**	  1531	  choice:2	  B62	  779	  choice:3	  B04	  727

from section to subclass	  choice:1	  B60R	  813	  choice:2	  **B60G**	  803	  choice:3	  B62D	  790

from section to maingroup	  choice:1	  B60G003	  713	  choice:2	  B60G011	  707	  choice:3	  **B60G017**	  704

from class to subclass	  choice:1	  **B60G**	  1233	  choice:2	  B60R	  643	  choice:3	  B60S	  580

from class to maingroup	  choice:1	  **B60G017**	  730	  choice:2	  B60G011	  666	  choice:3	  B60G003	  627

from subclass to maingroup	  choice:1	  **B60G017**	  945	  choice:2	  B60G003	  804	  choice:3	  B60G007	  774

On voit qu'il est facile de transformer cette application pour lui donner une interface utilisateur.

## résumé

Nous avons vu:

- La notion de Hiérarchie de Réseaux de Neuronnes (HNN)
- Comment construire et stocker le HNN
- Comment écrire un programme qui exploite le HNN

Dans l'exemple suivant, nous allons revenir sur la détection des langues et développer un WebService REST [Développer un WS REST](Dev_WebService_FR).











