# Project 2361: QA Bot
----

## Resources

**Read or watch**:

* [Question answering](https://en.wikipedia.org/wiki/Question_answering)
* [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://arxiv.org/abs/1810.04805)
* [The Illustrated BERT, ELMo, and co. (How NLP Cracked Transfer Learning)](https://jalammar.github.io/illustrated-bert/)
* [SQuAD: 100,000+ Questions for Machine Comprehension of Text](https://arxiv.org/abs/1606.05250)
* [The Stanford Question Answering Dataset (SQuAD explorer)](https://rajpurkar.github.io/SQuAD-explorer/)
* [Semantic search](https://en.wikipedia.org/wiki/Semantic_search)
* [Cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity)
* [Universal Sentence Encoder](https://arxiv.org/abs/1803.11175)

**As references**:

* [hub.load](https://www.tensorflow.org/hub/api_docs/python/hub/load)
* [Universal Sentence Encoder (Kaggle Models)](https://www.kaggle.com/models/google/universal-sentence-encoder)
* [bert-large-uncased-whole-word-masking-finetuned-squad](https://huggingface.co/google-bert/bert-large-uncased-whole-word-masking-finetuned-squad)
* [BERT in transformers (BertTokenizer)](https://huggingface.co/docs/transformers/v4.46.0/en/model_doc/bert)
* [numpy.linalg.norm](https://numpy.org/doc/stable/reference/generated/numpy.linalg.norm.html)

## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What is question answering?
* What is semantic search?
* What is BERT?
* How to develop a question answering chatbot
* How to use the `transformers` library
* How to use the `tensorflow-hub` library

## Requirements

### General

* Allowed editors: `vi`, `vim`, `emacs`
* All your files will be interpreted/compiled on Ubuntu 20.04 LTS using `python3` (version 3.9)
* Your files will be executed with `numpy` (version 1.25.2), `tensorflow` (version 2.15), `tensorflow-hub` and `transformers`
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style (version 2.11.1)
* All your modules should have documentation (`python3 -c 'print(__import__("my_module").__doc__)'`)
* All your classes should have documentation (`python3 -c 'print(__import__("my_module").MyClass.__doc__)'`)
* All your functions (inside and outside a class) should have documentation (`python3 -c 'print(__import__("my_module").my_function.__doc__)'` and `python3 -c 'print(__import__("my_module").MyClass.my_function.__doc__)'`)
* You should not import any module unless it is being used
* All your files must be executable
* The length of your files will be tested using `wc`
* The mains read reference documents from the `ZendeskArticles` folder (for example `ZendeskArticles/PeerLearningDays.md`)

## Quiz questions

#### Question #0

What does BERT stand for?

 * Bidirectional Encoder Representations from Transformers

 * Binary Embedding Retrieval Technique

 * Bidirectional Embedding Recurrent Transformer

 * Batch Encoded Recurrent Tokens

#### Question #1

An extractive question answering model fine-tuned on SQuAD answers a question by:

 * Generating new text word by word

 * Predicting a start position and an end position, and returning the span of the reference text between them

 * Returning the whole reference document

 * Classifying the question into one of a fixed list of answers

#### Question #2

How does semantic search differ from keyword search?

 * It only matches documents that contain the exact query words

 * It ranks documents by how close their meaning is to the query, usually by comparing embeddings

 * It sorts documents alphabetically

 * It needs the documents to be labeled by hand

#### Question #3

What is the cosine similarity of two non-zero vectors that point in the same direction?

 * -1

 * 0

 * 0.5

 * 1

#### Question #4

When a question and a reference text are packed into one BERT input, what tells the model which tokens belong to the question and which to the reference?

 * The attention mask

 * The token type (segment) ids

 * The position of the `[MASK]` token

 * The vocabulary size

#### Question #5

What is the maximum input length, in tokens, of the original BERT models?

 * 128

 * 256

 * 512

 * 4096

#### Question #6

What does the Universal Sentence Encoder return for a piece of text?

 * One fixed-length embedding vector, whatever the length of the text

 * One vector per character

 * A probability for each word in the vocabulary

 * The start and end positions of an answer

## Tasks
---
### 0. Question Answering

Write a function `def question_answer(question, reference):` that finds a snippet of text within a reference document to answer a question:

- `question` is a string containing the question to answer
- `reference` is a string containing the reference document from which to find the answer
- Returns: a string containing the answer
- If no answer is found, return `None`
- Your function should use the `bert-uncased-tf2-qa` model from the `tensorflow-hub` library (the code loads `https://tfhub.dev/see--/bert-uncased-tf2-qa/1`)
- Your function should use the pre-trained `BertTokenizer`, `bert-large-uncased-whole-word-masking-finetuned-squad`, from the `transformers` library
- In the repo, the question and reference are encoded together with a maximum length of 512 tokens (only the reference is truncated), and the answer span must start and end inside the reference, with the end at or after the start and at most 30 tokens long

The module docstring in the repo gives the expected answer for this main as `on - site days from 9 : 00 am to 3 : 00 pm`.

```
$ cat 0-main.py
#!/usr/bin/env python3

question_answer = __import__('0-qa').question_answer

with open('ZendeskArticles/PeerLearningDays.md') as f:
    reference = f.read()

print(question_answer('When are PLDs?', reference))
$ ./0-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/qa_bot`
- File: `0-qa.py`

---
### 1. Create the loop

Create a script that takes in input from the user with the prompt `Q:` and prints `A:` as a response. If the user inputs `exit`, `quit`, `goodbye`, or `bye`, case insensitive, print `A: Goodbye` and exit.

In the repo, `1-loop.py` also takes one or more reference files as command line arguments, joins them, and answers each question with `question_answer` from task 0, printing `A: Sorry, I do not know.` when no answer is found. End of input or `Ctrl-C` is treated as `exit`.

```
$ ./1-loop.py ZendeskArticles/PeerLearningDays.md
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/qa_bot`
- File: `1-loop.py`

---
### 2. Answer Questions

Based on the previous tasks, write a function `def answer_loop(reference):` that answers questions from a reference text:

- `reference` is the reference text
- If the answer cannot be found in the reference text, respond with `Sorry, I do not know.`
- The loop prompts with `Q:`, prints answers with `A:`, and ends with `A: Goodbye` on `exit`, `quit`, `goodbye`, or `bye`, case insensitive

```
$ cat 2-main.py
#!/usr/bin/env python3

answer_loop = __import__('2-qa').answer_loop

with open('ZendeskArticles/PeerLearningDays.md') as f:
    reference = f.read()

answer_loop(reference)
$ ./2-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/qa_bot`
- File: `2-qa.py`

---
### 3. Semantic Search

Write a function `def semantic_search(corpus_path, sentence):` that performs semantic search on a corpus of documents:

- `corpus_path` is the path to the corpus of reference documents on which to perform semantic search
- `sentence` is the sentence from which to perform semantic search
- Returns: the reference text of the document most similar to `sentence`
- In the repo, the sentence and every file in `corpus_path` are embedded with the Universal Sentence Encoder from TensorFlow Hub (`https://tfhub.dev/google/universal-sentence-encoder-large/5`), and the document with the highest cosine similarity to the sentence is returned; `None` is returned when the folder holds no readable files

```
$ cat 3-main.py
#!/usr/bin/env python3

semantic_search = __import__('3-semantic_search').semantic_search

print(semantic_search('ZendeskArticles', 'When are PLDs?'))
$ ./3-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/qa_bot`
- File: `3-semantic_search.py`

---
### 4. Multi-reference Question Answering

Based on the previous tasks, write a function `def question_answer(corpus_path):` that answers questions from multiple reference texts:

- `corpus_path` is the path to the corpus of reference documents
- For each question, the most relevant document is picked with `semantic_search` from task 3, and the answer is extracted from it with `question_answer` from task 0
- If the answer cannot be found, respond with `Sorry, I do not know.`
- The loop prompts with `Q:`, prints answers with `A:`, and ends with `A: Goodbye` on `exit`, `quit`, `goodbye`, or `bye`, case insensitive

```
$ cat 4-main.py
#!/usr/bin/env python3

question_answer = __import__('4-qa').question_answer

question_answer('ZendeskArticles')
$ ./4-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/qa_bot`
- File: `4-qa.py`
