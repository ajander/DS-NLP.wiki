### Text Preprocessing

##### Typical Steps

1. Tokenize
2. Remove punctuation
2. Remove digits
3. Lowercase
4. Replace with stem (or lemma)
5. Remove stopwords
6. Filter tokens based on document frequency

Papers:
* Understanding Text Preprocessing for Latent Dirichlet Allocation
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

