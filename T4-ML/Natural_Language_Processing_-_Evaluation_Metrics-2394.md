# Project 2394: Natural Language Processing - Evaluation Metrics
----

## Resources

**Read or watch**:

* [Natural language processing](https://en.wikipedia.org/wiki/Natural_language_processing)
* [7 Applications of Deep Learning for Natural Language Processing](https://machinelearningmastery.com/applications-of-deep-learning-for-natural-language-processing/)
* [N-gram](https://en.wikipedia.org/wiki/N-gram)
* [BLEU](https://en.wikipedia.org/wiki/BLEU)
* [Bleu: a Method for Automatic Evaluation of Machine Translation](https://aclanthology.org/P02-1040/)
* [A Gentle Introduction to Calculating the BLEU Score for Text in Python](https://machinelearningmastery.com/calculate-bleu-score-for-text-python/)
* [Evaluate models (Google Cloud Translation, interpreting BLEU scores)](https://cloud.google.com/translate/docs/advanced/automl-evaluate)
* [ROUGE (metric)](https://en.wikipedia.org/wiki/ROUGE_(metric))
* [ROUGE: A Package for Automatic Evaluation of Summaries](https://aclanthology.org/W04-1013/)
* [Perplexity](https://en.wikipedia.org/wiki/Perplexity)

**As references**:

* [nltk.translate.bleu_score module](https://www.nltk.org/api/nltk.translate.bleu_score.html)
* [collections.Counter](https://docs.python.org/3/library/collections.html#collections.Counter)
* [math (Mathematical functions)](https://docs.python.org/3/library/math.html)

## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What are the applications of natural language processing?
* What is a BLEU score?
* What is a ROUGE score?
* What is perplexity?
* When should you use one evaluation metric over another?

## Requirements

### General

* Allowed editors: `vi`, `vim`, `emacs`
* All your files will be interpreted/compiled on Ubuntu 20.04 LTS using `python3` (version 3.9)
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style (version 2.11.1)
* All your modules should have documentation (`python3 -c 'print(__import__("my_module").__doc__)'`)
* All your classes should have documentation (`python3 -c 'print(__import__("my_module").MyClass.__doc__)'`)
* All your functions (inside and outside a class) should have documentation (`python3 -c 'print(__import__("my_module").my_function.__doc__)'` and `python3 -c 'print(__import__("my_module").MyClass.my_function.__doc__)'`)
* The BLEU functions use only the Python standard library (`math` and `collections.Counter`)
* You should not import any module unless it is being used
* All your files must be executable
* The length of your files will be tested using `wc`

## Quiz questions

#### Question #0

The BLEU score of a candidate translation is based on:

 * The recall of reference words found in the candidate

 * The clipped n-gram precision of the candidate against the references, multiplied by a brevity penalty

 * The probability the language model assigns to the candidate

 * The edit distance between the candidate and the longest reference

#### Question #1

ROUGE is most commonly used to evaluate:

 * Automatic summarization

 * Image classification

 * Speech recognition word error rate

 * Language model training loss

#### Question #2

For a language model, a lower perplexity on held-out text means:

 * The model is more uncertain about the text

 * The model assigns higher probability to the text, so it predicts it better

 * The model generates longer sentences

 * The model has more parameters

#### Question #3

In BLEU, when is the brevity penalty less than 1?

 * When the candidate is longer than the closest reference

 * When the candidate is shorter than the closest reference

 * When the candidate contains a word not in any reference

 * When there is more than one reference

#### Question #4

Why does BLEU clip n-gram counts?

 * To limit each candidate n-gram's count to the most times it appears in any single reference, so repeating a correct word is not rewarded

 * To ignore n-grams longer than 4 words

 * To remove punctuation before scoring

 * To keep the score between 0 and 100

#### Question #5

How does the cumulative n-gram BLEU score combine the precisions for 1-grams up to n-grams when they are weighted evenly?

 * Arithmetic mean

 * Geometric mean

 * Maximum

 * Harmonic mean

#### Question #6

Which of these metrics scores a language model from the probabilities it assigns to held-out text, with no comparison of a candidate against reference texts?

 * BLEU

 * ROUGE-1

 * ROUGE-L

 * Perplexity

## Tasks
---
### 0. Unigram BLEU score

Write the function `def uni_bleu(references, sentence):` that calculates the unigram BLEU score for a sentence:

- `references` is a list of reference translations
  - each reference translation is a list of the words in the translation
- `sentence` is a list containing the model proposed sentence
- Each word's count in `sentence` is clipped to the most times it appears in any one reference
- The brevity penalty uses the reference length closest to the length of `sentence`
- Returns: the unigram BLEU score

```
$ cat 0-main.py
#!/usr/bin/env python3

uni_bleu = __import__('0-uni_bleu').uni_bleu

references = [["the", "cat", "is", "on", "the", "mat"], ["there", "is", "a", "cat", "on", "the", "mat"]]
sentence = ["there", "is", "a", "cat", "here"]

print(uni_bleu(references, sentence))
$ ./0-main.py
0.6549846024623855
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/nlp_metrics`
- File: `0-uni_bleu.py`

---
### 1. N-gram BLEU score

Write the function `def ngram_bleu(references, sentence, n):` that calculates the n-gram BLEU score for a sentence:

- `references` is a list of reference translations
  - each reference translation is a list of the words in the translation
- `sentence` is a list containing the model proposed sentence
- `n` is the size of the n-gram to use for evaluation
- Returns: the n-gram BLEU score

```
$ cat 1-main.py
#!/usr/bin/env python3

ngram_bleu = __import__('1-ngram_bleu').ngram_bleu

references = [["the", "cat", "is", "on", "the", "mat"], ["there", "is", "a", "cat", "on", "the", "mat"]]
sentence = ["there", "is", "a", "cat", "here"]

print(ngram_bleu(references, sentence, 2))
$ ./1-main.py
0.6140480648084865
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/nlp_metrics`
- File: `1-ngram_bleu.py`

---
### 2. Cumulative N-gram BLEU score

Write the function `def cumulative_bleu(references, sentence, n):` that calculates the cumulative n-gram BLEU score for a sentence:

- `references` is a list of reference translations
  - each reference translation is a list of the words in the translation
- `sentence` is a list containing the model proposed sentence
- `n` is the size of the largest n-gram to use for evaluation
- All n-gram scores should be weighted evenly
- Returns: the cumulative n-gram BLEU score

```
$ cat 2-main.py
#!/usr/bin/env python3

cumulative_bleu = __import__('2-cumulative_bleu').cumulative_bleu

references = [["the", "cat", "is", "on", "the", "mat"], ["there", "is", "a", "cat", "on", "the", "mat"]]
sentence = ["there", "is", "a", "cat", "here"]

print(cumulative_bleu(references, sentence, 4))
$ ./2-main.py
0.5475182535069453
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/nlp_metrics`
- File: `2-cumulative_bleu.py`
