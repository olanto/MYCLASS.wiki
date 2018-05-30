# Example of indexation log

     START [2018/05/30 21:37:43] : global time
     running OS:Windows 8.1
     mai 30, 2018 9:37:44 PM org.olanto.idxvli.IdxConstant openLogger
     INFOS: OPEN Log File ---------------------------------------------------------
     mai 30, 2018 9:37:44 PM org.olanto.idxvli.IdxConstant openLogger
     INFOS: OPEN Log File ---------------------------------------------------------
     mai 30, 2018 9:37:44 PM org.olanto.idxvli.IdxConstant show
     INFOS: VERSION 3.2.3


## main parameters

     HOSTS
         EXPERIMENT_NOTFORPROD: false
         CHECK_CONSISTENT: false
         ORIGINAL_FULL_URL: HTTP
         ORIGINAL_HOST: localhost
         PRODUCTION_MODE: true
     MESSAGES
         SERVER_MESSAGE_PATH: C:/MYCAT/config/messages/interface/initserver
         SERVER_MESSAGE_LANG: 
     CONFIGURATION
         MODE_IDX: NEW
         MODE_CONTINUE: MIX
         MODE_RANKING: NO
     FLAG
         IDX_WITHDOCBAG: true
         IDX_SAVE_POSITION: false
         IDX_MORE_INFO: false
         IDX_CONCEPTUAL: true
         IDX_ZIP_CACHE: true
     STRATEGIES
         DOC_IMPLEMENTATION: FAST
              DOC_MAX: 262144
              IDX_DONTINDEXTHIS: C:/MYCLASS_MODEL/config/dontindexthiswords_EMPTY.txt
              DOC_ENCODING: ISO-8859-1
              DOC_SIZE_NAME: 12
              DOC_MAXOCCLENGTH: 5000000
              SEPARATOR: ¦
            GLOSS_NAME: Glossaries
            RENAMING
              FILE_RENAME: false
              FILE_COLLECTION_CASE: NOCHANGE
              FILE_NAME_CASE: NOCHANGE
              FILE_EXTENTION_CASE: NOCHANGE
            PROPERTIES
              DOC_PROPERTIES_MAXBIT: 12
              DOC_PROPERTIES_MAX_LENGHT: 256
              HOPE_COMPRESSION: 64
              MAX_IN_ZIP_CACHE: 64
         WORD_IMPLEMENTATION: FAST
              WORD_MAX: 1048576
              IDX_MFLF_ENCODING :UTF-8
              WORD_MINLENGTH: 1
              WORD_MAXLENGTH: 40
              WORD_NFIRSTOFDOC: 600
          STEMMER
              WORD_USE_STEMMER: false
              STEM_DOC: false
              WORD_STEMMING_LANG: english
              STEM_CACHE_COUNT: 262144
              STEM_KEEP_LIST: false
              ACTUAL_LANGUAGE: _EN
          QUOTEREF
              REALREF_MAX_CHECK: 12
              REF_MAX_THREAD: 4
          WILDCHAR
              WORD_EXPANSION: true
              WORD_EXPANSION_RELOAD: true
              WORD_MAX_EXPANSION: 100
              DOCNAME_EXPANSION: true
              DOCNAME_EXPANSION_RELOAD: true
              DOCNAME_MAX_EXPANSION: 1000
              DOCNAME_BROWSE_INSENSITIVE: true
         OBJSTO_IMPLEMENTATION: FAST
              OBJ_PW2: 0
              OBJ_NB: 1
              OBJ_SMALL_SIZE: 64
              OBJ_STORE_ASYNC: false
              OBJ_STORE_MAX_QUEUE: 8192
              OBJ_COMPRESSION: YES
     CACHE WRITE
              CACHE_IMPLEMENTATION_INDEXING: FAST
              INDEXING_CACHE_SIZE: 268435456
              KEEP_IN_CACHE: 90
              IDX_CACHE_COUNT: 2097152
              IDX_RESERVE: 4696
     CACHE READ
              CACHE_IMPLEMENTATION_READ: BIG
              QUERY_CACHE_SIZE: 134217728
              QUERY_CACHE_COUNT: 131072
     QUERY OPTION
         NEAR_DISTANCE: 15
         MAX_CITATION: 100
         MAX_RESPONSE: 1000
     wordmax:1048576
     init mode:NEW

