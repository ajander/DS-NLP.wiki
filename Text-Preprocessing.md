### Text Preprocessing

##### Typical Steps

1. Tokenize
2. Remove punctuation
2. Remove digits
3. Lowercase
4. Replace with stem (or lemma)
5. Remove stopwords
6. Filter tokens based on document frequency

### Topic Modeling

#### Evaluating Topic Model

* Don't use perplexity
* Use semantic coherence (gensim has implementation)
  * Need to use a held-out reference corpus

#### Visualizing Topic Model

pyLDAvis

