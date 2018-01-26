[test link](https://drive.google.com/file/d/0B-pyijLtm8wlX1dnRW1qWDVJMTg/view?usp=sharing)

## Event Extraction

**[Joint Extraction of Events and Entities within a Document Context, 2016](https://www.cs.cmu.edu/~bishan/papers/joint_event_naacl16.pdf)**

This is the paper I'm presenting in Journal Club.

Note: [Automatic Content Extraction (ACE) Program](https://www.ldc.upenn.edu/collaborations/past-projects/ace) has annotated event data that may be useful for training.

**[REES: A Large-Scale Relation and Event Extraction System, 2000](https://www.aclweb.org/anthology/A/A00/A00-1011.pdf)**

Step 1: Developed ontology of events across many domains - political, financial, etc.

At the time of writing, REES handled 100 different types of relations (39) and events (61). Relations are, e.g., place-type, place-country, artifact-descriptor, artifact-name, org-nationality, org-founder, person-honorific, person-age, person-type, etc. Events cover domains of vehicle, transaction, personnel change, business, crime, financial, political, conflict, family.

System architecture:
* tagging
* co-reference resolution
* template generation

Tagging is pattern-based. Name tagger, noun phrase (NP) tagger, and Event tagger. 

NP tagger recognizes non-recursive base noun phrase (BNP, see Ramshaw and Marcus 1995), complex NPs for person, org, location, and artifact. Also store relations that are part of the NP at this point.

Event tagger uses lexicon-driven, syntactically-based generic patterns. Example pattern: 
```
{org/loc/person/artifact - subject} {"attack" - verb} {org/loc/person/artifact - direct object} "with" {weapon}
```
Can add new events by changing the verb.

Co-reference resolution resolves definite NPs of type org/person/loc and singular person pronouns (he/she) within 3 sentences. 

Template generation is basically just a re-formatting of the output for practical purposes. Also merges events. (For example, a person can't die more than once.)

Typical precision, recall, and F1 scores are around 70%. Some types of events have better scores than others.

They mention a training set. I'm not sure what kind of training was done.

A drawback is that it only handle verb-based events, not noun-based (such as "Bush's _meetings_ with anti-apartheid leaders"). Difficult because often these noun-based events refer to an event that was previously mentioned in verb-based form.

**[The stages of event extraction, 2006](https://github.com/ajander/NLP/blob/master/The%20stages%20of%20event%20extraction.pdf)**

ACE model has 34 predefined categories of events. In the ACE model, detection of events involves:
* detection of event anchors
* assignment of an array of attributes
* identification of arguments and assignment of roles
* determination of event coreference

Attributes are modality (asserted/other), polarity (pos/neg), genericity (specific/general), and tense (past/present/future/unspecified).

Pipeline (each step is handled by a machine-learned classifier):
* anchor identification - finding anchors and assigning them a type
* argument identification - for each event mention
* attribute assignment - for each event mention
* event coreference - determining which event mentions refer to the same event

They try 2 classifiers for the first three steps, [TiMBL](https://languagemachines.github.io/timbl/) and [MegaM](https://www.umiacs.umd.edu/~hal/megam/version0_3/), but only MegaM for event coreference. They trained and tested on an annotated ACE dataset used in MUC competitions. (539 training documents, 60 test documents)

Preprocessing: Tokenize, split into sentences, dependency parsing (Charniak parser), convert parses to dependency relations.

**Identifying event anchors**

* A word classification task (most anchors are a single word)
* Only look at certain parts of speech - nouns, verbs, adjectives, adverbs, pronouns, determiners, and prepositions. Each word with one of these tags is classified into one of the 34 event types (33 + None). 
* The _vast_ majority are of None type, therefore classify in two stages: 1) binary classifier to identify as event anchor or not, and 2) multi-class classifier for those that are anchors to determine their type.

Features used for anchor identification:
* Lexical features: full word, lowercase word, lemmatized word, POS tag, depth of word in parse tree
* WordNet features: ID of synset of first sense of the word, or of a WordNet entry that's morphologically related to the word (?)
* Left context (3 words): lowercase, POS tag
* Right context (3 words): lowercase, POS tag
* Dependency features: if a dependent, then the label of the relation is used as well as the dependency head word, its POS tag, and its entity type
* Related entity features: number of dependents of candidate word that are entities, labels of dependency relationss, etc...

Nearest neighbor classifier (TiMBL) had better accuracy for this stage (on the multi-class).

**Argument identification**

A pair classification task: An event mention and entity/timex/value mention in same sentence form a single classification instance.

Features used for argument identification:
* anchor word of event mention: full, lowercase, POS tag, depth in parse tree
* event type
* constituent head word of entity mention: full, lowercase, POS tag, depth in parse tree
* determiner of entity mention
* entity type and mention type (name/pronoun/other NP)
* dependency path between anchor word and constituent head word of entity mention: expressed as sequence of labels, of words, and of POS tags

Achieved ~82% accuracy, with maximum entropy classifier (MegaM).

**Attribute assignment**

**Event coreference**

Need to look at this more...

**[Using Document Level Cross-Event Inference, 2010](https://github.com/ajander/NLP/blob/master/Using%20Document%20Level%20Cross-Event%20Inference.pdf)**

There are easy-to-detect events that can be identified from local context (e.g., within sentence). Events that are harder to detect could be found by noting that certain types of events occur together with higher probability, so once you find the easy events, it can help you find the harder ones.

**[DeRiVE, 2011](https://pdfs.semanticscholar.org/3dcd/fc3d743947d19c76145e12fb5197907e24b7.pdf#page=58)**

This is a collection of papers about event extraction in relation to the semantic web.

A dataset with events (ontology-based): [datahub.io](https://old.datahub.io/dataset/event-media)

Papers cover:
* Question 1: How can events be detected and extracted?
* Question 2: How can events be modeled and represented? 
    * Example: [LODE, An Ontology for Linking Open Descriptions of Events](http://linkedevents.org/ontology/)

**"An Overview of Event Extraction from Text"**

Data-driven approaches vs. knowledge-driven methods

Data-driven event extraction
* Hierarchical clustering
* Weighted undirected bipartite graphs & clustering
* Support vector machines

Knowledge-driven event extraction
* Uses predefined or discovered linguistic patterns - either lexico-syntactic or lexico-semantic

Hybrid event extraction - most frequent and usually most successful
* Pattern-based algorithms with instance bootstrapping or initial clustering
* Lexico-sytactic patterns with conditional random fiels (depicted an undirected graphs)
* Bootstrap a weakly supervised pattern learning algorithm
with clusters

Note: Extracted events can be used to populate a knowledge base

**"Using Semantic Role Labeling to Extract Events from
Wikipedia"**

Has a [SPARQL endpoint](http://semantica.cs.lth.se/event.html) you can use to demo their event extractor

System architecture:
1. Semantic parsing using semantic role labeling (SRL). Uses a parsing module called Athena. Extracts predicate-argument structures (often called _propositions_ - these are what we want to extract)
2. Argument identification. Associates the proposition with a restricted set of VerbNet roles. (What does this mean?)
3. Disambiguation and linking of the time and location phrases to external resources
4. Mapping the structures to the LODE event model.

Frame semantics - assumes the meaning of a sentence is represented by a set of predicates and arguments. Framenet and Propbank applied this theory to annotate corpora. (Are there tools that I can use to similarly annotate my own corpus?)

Python library for SRL? Maybe. Also found [SENNA](http://ronan.collobert.com/senna/), a C library with SRL and other NLP tasks. All the Python libraries seem to be trying to mimic or build on this.

Selecting event propositions: Decided a proposition could fit an event if it contained a date, a place, and an agent.

Basically, their method is semantic role labeling followed by some filtering rules.

**[Event Extraction as Dependency Parsing, 2011](https://nlp.stanford.edu/pubs/dmcc-acl-2011.pdf)**

The issue addressed here is nested event structures.

**[Chinese News Event 5W1H Semantic Elements Extraction, 2012](https://github.com/ajander/NLP/blob/master/Chinese%20News%20Event%205W1H%20Semantic%20Elements%20Extraction.pdf)**

**[Semantics-based information extraction for detecting
economic events, 2013](https://link.springer.com/content/pdf/10.1007%2Fs11042-012-1122-0.pdf)**

**[Automated Detection of Financial Events in News Text, 2014](https://github.com/ajander/NLP/blob/master/Automated%20Detection%20of%20Financial%20Events%20in%20News%20Text.pdf)**

**[Comparable Study of Event Extraction in Newswire and Biomedical
Domains, 2014](https://www.aclweb.org/anthology/C14-1214)**

An event usually consists of a trigger and an argument.
* trigger - typically a verb or nominalized verb  that denotes the presence of the event
* argument - usually entities (arguments are assigned semantic roles that characterise their contribution towards the event
description)

**[Joint Event Extraction via Recurrent Neural Networks, 2016](https://cs.nyu.edu/~thien/pubs/jointEE.pdf)**

**[Improving Event Extraction via Multimodal Integration, 2017](https://github.com/ajander/NLP/blob/master/Improving%20Event%20Extraction%20via%20Multimodal%20Integration.pdf)**

## Event Models

**[LODE: Linking Open Descriptions of Events, 2009](https://cloudfront.escholarship.org/dist/prd/content/qt4pd6b5mh/qt4pd6b5mh.pdf)**

**[The Simple Event Model (SEM) Ontology, 2009](http://semanticweb.cs.vu.nl/2009/11/sem/)**







