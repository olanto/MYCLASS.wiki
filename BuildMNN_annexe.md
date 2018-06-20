# parameters to build a Hierarchical Neural Network 


## init

        NNBuildTree.init(
        signature,
        BootGroup,                 //categories and training documents
        id,                        //indexer
        true,                      // save the tree of NN
        NNBuildTree.MODE_1347,      // strategy to build the tree
        1000,                      //  total number of NN in the tree
        10000,                     // total number of all categories for all trees
        1.06f,                     // alpha
        300.0f,300.0f,             // histeresis level
        3,1000000,                 // min et max features occurence
        3,                         // top guess
        5,                         // number of training cycle
        nnfile                     // name of file to save MNN.
        );


