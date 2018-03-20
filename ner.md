## Training a model from scratch using spaCy 2.0

Possible enhancements to implement

To decrease training time, as described [here](https://github.com/explosion/spaCy/issues/1363):
* Use **spacy train** command from command line. This could be difficult in Windows.
* Make documents (currently paragraphs) into shorter pieces of text, on the hypothesis that longer documents increase training time (anecdotal).
* Check for thread contention. If this is the issue, explicitly set the number of threads to use.
* Check whether dropout is being used. If not, add it. The version of spaCy I'm working with may not have the defaults set intelligently.
* Alternatively, try training ner in spaCy 1.9, which apparently doesn't use deep learning.
