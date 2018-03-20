## Training a model from scratch using spaCy 2.0

Procedure:
* Use regex and manual annotation to create a labeled dataset
* Train and evaluate spaCy ner model on labeled dataset
* For new documents, the NER model should be able to find the entities. No regex or manual inspection.

Note: How to test accuracy of model? Is evaluating against the labeled dataset sufficient, or do we need to have another person look at examples and judge whether the model tags them correctly?

Possible enhancements to implement

To decrease training time, as described [here](https://github.com/explosion/spaCy/issues/1363):
* Use **spacy train** command from command line. This could be difficult in Windows.
* Make documents (currently paragraphs) into shorter pieces of text, on the hypothesis that longer documents increase training time (anecdotal).
* Check for thread contention. If this is the issue, explicitly set the number of threads to use.
* Check whether dropout is being used. If not, add it. The version of spaCy I'm working with may not have the defaults set intelligently. **Need to check the default settings, regardless of training speed.**
* Alternatively, try training ner in spaCy 1.9, which apparently doesn't use deep learning.

The entities I'm most interested in are the rarest ones. I'm expecting (after training is finally done) that the model will perform worst on these entities. Some possible solutions:
* Augment the training data by generating artificial documents that contain these entities. 
* Use a rules-based approach for these particular entities, after labeling other more common entities with the ner model (therefore taking other entities out of the running and decreasing opportunities for the rules-based model to get confused). 

For model accuracy, the quality of the labeled dataset is of primary importance. Take time to prepare accurately labeled training and evaluation sets.

## spaCy's NER model: Embed, Encode, Attend, Predict

**Embed**

Use embedding table to map sparse binary vectors to dense continuous vectors. Provides a representation of each individual token.
* Features: norm, prefix, suffix, shape
* Each feature is converted to a hash value

**Encode**

Use bidirectional RNN to map a sequence of word vectors to a sentence matrix. Provides a representation of tokens in context.
* Uses trigram CNN?

**Attend**

Given a sentence matrix and a context vector, produce a single summary vector.

**Predict**

Structured prediction using a transition-based parser.
* Multilayer perceptron?