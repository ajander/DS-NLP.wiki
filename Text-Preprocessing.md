## Text Preprocessing

### Outline

* Background
* Motivation
* Typical preprocessing steps
* Vectorization

### Background

* Document: An individual sample of text. For example, a tweet, a news article, a consumer complaint.
* Tokens: The units of which a document is composed. Usually token = word.
* Corpus: A collection of documents.
* Vocabulary: The collection of tokens that appear in the corpus.

### Typical Steps

* Exploration
  * View samples of text
  * Look at document lengths, presence of special characters, ...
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

spaCy's entire processing pipeline, including POS tagging, happens up-front in the ```doc = nlp(text)``` step. The POS tags are then available as an attribute of the token. spaCy uses [Universal POS Tags](http://universaldependencies.org/u/pos/all.html). 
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

