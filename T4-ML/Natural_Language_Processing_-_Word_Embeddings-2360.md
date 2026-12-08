# Project 2360: Natural Language Processing - Word Embeddings
----

## Resources

**Read or watch**:

* [Word embedding](https://en.wikipedia.org/wiki/Word_embedding)
* [Bag-of-words model](https://en.wikipedia.org/wiki/Bag-of-words_model)
* [tf-idf](https://en.wikipedia.org/wiki/Tf%E2%80%93idf)
* [Word2vec](https://en.wikipedia.org/wiki/Word2vec)
* [The Illustrated Word2vec](https://jalammar.github.io/illustrated-word2vec/)
* [Word2Vec Tutorial - The Skip-Gram Model](https://mccormickml.com/2016/04/19/word2vec-tutorial-the-skip-gram-model/)
* [Efficient Estimation of Word Representations in Vector Space](https://arxiv.org/abs/1301.3781)
* [Distributed Representations of Words and Phrases and their Compositionality](https://arxiv.org/abs/1310.4546)
* [GloVe: Global Vectors for Word Representation](https://nlp.stanford.edu/projects/glove/)
* [fastText](https://en.wikipedia.org/wiki/FastText)
* [Enriching Word Vectors with Subword Information](https://arxiv.org/abs/1607.04606)
* [Deep contextualized word representations (ELMo)](https://arxiv.org/abs/1802.05365)

**As references**:

* [gensim models.word2vec](https://radimrehurek.com/gensim/models/word2vec.html)
* [gensim models.fasttext](https://radimrehurek.com/gensim/models/fasttext.html)
* [gensim models.keyedvectors](https://radimrehurek.com/gensim/models/keyedvectors.html)
* [tf.keras.layers.Embedding](https://www.tensorflow.org/api_docs/python/tf/keras/layers/Embedding)
* [sklearn CountVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html)
* [sklearn TfidfVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html)
* [numpy.linalg.norm](https://numpy.org/doc/stable/reference/generated/numpy.linalg.norm.html)

## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What is natural language processing?
* What is a word embedding?
* What is bag of words?
* What is TF-IDF?
* What is CBOW?
* What is a skip-gram?
* What is an n-gram?
* What is negative sampling?
* What is word2vec, GloVe, fastText, ELMo?

## Requirements

### General

* Allowed editors: `vi`, `vim`, `emacs`
* All your files will be interpreted/compiled on Ubuntu 20.04 LTS using `python3` (version 3.9)
* Your files will be executed with `numpy` (version 1.25.2), `tensorflow` (version 2.15) and `gensim`
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style (version 2.11.1)
* All your modules should have documentation (`python3 -c 'print(__import__("my_module").__doc__)'`)
* All your classes should have documentation (`python3 -c 'print(__import__("my_module").MyClass.__doc__)'`)
* All your functions (inside and outside a class) should have documentation (`python3 -c 'print(__import__("my_module").my_function.__doc__)'` and `python3 -c 'print(__import__("my_module").MyClass.my_function.__doc__)'`)
* For tasks 2 and 4, the only allowed import is `import gensim`
* For task 3, the only allowed import is `import tensorflow as tf`
* You should not import any module unless it is being used
* All your files must be executable
* The length of your files will be tested using `wc`

## Quiz questions

#### Question #0

Word2Vec uses:

 * Character n-grams

 * A co-occurrence matrix

 * A shallow neural network with a single hidden layer

 * A bidirectional LSTM language model

#### Question #1

GloVe builds its word vectors from:

 * Character n-grams

 * Global word-word co-occurrence statistics of the corpus

 * A bidirectional LSTM language model

 * The hidden states of a transformer encoder

#### Question #2

What does fastText add on top of the word2vec approach?

 * It represents each word as a bag of character n-grams, so it can build vectors for words it never saw in training

 * It replaces the neural network with a co-occurrence matrix

 * It produces a different vector for a word depending on the sentence it appears in

 * It removes the need for a training corpus

#### Question #3

ELMo word representations come from:

 * A single hidden layer trained with negative sampling

 * A count of how often each word appears in a document

 * The internal states of a deep bidirectional language model, so a word's vector depends on its context

 * A fixed lookup table that gives each word one vector regardless of context

#### Question #4

In the skip-gram architecture, the model is trained to:

 * Predict the center word from the surrounding context words

 * Predict the surrounding context words from the center word

 * Predict the next sentence in a document

 * Count how many documents contain each word

#### Question #5

In TF-IDF, a word that appears in every document of the corpus gets:

 * The highest inverse document frequency of any word

 * The lowest inverse document frequency of any word

 * An inverse document frequency of exactly 1 in every TF-IDF variant

 * A weight equal to its raw count

#### Question #6

What does negative sampling do when training word2vec?

 * It removes rare words from the vocabulary before training

 * It updates the weights for the true context word and only a small number of randomly drawn "negative" words, instead of the whole vocabulary

 * It flips the sign of the embedding vectors after each epoch

 * It trains the model only on sentences that contain negation words

## Tasks
---
### 0. Bag Of Words

Write a function `def bag_of_words(sentences, vocab=None):` that creates a bag of words embedding matrix:

- `sentences` is a list of sentences to analyze
- `vocab` is a list of the vocabulary words to use for the analysis
  - If `None`, all words within `sentences` should be used
- Sentences are lowercased, possessive `'s` endings are dropped and punctuation is removed before the words are counted
- When `vocab` is `None`, the features are the unique words of all sentences, sorted
- Returns: `embeddings, features`
  - `embeddings` is a `numpy.ndarray` of shape `(s, f)` containing the embeddings (integer word counts)
    - `s` is the number of sentences in `sentences`
    - `f` is the number of features analyzed
  - `features` is a `numpy.ndarray` of the features used for `embeddings`

```
$ cat 0-main.py
#!/usr/bin/env python3

bag_of_words = __import__('0-bag_of_words').bag_of_words

sentences = ["Holberton school is Awesome!",
             "Machine learning is awesome",
             "NLP is the future!",
             "The children are our future",
             "Our children's children are our grandchildren",
             "The cake was not very good",
             "No one said that the cake was not very good",
             "Life is beautiful"]
E, F = bag_of_words(sentences)
print(E)
print(F)
$ ./0-main.py
[[0 1 0 0 0 0 0 0 1 1 0 0 0 0 0 0 0 0 0 1 0 0 0 0]
 [0 1 0 0 0 0 0 0 0 1 1 0 1 0 0 0 0 0 0 0 0 0 0 0]
 [0 0 0 0 0 1 0 0 0 1 0 0 0 1 0 0 0 0 0 0 0 1 0 0]
 [1 0 0 0 1 1 0 0 0 0 0 0 0 0 0 0 0 1 0 0 0 1 0 0]
 [1 0 0 0 2 0 0 1 0 0 0 0 0 0 0 0 0 2 0 0 0 0 0 0]
 [0 0 0 1 0 0 1 0 0 0 0 0 0 0 0 1 0 0 0 0 0 1 1 1]
 [0 0 0 1 0 0 1 0 0 0 0 0 0 0 1 1 1 0 1 0 1 1 1 1]
 [0 0 1 0 0 0 0 0 0 1 0 1 0 0 0 0 0 0 0 0 0 0 0 0]]
['are' 'awesome' 'beautiful' 'cake' 'children' 'future' 'good'
 'grandchildren' 'holberton' 'is' 'learning' 'life' 'machine' 'nlp' 'no'
 'not' 'one' 'our' 'said' 'school' 'that' 'the' 'very' 'was']
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/word_embeddings`
- File: `0-bag_of_words.py`

---
### 1. TF-IDF

Write a function `def tf_idf(sentences, vocab=None):` that creates a TF-IDF embedding:

- `sentences` is a list of sentences to analyze
- `vocab` is a list of the vocabulary words to use for the analysis
  - If `None`, all words within `sentences` should be used
  - A provided `vocab` is cleaned the same way as the sentences and keeps its order
- The term frequency of a word is its count in the sentence divided by the number of words in the sentence
- The inverse document frequency is the smoothed form `log((1 + N) / (1 + df)) + 1`, where `N` is the number of sentences and `df` the number of sentences that contain the word
- Each sentence's row is L2 normalized
- Returns: `embeddings, features`
  - `embeddings` is a `numpy.ndarray` of shape `(s, f)` containing the embeddings
    - `s` is the number of sentences in `sentences`
    - `f` is the number of features analyzed
  - `features` is a `numpy.ndarray` of the features used for `embeddings`

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/word_embeddings`
- File: `1-tf_idf.py`

---
### 2. Train Word2Vec

Write a function `def word2vec_model(sentences, vector_size=100, min_count=5, window=5, negative=5, cbow=True, epochs=5, seed=0, workers=1):` that creates, builds and trains a `gensim` `word2vec` model:

- `sentences` is a list of sentences to be trained on
- `vector_size` is the dimensionality of the embedding layer
- `min_count` is the minimum number of occurrences of a word for use in training
- `window` is the maximum distance between the current and predicted word within a sentence
- `negative` is the size of negative sampling
- `cbow` is a boolean to determine the training type; `True` is for CBOW; `False` is for Skip-gram
- `epochs` is the number of iterations to train over
- `seed` is the seed for the random number generator
- `workers` is the number of worker threads to train the model
- Returns: the trained model

```
$ cat 2-main.py
#!/usr/bin/env python3

from gensim.test.utils import common_texts
word2vec_model = __import__('2-word2vec').word2vec_model

print(common_texts[:2])
w2v = word2vec_model(common_texts, min_count=1)
print(w2v.wv["computer"])
$ ./2-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/word_embeddings`
- File: `2-word2vec.py`

---
### 3. Extract Word2Vec

Write a function `def gensim_to_keras(model):` that converts a `gensim` `word2vec` model to a `keras` Embedding layer:

- `model` is a trained `gensim` `word2vec` model
- The layer's weights are the model's word vectors (`model.wv.vectors`), and its input and output dimensions come from their shape
- Returns: the trainable `keras` Embedding

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/word_embeddings`
- File: `3-gensim_to_keras.py`

---
### 4. FastText

Write a function `def fasttext_model(sentences, vector_size=100, min_count=5, window=5, negative=5, cbow=True, epochs=5, seed=0, workers=1):` that creates, builds and trains a `gensim` `fastText` model:

- `sentences` is a list of sentences to be trained on
- `vector_size` is the dimensionality of the embedding layer
- `min_count` is the minimum number of occurrences of a word for use in training
- `window` is the maximum distance between the current and predicted word within a sentence
- `negative` is the size of negative sampling
- `cbow` is a boolean to determine the training type; `True` is for CBOW; `False` is for Skip-gram
- `epochs` is the number of iterations to train over
- `seed` is the seed for the random number generator
- `workers` is the number of worker threads to train the model
- Returns: the trained model

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/word_embeddings`
- File: `4-fasttext.py`

---
### 5. ELMo

When training an ELMo embedding model, you are training:

1. The internal weights of the BiLSTM
2. The character embedding layer
3. The weights applied to the hidden states

In the text file `5-elmo`, write the letter answer, followed by a newline, that lists the correct statements:

- A. 1, 2, 3
- B. 1, 2
- C. 2, 3
- D. 1, 3
- E. 1
- F. 2
- G. 3
- H. None of the above

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/word_embeddings`
- File: `5-elmo`