## init all structures

     init mode:NEW
     IO warning file IDX is not present:C:/MYCLASS_MODEL/data/langdetect/rootidx
     save Master String Table File for: C:/MYCLASS_MODEL/data/langdetect/WORD_dict id: ext
     Before GC word table OK: 39804536
     After GC word table OK: 33109760
     save Byte Vector: C:/MYCLASS_MODEL/data/langdetect/sto0/ObjectStore3.def_SMALL
     save Int Vector: C:/MYCLASS_MODEL/data/langdetect/sto0/ObjectStore3.def_REALSIZE
     save Master ObjectStore File for: C:/MYCLASS_MODEL/data/langdetect/sto0/ObjectStore3.def id: ext
     save Byte Vector: C:/MYCLASS_MODEL/data/langdetect/sto0/ObjectStore3.def_SMALL
     --- vector is closed now:ObjectStore3.def_SMALL
     save Int Vector: C:/MYCLASS_MODEL/data/langdetect/sto0/ObjectStore3.def_REALSIZE
     --- vector is closed now:ObjectStore3.def_REALSIZE
     --- Object Store is closed now 
     Before GC ObjectStore OK: 48377136
     After GC ObjectStore OK: 32967032
     save Master String Table File for: C:/MYCLASS_MODEL/data/langdetect/DOC_name id: ext
     save Int Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_size
     save Long Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_date
     save Bit Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_invalid
     save Master String Table File for: C:/MYCLASS_MODEL/data/langdetect/DOC_properties_name id: ext
     save Byte Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_properties_bit_zip
     save Int Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_properties_bit
     save Byte Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_properties_bit_zip
     --- vector is closed now:DOC_properties_bit_zip
     Before GC doc table OK: 38390928
     After GC doc table OK: 38391024
     Before GC ready to load OK: 38391024
     After GC ready to load OK: 38322848
     mai 30, 2018 9:37:46 PM org.olanto.idxvli.IdxIO loadindexdoc
     INFOS: open ObjectStore4 RW
     load Master ObjectStore File for: C:/MYCLASS_MODEL/data/langdetect/sto0/ObjectStore3.def id: ext
     load Byte Arrays Vector: C:/MYCLASS_MODEL/data/langdetect/sto0/ObjectStore3.def_SMALL
     --- Byte Array Vector parameters, Current version: ByteArrayVector_InMemory 2.1
     pathName: C:/MYCLASS_MODEL/data/langdetect/sto0
     fileName: ObjectStore3.def_SMALL
     size: 1048576
     fixedArraySize: 32
     maxUsedlength: 0
     load Int Vector: C:/MYCLASS_MODEL/data/langdetect/sto0/ObjectStore3.def_REALSIZE
     mai 30, 2018 9:37:48 PM org.olanto.idxvli.IdxIO loadindexdoc
     INFOS: open wordstable RW
     load Master String Table File for: C:/MYCLASS_MODEL/data/langdetect/WORD_dict id: ext
     mai 30, 2018 9:37:49 PM org.olanto.idxvli.IdxIO loadindexdoc
     INFOS: open docstable
     load Master String Table File for: C:/MYCLASS_MODEL/data/langdetect/DOC_name id: ext
     load Int Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_size
     load Long Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_date
     load Bit Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_invalid
     mai 30, 2018 9:37:50 PM org.olanto.idxvli.doc.Documents1 <init>
     INFOS: open documentProperties RW
     load Master String Table File for: C:/MYCLASS_MODEL/data/langdetect/DOC_properties_name id: ext
     load Long Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_properties_bit
     load Byte Arrays Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_properties_bit_zip
     --- Byte Array Vector parameters, Current version: ByteArrayVector_InMemory 2.1
     pathName: C:/MYCLASS_MODEL/data/langdetect
     fileName: DOC_properties_bit_zip
     size: 4096
     fixedArraySize: 262144
     maxUsedlength: 46
     --- Bit Array Vector parameters, Current version: BitArrayVector_ZIP_WithCache 2.1
     pathName: C:/MYCLASS_MODEL/data/langdetect
     fileName: DOC_properties_bit
     size: 4096
     fixedArraySize: 262144
     START [2018/05/30 21:37:50] : load vocabulary for wildchar expansion
     nb word:0
     STOP [2018/05/30 21:37:50]: load vocabulary for wildchar expansion - 0 ms
     START [2018/05/30 21:37:50] : load document list for wildchar expansion
     nb docs:0
     STOP [2018/05/30 21:37:50]: load document list for wildchar expansion - 0 ms

