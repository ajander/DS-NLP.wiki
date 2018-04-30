## Text Preprocessing

### Outline

* Background
* Typical Preprocessing Steps
* Sample Preprocessing Pipeline
* Vectorization

### Background

* Document: An individual sample of text. For example, a tweet, a news article, a consumer complaint.
* Tokens: The units of which a document is composed. Usually token = word.
* Corpus: A collection of documents.
* Vocabulary: The collection of tokens that appear in the corpus.

### Typical Preprocessing Steps

* Exploration
  * View samples of text
  * Look at document lengths, presence of special characters, etc.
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

### Sample Preprocessing Pipeline

Note: In general, ```t``` in the following refers to a string token. However, in spaCy code examples I'm using ```t``` to refer to a spaCy token object. To get the string associated with a token ```t```, use ```t.text```.

#### 1. Tokenize

Simple version: Split on whitespace   
```
tokens = text.split()
```

More sophisticated: Use tokenization tool from a package such as spaCy or NLTK  
```
import nltk
tokens = nltk.word_tokenize(text)
```

#### 2. Remove tokens that have non-alphabetic characters (e.g., punctuation and digits)

Can use regular expressions:
```
tokens = [t for t in tokens if not re.search(r'[^A-Za-z]', t)]
```

Or use spaCy token method:
```
tokens = [t for t in tokens if t.is_alpha]
```

#### 3. Possibly filter based on part-of-speech

Tag each token by part-of-speech, then use the tags for filtering.

The POS tags of a spaCy token object are available as an attribute of the token. spaCy uses [Universal POS Tags](http://universaldependencies.org/u/pos/all.html). 
```
valid_tags = {'ADJ', 'ADV', 'INTJ', 'NOUN', 'PROPN', 'VERB'}
tokens = [t for t in tokens if t.pos_ in valid_tags]
```

By default, NLTK uses the [Penn Treebank POS Tags](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html).
```
from nltk.tag import pos_tag
# Keep adjectives, nouns, and verbs
adj = {'JJ','JJR','JJS'}
noun = {'NN','NNS','NNP','NNPS'}
adverb = {'RB', 'RBR', 'RBS'}
verb = {'VB','VBD','VBG','VBN','VBP','VBZ'}
valid_tags = adj | noun | verb
tokens = [t for t in tokens if pos_tag(t) in valid_tags]
```

#### 4. Possibly stem or lemmatize

Stemming with NLTK:
```
from nltk.stem import PorterStemmer
stemmer = PorterStemmer()
tokens = [stemmer.stem(t) for t in tokens]
```

Lemmatization with NLTK:
```
from nltk.stem import WordNetLemmatizer
lemmatizer = WordNetLemmatizer()
tokens = [lemmatizer.lemmatize(t) for t in tokens]
```

spaCy also has lemmatization:
```
tokens = [t.lemma_ for t in tokens]
```

#### 5. Filter stopwords

Words that are very common across the corpus typically aren't very important to the meaning of a given document. Stopword lists of the most common words in a given language are available in NLTK, sklearn, and spaCy, among others.

Removing stopwords with NLTK:
```
from nltk.corpus import stopwords
en_stopwords = stopwords.words('en')
tokens = [t for t in tokens if t not in en_stopwords]
```

#### 6. Filter based on document frequency

Some words may be common in your corpus even if they're not common in the language overall. For example, in an FRB corpus, the token 'bank' may be very common and not indicative of the content of an individual document. 

On the other hand, tokens that are very rare in the corpus can indicate typos (such that the token only appears once with that particular spelling) or personal names. 

Tokens can be filtered based on how many documents (or what percentage of the documents) they appear in. For example:
```
from collections import Counter
doc_count = Counter()
for token_list in df['Tokens']:
    doc_count.update(set(token_list))
    
num_docs = len(df)
doc_freq = {k: v/num_docs for (k,v) in doc_count.items()}

# To filter the tokens in a given document:
tokens = [t for t in tokens if doc_count[t] >= 2]
tokens = [t for t in tokens if doc_freq[t] <= 0.5]
```

### Vectorization

Each document is now represented as a list of (hopefully meaningful) tokens. To cluster or classify the documents, the list of tokens for each document needs to be converted to a vector. Ideally, vectors for words with similar meaning would be near each other in the vector space. 

Most vectorization methods depend on the distributional hypothesis, which states that words that appear in the similar context have similar meanings. There are various ways of encoding this information into a vector. Two of the most common methods are:
* tfidf (count-based)
* neural word embeddings (prediction-based)

#### tfidf

tfidf: term frequency-inverse document frequency
* Count each term and then weight by inverse document frequency
* The idea is that terms used frequently in this document but not frequently in the corpus overall are important for understanding the content of this document
* sklearn has a [nice implementation](http://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html)

```
from sklearn.feature_extraction.text import TfidfVectorizer
corpus = [['the','sun','is','shining','today','it','is','a','great','day'],
          ['today','is','my','birthday','going','to','the','circus'],
          ['rain','again','today','is','the','sun','ever','coming','back'],
          ['check','the','weather','rain','or','sun','today']]

vectorizer = TfidfVectorizer()
tfidf_matrix =  vectorizer.fit_transform([' '.join(doc) for doc in corpus])
```

Each entry in the tfidf matrix (also called a document-term matrix) is a tfidf score for a given word in a given document. Each row is a document in the corpus and each column is a word in the vocabulary. 

#### Neural word embeddings (e.g., word2vec, GloVe)

Word embeddings
* Word vectors come from neural network trained to a associate a word and its context
* Can use vectors from pre-trained model (trained, e.g., on Wikipedia text to learn which words show up in which contexts) or can train your own - but requires a large corpus
* A document can be represented by the average of its word vectors or by various other methods (either compositional or not)

In spaCy, the pre-trained word vector for a token is available as a token attribute, ```token.vector```.
```
word2vec_matrix = np.array([np.mean([nlp(t).vector for t in doc], axis=0) for doc in corpus])
```