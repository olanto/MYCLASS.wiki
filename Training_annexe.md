# Parameters for manual experiment


    public static void main(String[] args) {
        String signature = null;  // reserve

        // open indexer
        id = new IdxStructure("QUERY", new ConfigurationForCat()); 
        id.Statistic.global();  // get statistics

        // define path to catalog
        String fntrain = SenseOS.getMYCLASS_ROOT() + "MYCLASS_MODEL/sample/langdetect/corpus_dgt2014.cat";
        String fntest = SenseOS.getMYCLASS_ROOT() + "MYCLASS_MODEL/sample/langdetect/EMPTY.cat";

        // load catalog at the specified level (2 char codification in this case)
        NNBottomGroup BootGroup = new NNBottomGroup(id, fntrain, fntest, 2, false, false);

        // initialise the neural network ...
        NNOneN.init(signature, BootGroup, id, NNOneN.NORMALISED, NNOneN.SDF_SQUARE);
 
        // initialise the neural network ...
        Experiment x = new Experiment(
                "worddetect", // String experimentName,
                SenseOS.getMYCLASS_ROOT() + "MYCLASS_MODEL/experiment/langdetect/", // String pathfileSave,
                8, // int nbproc,
                true, // boolean inmemory,
                2// int categorylevel,
                // TRAIN -- parameters for the training
                "", // String prefix,
                5, // int repeatK,
                1000, // float qlevel,
                1.06f, // float add,
                2, // int minocc,
                100000000, // int maxocc,
                300, // float deltamin,
                300, // float deltamax,
                false, // boolean verbosetrain,
                true, // boolean testtrain,
                80, // int trainpart,
                //TEST -- parameters for the test
                3, // int Nfirst,
                true, // boolean maintest,
                true, // boolean maintestGroupdetail,
                false, // boolean maintestDocumentdetail,
                true, // boolean multitest,
                true, // boolean multitestGroupdetail ,
                false // boolean multitestOtherdetail 
                );
        x.doIt();
      NNOneN.ConfusionMatrix(false);
      NNOneN.explainGroup(50, true);

    }