## need of memory

     Before GC load OK: 65208576
     After GC load OK: 50930792

## start first pass

     indexdir:C:/MYCLASS_MODEL/sample/langdetect
     C:/MYCLASS_MODEL/sample/langdetect/corpus_dgt2014.mflf:open in: UTF-8
     freeSize: (NA)  cnt:401448 actual size:0
     doc:0 cnt:401448 free:49475616 word:401448 actual size:0(Kb)  Mem:429141(Kb)
     mean time to save a word:0.0056819315 ms
     cnt idx word 10204531 time(s)23 Kword/sec:442
     segcnt 401448


## start second pass

     START [2018/05/30 21:38:08] : doc bag build
     indexdir:C:/MYCLASS_MODEL/sample/langdetect
     C:/MYCLASS_MODEL/sample/langdetect/corpus_dgt2014.mflf:open in: UTF-8
     STOP [2018/05/30 21:38:09]: doc bag build - 1188 ms
     freeSize: (NA)  cnt:0 actual size:0
     doc:21537 cnt:0 free:0 word:401448 actual size:0(Kb)  Mem:224420(Kb)
     mean time to save a word:Infinity ms
     cnt idx word 10787417 time(s)24 Kword/sec:443
     segcnt 401448

## display statistic

     STATISTICS global:
     wordmax: 1048576, wordnow: 401448, used: 38%
     documax: 262144, docunow: 21537, used: 8%
     docIdx: 21537 docValid: 21537, valid: 100%
     totidx: 0

