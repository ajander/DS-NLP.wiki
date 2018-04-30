### Text Preprocessing

##### Outline

##### Background

* Document: An individual sample of text. For example, a tweet, a news article, a consumer complaint.
* Tokens: The units of which a document is composed. Usually token = word.
* Corpus: A collection of documents.
* Vocabulary: The collection of tokens that appear in the corpus.

##### Typical Steps

* Segmentation
  * Tokenize
* Normalization
  * Lowercase
  * Stem or lemmatize
* Filtering
  * Remove punctuation and numerical tokens
  * Remove stopwords
  * Filter based on document frequency
  * Filter based on other rules (word length, POS, ngram rules, ...)

Note: Need to collect any ngrams or phrases you might want to use BEFORE filtering out any tokens. But probably AFTER normalizing the tokens somewhat, because you probably want to filter the ngrams/phrases based on document frequency.

If working with single-word tokens, probably do want to lemmatize and filter based on document frequency. Stopword list not that important.

If working with multi-word ngrams, probably do not want to lemmatize (phrases won't make sense) and filtering based on document frequency won't get you very far because the more words in the ngram, the less probably it is just by nature. Doesn't tell you much about how important it is. Instead, use filtering rules on ngrams, probably involving a stopword list. 

1. Tokenize
2. Remove punctuation
2. Remove digits
3. Lowercase
4. Replace with stem (or lemma)
5. Remove stopwords
6. Filter tokens based on document frequency

Vectorization

tf - term frequency
* Just a count of each term in the vocabulary
* Idea is that terms used more frequently are more important for understanding the content of the doc
* Often just a binary 1/0 to indicate whether this word (in the vocabulary) was found in the doc

tfidf - term frequency inverse document frequency
* Count each term and then weight by the inverse document frequency - need equation
* Idea is that terms used frequently in this doc but not frequently in the corpus overall are important for understanding the content of this doc

In tf and tfidf:
* Each word is represented by a one-hot vector, with a single non-zero element
* Each doc is represented by a sparse vector
* Distance between docs is determined by words they have in common, no semantics encoded

word2vec / glove / skipthought
* Each word is represented by a distributed vector (not a one-hot vector)
* Word vectors come from neural network trained to a associate a word and its context
* Can use vectors from pre-trained model (trained, e.g., on Wikipedia text to learn which words show up in which contexts) or can train your own - but requires a large corpus
* Doc can be represented by the average of its word vectors, or by various other methods (either compositional or not)

What does each vectorization technique do for you?
* tf and tfidf

Papers:
* [Understanding Text Preprocessing for Latent Dirichlet Allocation](http://www.cs.cornell.edu/~xanda/winlp2017.pdf) - Stopword removal not important for LDA results, just remove most frequent words. Stemming/lemmatization is harmful for LDA, it conflates words that should be separate.
* website: "Secret" Recipe for Topic Modeling Themes
* stack exchange, cross validated, latent dirichlet allocation and preprocessing
* Text Preprocessing for Unsupervised Learning: Why It Matters, When It Misleads, etc.

### Topic Modeling

[Topic Modeling with topic coherence pipeline in gensim](https://markroxor.github.io/gensim/static/notebooks/topic_coherence_tutorial.html)

[A longer tutorial on LDA in gensim, end-to-end](https://www.machinelearningplus.com/nlp/topic-modeling-gensim-python/)

#### Evaluating Topic Model

* Don't use perplexity
* Use semantic coherence (gensim has implementation)
  * Need to use a held-out reference corpus. For example, Wikipedia (if your own data should have topics similar to those you'd find on Wikipedia)
  * [jhlau on github, topic interpretability](https://github.com/jhlau/topic_interpretability), from paper Machine Reading Tea Leaves: Automatically Evaluating Topic Coherence and Topic Model Quality
  * [Exploring the Space of Topic Coherence Measures](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.662.7267&rep=rep1&type=pdf), [palmetto on GitHub](https://github.com/dice-group/Palmetto)
* Can try word intrusion, but it relies on human assessment

#### Visualizing Topic Model

pyLDAvis

