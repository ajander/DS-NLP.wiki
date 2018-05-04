[Google's Wikilinks Corpus and how to use it](https://research.googleblog.com/2013/03/learning-from-big-data-40-million.html)  
[ReNoun: Fact Extraction for Nominal Attributes](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/42849.pdf) - By Google Research. For facts that don't appear in verb form. 

Information Extraction Links

* [Relation Extraction Slides Part 1 (Washington)](https://courses.cs.washington.edu/courses/cse517/13wi/slides/cse517wi13-RelationExtraction.pdf)
* [Relation Extraction Slides Part 2 (Washington)](https://courses.cs.washington.edu/courses/cse517/13wi/slides/cse517wi13-RelationExtractionII.pdf)
* [Information Extraction Slides (Stanford)](https://web.stanford.edu/class/cs124/lec/Information_Extraction_and_Named_Entity_Recognition.pdf)
* [Relation Extraction Slides (Carnegie Mellon)](http://www.cs.cmu.edu/~nbach/papers/A-survey-on-Relation-Extraction-Slides.pdf)
* [Stack Overflow suggestions for relation extractor](https://stackoverflow.com/questions/27588702/need-a-good-relation-extractor)
* [Latest OpenIE GitHub repo](https://github.com/dair-iitd/OpenIE-standalone)
* [Stanford OpenIE](https://nlp.stanford.edu/software/openie.shtml)
* [MITIE GitHub repo](https://github.com/mit-nlp/MITIE)
* [OpenIE 5.0 on GitHub](https://github.com/dair-iitd/OpenIE-standalone) - U of Washington successor to ReVerb and Ollie.

Papers:
* [A Brief Survey of Text Mining: Classification, Clustering and
Extraction Techniques](https://arxiv.org/pdf/1707.02919.pdf)
  * "There are many different techniques
proposed for relation extraction. The most common method
is consider the task as a classification problem: Given a couple of
entities co-occurring in a sentence, how to categorize the relation
between two entities into one of the fixed relation types."
* [Cross-Sentence N-ary Relation Extraction with Graph LSTMs](https://arxiv.org/pdf/1708.03743.pdf) - recent
* [A Survey of Deep Learning Methods for Relation Extraction](https://arxiv.org/pdf/1705.03645.pdf) - recent
* [Identifying Relations for Open Information Extraction](https://aclanthology.info/pdf/D/D11/D11-1142.pdf) - ReVerb. [Code on GitHub](https://github.com/knowitall/reverb): CLI.
* [Simple Coreference Resolution with Rich Syntactic and Semantic Features](https://aclanthology.info/pdf/D/D09/D09-1120.pdf) - ReNoun uses this technique for coreference resolution.
* [Open Language Learning for Information Extraction](https://aclanthology.info/pdf/D/D12/D12-1048.pdf) - OLLIE, builds on ReVerb using distant supervision (?).

Subtasks of event extraction:
* Named entity recognition
* Coreference resolution: finding all expressions (including pronouns) that refer to the same entity in a text
  * [Python library for coreference resolution](https://github.com/huggingface/neuralcoref) - Uses spaCy. Based on this paper: [Deep Reinforcement Learning for Mention-Ranking Coreference Models](https://cs.stanford.edu/people/kevclark/resources/clark-manning-emnlp2016-deep.pdf)
* Entity linking: aligning a textual mention of a named entity to an appropriate entry in a knowledge base
* Relation extraction (subj, pred, obj)
* Maybe text summarization? (then extract relation from summary - may be easier to identify an event through a summary than through individual sentences in a news article) - Can start by trying relation extraction on headlines

Possibly relevant to learn about:
* [TextRank: Bringing Order into Texts](https://web.eecs.umich.edu/~mihalcea/papers/mihalcea.emnlp04.pdf) - Used for keyphrase extraction