## save and close all structures

     ------------------------------------------------------------
     - WORDS TABLE STAT                                         -
     ------------------------------------------------------------
     DICTIONNARY:
     String Table statistics :C:/MYCLASS_MODEL/data/langdetect/WORD_dict id: ext
       Current version: StringTable_HomeHash_InMemory 2.1
       utilSize: 1048575 count: 401448 collision: 145315
     
     mai 30, 2018 9:38:09 PM org.olanto.idxvli.doc.Documents1 printStatistic
     INFOS: 
     ------------------------------------------------------------
     - DOCS TABLE STAT                                         -
     ------------------------------------------------------------
     mode:INCREMENTAL
     
     REFERENCE STRUCTURE:
     String Table statistics :C:/MYCLASS_MODEL/data/langdetect/DOC_name id: ext
       Current version: StringTable_HomeHash_InMemory 2.1
       utilSize: 262143 count: 21537 collision: 22669
     
     SIZE STRUCTURE:IntVector_InMemory: C:/MYCLASS_MODEL/data/langdetect/DOC_sizestatistics -> 
       size: 262144
     
     DATE STRUCTURE:LongVector_InMemory: C:/MYCLASS_MODEL/data/langdetect/DOC_datestatistics -> 
       size: 262144
     
     INVALID STATUS STRUCTURE:BitVector_InMemoryZIP: C:/MYCLASS_MODEL/data/langdetect/DOC_invalidstatistics -> 
       size: 262144
     
     PROPERTIES STRUCTURE:String Table statistics :C:/MYCLASS_MODEL/data/langdetect/DOC_properties_name id: ext
       Current version: StringTable_HomeHash_InMemory 2.1
       utilSize: 8191 count: 0 collision: 0
     Bit Array Vector with cache statistics -> C:/MYCLASS_MODEL/data/langdetect/DOC_properties_bit
       size: 4096
       fixedArraySize: 262144
       Only for BIG, hopeCompression: 64, maxUsedLength: 46
       actualCompression: 5698
       ops: 0 ops InCache: 0 countRefresh: 0 maxInCache: 64
     freeSize: (NA)  cnt:0 actual size:0
     doc:21537 cnt:0 free:0 word:401448 actual size:0(Kb)  Mem:224420(Kb)
     mean time to save a word:Infinity ms
     cnt idx word 10787417 time(s)25 Kword/sec:415
     segcnt 401448
     mai 30, 2018 9:38:10 PM org.olanto.idxvli.IdxIO saveindexdoc
     INFOS: end of idx save
     mai 30, 2018 9:38:10 PM org.olanto.idxvli.IdxIO saveindexdoc
     INFOS: end of rdnbag save
     mai 30, 2018 9:38:10 PM org.olanto.idxvli.doc.Documents1 close
     INFOS: mode close:INCREMENTAL
     save Master String Table File for: C:/MYCLASS_MODEL/data/langdetect/DOC_name id: ext
     --- StringTable is closed now 
     save Int Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_size
     --- vector is closed now:DOC_size
     save Long Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_date
     --- vector is closed now:DOC_date
     save Bit Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_invalid
     --- vector is closed now:DOC_invalid
     save Master String Table File for: C:/MYCLASS_MODEL/data/langdetect/DOC_properties_name id: ext
     --- StringTable is closed now 
     save Int Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_properties_bit
     save Byte Vector: C:/MYCLASS_MODEL/data/langdetect/DOC_properties_bit_zip
     --- vector is closed now:DOC_properties_bit_zip
     --- vector is closed now:DOC_properties_bit
     --- Properties Manager is closed now 
     mai 30, 2018 9:38:11 PM org.olanto.idxvli.doc.Documents1 close
     INFOS: --- DocumentManager is closed now 
     mai 30, 2018 9:38:11 PM org.olanto.idxvli.IdxIO saveindexdoc
     INFOS: end of docstable save
     save Master String Table File for: C:/MYCLASS_MODEL/data/langdetect/WORD_dict id: ext
     --- StringTable is closed now 
     --- WordManager is closed now 
     mai 30, 2018 9:38:11 PM org.olanto.idxvli.IdxIO saveindexdoc
     INFOS: end of wordstable save
     mai 30, 2018 9:38:11 PM org.olanto.idxvli.IdxIO saveindexdoc
     INFOS: end of other save
     mai 30, 2018 9:38:11 PM org.olanto.idxvli.IdxIO saveindexdoc
     INFOS: START objstore close 
     save Master ObjectStore File for: C:/MYCLASS_MODEL/data/langdetect/sto0/ObjectStore3.def id: ext
     save Byte Vector: C:/MYCLASS_MODEL/data/langdetect/sto0/ObjectStore3.def_SMALL
     --- vector is closed now:ObjectStore3.def_SMALL
     save Int Vector: C:/MYCLASS_MODEL/data/langdetect/sto0/ObjectStore3.def_REALSIZE
     --- vector is closed now:ObjectStore3.def_REALSIZE
     mai 30, 2018 9:38:11 PM org.olanto.idxvli.IdxIO saveindexdoc
     --- Object Store is closed now 
     STOP [2018/05/30 21:38:11]: global time - 27845 ms
     INFOS: FINISH objstore close 
     mai 30, 2018 9:38:11 PM org.olanto.idxvli.IdxConstant closeLogger
     INFOS: CLOSE Common Log File ---------------------------------------------------------
     mai 30, 2018 9:38:11 PM org.olanto.idxvli.IdxConstant closeLogger
     INFOS: CLOSE Detail Log File ---------------------------------------------------------


## duration

     BUILD SUCCESSFUL (total time: 31 seconds)
     