This page must be translated into English (or reviewed). Use French pages model. Thank you for your contributions

# An example of hierarchical and multi-class classification: the classification of patents

In 2011 we wrote an introduction to the automatic classification of patents (for information [intro2011] (http://srv3.olanto.org/download/documentation/Automated_Patent_Classification_2011_Guyot_Benzineb.pdf)). To follow the example, we will give all the necessary information.


We described in the example [language detection by words](how_to_use_EN), we saw that the process follows the following three steps:

- the constitution of the training corpus
- indexing of documents
- tests and validation of the classifier

So we will follow that.

## Le corpus d'entrainement

### le catalogue

For this first test with the patents, we will use a corpus published by the wipo (for information [alpha2003](http://www.wipo.int/classifications/ipc/en/ITsupport/Categorization/dataset/wipo-alpha- This corpus is small (70'000 documents) The classification is hierarchical and it is multi-class.

Example of catalog lines:
     WO015635920010809	A01B001	A01C005	E02D001	E21B025	E21B049
     WO992646519990603	A01B001	A01M021
     WO995513519991104	A01B001	A01B001	B25G001
     WO990980019990304	A01B001	B25G003	B25G001	B21D053	B21D053	A01B001	E01H005

Hierarchical means that the assigned class is decomposable into several levels. In this case, the symbol is 6 characters long. With the following 4 levels (for A01B001):

- Section (character from 1 to 1): ** A **
- Class (character from 1 to 3): ** A01 **
- Subclass (character from 1 to 4): ** A01B **
- Main group (characters from 1 to 7): ** A01B001 **

The meaning of the sections is still valid. But the sub-levels may have changed in the following versions of the iPC. So this corpus can not be used for patent classification!

The multi-class notion is obvious. A document can be associated with several classes. Compared to the learning algorithm, the document is considered a valid example for each class.

### the documents

The documents are in an .xml format. The textual parts are the identity of the applicant, the title and the summary of the patent.

     #####WO015635920010809#####
     <record cy="WO" an="AU0100080" pn="WO015635920010809" dnum="0156359" kind="A1">
     <prs><pr prn="AU20000203 PQ 5409"/></prs>
     <ipcs ed="7" mc="A01B00100"><ipc ic="A01C00502"></ipc><ipc ic="E02D00104"></ipc><ipc ic="E21B02500"></ipc><ipc ic="E21B04902"></ipc></ipcs>
     <pas><pa>MORRISON, Michael, Joseph</pa></pas>
     <tis><ti xml:lang="EN">SOIL MANIPULATING TOOL</ti></tis>
     <abs><ab xml:lang="EN">A soil manipulating tool is disclosed which has a handle (12) and a soil penetrating portion (14). The soil penetrating portion (14) is formed from a helical or spiral rod or wire (13) which defines a cavity (18). The rod or wire (13) may be hollow so that fertilizer or other liquid material can pass through the hollow rod wire (13) into the soil in which the tool is to be used. The tool may also include an abutment member for limiting the amount of penetration of the tool into the soil to facilitate churning up of the soil and a blade may also be provided across one of the spirals of the portion (14) to provide a chopping of soil so that a hole can be formed by removal of a plug of soil but at the same time leaving loosened soil at the bottom of the hole. The tool has particular application in aerating and manipulating composted material and the removal of composted material from a compost bin as well as garden applications for the formation of holes, and the aeration of soil facilitating plant growth.</ab>
     </abs>
     </record>

In the folder `MYCLASS_MODEL \ sample \ alpha` contains the catalogs and the corpus for the working suite.


## indexing documents


By opening the `myclass` project in your IDE. you will find the code associated with our example in the `org.olanto.demo.myfirst` package. Three classes are used for indexing:

- `ConfigurationForCat`: [Indexing Settings](Indexing_Appendix)

- `TokenCatNative`: [Definition of words (token)](Token_annexe)
 
- `CreateIndexForCat`: Program performing indexing

In the parameterization, we indicate a file which contains the words tools

       IDX_DONTINDEXTHIS = SenseOS.getMYCLASS_ROOT()+ "MYCLASS_MODEL/config/dontindexthiswords.txt";

The tokeniser is modified not to index the tags but only the texts.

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

The folder structure must exist before indexing.
 
By convention, structures are in the `data` folder. The `myfirst` project contains a` sto0 `folder and a` mnn` folder.

### Index our corpus

We have seen above that the `CreateIndexForCat` program will perform indexing.

In the log, we find the following statistics:

     STATISTICS global:
     wordmax: 262144, wordnow: 178462, used: 68%
     documax: 262144, docunow: 75251, used: 28%
     docIdx: 75251 docValid: 75251, valid: 100%
     totidx: 0

in our case, 178462 different words for 75251 documents.

## First practice and test

The program to use for training and testing is `ExperimentManual`.
All parameters are described in [Training and Test Parameters](Training_Appendix)

We define here the catalogs. The test catalog is empty because we use an 80/20 test from the training catalog. We load catalogs with a seven-character classification (** NNOneN.CAT_MAINGROUP7 **).
 
        // define path to catalog
        String fntrain = SenseOS.getMYCLASS_ROOT() + "MYCLASS_MODEL/sample/alpha/MAINGROUP_TRAIN.cat";
        String fntest = SenseOS.getMYCLASS_ROOT() + "MYCLASS_MODEL/sample/alpha/EMPTY.cat";
        // load catalog at the specified level (NNOneN.CAT_MAINGROUP7 = 7 chars codification in this case)
        NNBottomGroup BootGroup = new NNBottomGroup(id, fntrain, fntest, NNOneN.CAT_MAINGROUP7, false, false);

Our test is performed on the first three predictions. We perform tests in Mono and Multi ranking
 
        // TEST -- parameters for the test
                3, // int Nfirst,
                true, // boolean maintest,
                true, // boolean maintestGroupdetail,
                true, // boolean maintestDocumentdetail,
                true, // boolean multitest,
                true, // boolean multitestGroupdetail ,
                false // boolean multitestOtherdetail 

Since the classification is hierarchical, we can do a test at each level by modifying the classification level parameter.

- ** NNOneN.CAT_SECTION ** - Section (character from 1 to 1): ** A **
- ** NNOneN.CAT_CLASS ** - Class (character from 1 to 3): ** A01 **
- ** NNOneN.CAT_SUB ** - Sub-Class (character from 1 to 4): ** A01B **
- ** NNOneN.CAT_MAINGROUP7 ** - Main group (characters from 1 to 7): ** A01B001 **


Here are some results

### Section (8)

Mainclass results have the following meaning: the first symbol in the catalog list is considered to be a main class and so the test is done ignoring the other symbols in the list.

Mainclass1000.0,1.06,2,300.0,300.0,9545,454,7443,1664,437
detail in: C: /MYCLASS_MODEL/experiment/first/detailalphaMan-MainDetail-Class.txt

Recall that the result line is interpreted as follows:

- `Mainclass1000.0,1.06,2,300.0,300.0,`: training parameter
- `9545,`: the sum of the precision of the first three predictions (95.45%)
- `454,`: the sum of the errors of the first three predictions (4.54%)
- `7443,`: accuracy of the first prediction (74.43%)
- `1664,`: accuracy of the second prediction (1664%.)
- `437`: accuracy of the third prediction (4.37%)

Manyclass results have the following meaning: One tests if the first prediction is in the list of expected results. If this is the case, we consider that the prediction is correct and we do not test the following ones. Otherwise we consider the prediction as erroneous and we test the next prediction (This prevents several predictions can be counted as just for the same test).

Manyclass1000.0,1.06,2,300.0,300.0,9701,298,8116,1249,334
detail in: C:/MYCLASS_MODEL/experiment/first/detailalphaMan-ManyDetail-Class.txt

Recall that the result line is interpreted as follows:

- `9701,`: the sum of the accuracy of the first three predictions (97.01%)
- `8116,`: accuracy of the first prediction among all classes (81.16%)
- `1249,`: accuracy of the second prediction all classes if the first decision was wrong (12.49%.)
- `334`: accuracy of the third prediction all classes if the second decision was false (3.34%)

By changing the classification level, we get the following results for the other levels

### Classe (114)

Manyclass1000.0,1.06,2,300.0,300.0,8892,1107,7114,1315,461
detail in: C:/MYCLASS_MODEL/experiment/first/detailalphaMan-ManyDetail-Class.txt

### Sous-Classe (451)

Manyclass1000.0,1.06,2,300.0,300.0,8107,1892,6175,1386,546
detail in: C:/MYCLASS_MODEL/experiment/first/detailalphaMan-ManyDetail-Class.txt

### Main-Groupe (1847)

Manyclass1000.0,1.06,2,300.0,300.0,6807,3192,4859,1312,636
detail in: C:/MYCLASS_MODEL/experiment/first/detailalphaMan-ManyDetail-Class.txt
By grouping all our results in a spreadsheet, we obtain the following graph:

![Ready to experiment](https://github.com/olanto/EDUCATION/blob/master/imageMYCLASS/patentClassification.png)

## List of experience in a file

It can be tedious to launch each experiment manually. Another `ExperimentFromFile` mode allows you to put the parameters in a file.
The parameters are in the same order as the manual call. All parameters are described in [Training and Test Parameters](Training_Appendix)

In `/ experiment / first /`, we find the file `fullalpha.txt` which contains the experiments for each level.

The program to use for training and testing is `ExperimentFromFile`. As in the manual version, we also define the catalogs. And We load the catalogs with a classification on seven characters (** NNOneN.CAT_MAINGROUP7 **).

The next two lines build the list of experiments and execute them.

        List<Experiment> list = Experiment.loadSetOfExperiment(SenseOS.getMYCLASS_ROOT()+ "MYCLASS_MODEL/experiment/first/fullalpha.txt");
        Experiment.runSetOfExperiment(list);

The results are in fullalpha.txt.res, we find a file of values separated by tabulators. (see [Result File](result_file_annexe))

The results are similar to those of manual experiments.

## Another experience

Let's use the list of experiments to examine the impact of the number of training examples on accuracy

In the `sizetrainingimpact.txt` file, we create an experience every 5% of the total training. We hold that all experiences are at the class level. We modify the program (the file name). And we run the program.


We retrieved the result in a spreadsheet and we have drawn the following graph:

![Ready to experiment](https://github.com/olanto/EDUCATION/blob/master/imageMYCLASS/sizeImpact.png)

We can see that the number of examples improves the accuracy. On the other hand, the impact becomes weaker and weaker.

## abstract

We saw:

- how to use a hierarchical classification
- how to do the training and the test at each level of the hierarchy
- how to organize a set of tests in a file
- how to exploit test results

We will continue with the same example and consider how to create a neural network for each node of the hierarchy. And how to use all of these NN in an application [Hierarchy of Neural Networks](MNN_example_EN).



