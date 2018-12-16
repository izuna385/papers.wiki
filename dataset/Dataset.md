# Dataset pages
* If could, note for what purpose dataset was created

# Entity linking
* **CoNLL-YAGO**  (Hoffart et al., 2011): the CoNLL 2003 shared task including testa of 4791 mentions in 216 documents, and testb of 4485 mentions in 213 documents.For more details, for example, see [this paper](./008_Neural_Collective_Entity_Linking).

* **TAC2010**  (Ji et al., 2010): constructed for the Text Analysis Conference that comprises 676 mentions in 352 documents for testin]g.

  * In [this paper](./008_Neural_Collective_Entity_Linking), they said that this dataset is a 'easy' case since it has only two mentions per document on avarage and high prior probabilities of correct candidates.

* **ACE2004**  (Ratinov et al., 2011): a subset of ACE2004 co-reference documents including 248 mentions in 35 documents, which is annotated by Amazon Mechanical Turk.

* **AQUAINT**  (Milne and Witten, 2008): 50 news articles including 699 mentions from three different news agencies.

* **WW**  (Guo and Barbosa, 2017): a new benchmark with balanced prior distributions of mentions, leading to a hard case of disambiguation. It has 6374 mentions in 310 documents automatically extracted from Wikipedia.

  * In [this paper](./008_Neural_Collective_Entity_Linking), they said that this dataset is a 'hard' case since it has the most mentions with balanced prior probabilities.

* **AIDA** is created by (Hoffart et al., 2011), which includes 1,393 docu- ments and 27,816 mentions referring to Wikipedia entries.For more detai, see [this paper](./009_Bridging_Text_and_Knowledge_by_Learning_Multi-Prototype_Entity_Mention_Embedding)

* **CoNLL** The CoNLL dataset is a popular NED dataset constructed by Hoffart et al.(Hoffart et al., 2011). The dataset is based on NER data from the CoNLL 2003 shared task, and consists of training, development, and test sets, containing 946, 216, and 231 documents,respectively.For more detail, see [here](https://arxiv.org/pdf/1601.01343.pdf)

# NER.
* **BC5DR** is from the most recent BioCreative V Chemical and Disease Mention Recognition task. It has 1,500 articles containing 15,935 Chemical and 12,852 Disease mentions.

* **NCBI-disease** focuses on Disease Name Recognition. It contains 793 abstracts and 6,881 Disease mentions.

* **LaptopReview** is from the SemEval 2014 Challenge, Task 4 Subtask 1 (Pontiki et al., 2014) focusing on laptop aspect term (e.g., “disk drive”) Recognition. It consists of 3,845 review sentences and 3,012 AspectTerm mentions.

* **WikilinksBED** dataset is a large-scale NED dataset of text fragments from the web, which is significantly noisier and more challenging than existing news-based datasets. Research in which this dataset is used is. for example, [here](./003_Effective_Use_of_Context_in_Noisy_Entity_Linking)

* **CADEC** consists of 1,250 posts from the medical forum AskaPatient. These posts were manually annotated by medical experts and a clinical ter- minologist for drugs, ADEs, diseases, symptoms, and findings. Among all 9,111 annotated entities, there are 1,800 drug entities and 6,318 ADE entities.  
see [Medication and Adverse Event Extraction from Noisy Text](https://aclanthology.coli.uni-saarland.de/papers/U17-1009/u17-1009)

* **i2b2 corpra** dataset focuses on the identification of medica- tions and medication-related information, such as their dosages, modes of administration, frequen- cies, durations, and reasons for administration, in discharge summaries.
see [Medication and Adverse Event Extraction from Noisy Text](https://aclanthology.coli.uni-saarland.de/papers/U17-1009/u17-1009), or other papers.

# Knowledge base/graph

* **Crosswikis** : a dictionary computed from a Google crawl of the web that stores the frequency with which a mention links to a particular entity. see [here](./001_Entity_Linking_via_Joint_Encoding_of_Types,Descriptions,and_Context)

* **SNOMED-CT** is a medical knowledge base of 327,000 concepts. For example of use, see [Mapping Text to Knowledge Graph Entities using Multi-Sense LSTMs](https://aclanthology.coli.uni-saarland.de/papers/D18-1221/d18-1221)

* **reversed WordNet task** 's goal is to associate a multi-word definition to the correct lemma. For example of use, see [Mapping Text to Knowledge Graph Entities using Multi-Sense LSTMs](https://aclanthology.coli.uni-saarland.de/papers/D18-1221/d18-1221)

* **UMLS** has terminologies related to medical concepts, and, for example, [this](https://arxiv.org/abs/1807.03399) research uses its MRCONSO table as terminology vocabulaly. Its MRCONSO table has 3,5million entities, represented by 7.6 million strings in total.

# Entity typing
* *WIKI* and *ONTONOTES* are well-establised and widely-used entity-typing dataset.

![table](img/00107.png)

# Text classification
* **Cora** dataset is for document classification. For example of use, see [Mapping Text to Knowledge Graph Entities using Multi-Sense LSTMs](https://aclanthology.coli.uni-saarland.de/papers/D18-1221/d18-1221)

# Abbreviation

* **Abbrev** dataset 3 developed by
Stevenson, et al. (Stevenson et al., 2009) contains examples of 300 ambiguous abbreviations found in MEDLINE that were initially presented by (Liu et al., 2001). For more detail, see [here](http://www.aclweb.org/anthology/W17-2334).

# Word Sense Disambiguation / Word Similarity

* **MSH-WSD** dataset 5 developed by (Jimeno- Yepes et al., 2011) contains 203 ambiguous terms and abbreviations from the 2010 MEDLINE base- line. For more detail, see [here](http://www.aclweb.org/anthology/W17-2334).

* **UMNSRS** datasets consists of pairs of UMLS concepts with judgments of similarity(566 pairs) and relatedness(587 pairs), as assignd by medical experts. For example of use, see [here](http://aclweb.org/anthology/W18-3026)

* **WikiSRS** is a novel dataset of similarity and relatedness judgments of paired Wikipedia entities, created by [them](http://aclweb.org/anthology/W18-3026)
# Corpus

* **Medline** is a biblio- graphic database containing around 23 million ci- tations to journal articles in the biomedical do- main and is maintained by National Library of Medicine. The 2015 Medline Baseline encom- passes approximately 5,600 journals starting from 1948, and contains 22,775,609 citations, of which 13,835,206 contain abstracts.For more detail, see, for example, [here](http://www.aclweb.org/anthology/W17-2334).
