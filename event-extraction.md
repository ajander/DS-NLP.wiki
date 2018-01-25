## Event Extraction

**[Joint Extraction of Events and Entities within a Document Context, 2016](https://www.cs.cmu.edu/~bishan/papers/joint_event_naacl16.pdf)**

This is the paper I'm presenting in Journal Club.

**[DeRiVE 2011](https://pdfs.semanticscholar.org/3dcd/fc3d743947d19c76145e12fb5197907e24b7.pdf#page=58)**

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

**[Comparable Study of Event Extraction in Newswire and Biomedical
Domains](https://www.aclweb.org/anthology/C14-1214)**

An event usually consists of a trigger and an argument.
* trigger - typically a verb or nominalized verb  that denotes the presence of the event
* argument - usually entities (arguments are assigned semantic roles that characterise their contribution towards the event
description)

**[Event Extraction as Dependency Parsing, 2011](https://nlp.stanford.edu/pubs/dmcc-acl-2011.pdf)**

