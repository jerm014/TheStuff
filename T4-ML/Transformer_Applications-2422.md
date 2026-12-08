# Project 2422: Transformer Applications
----

## Resources

**Read or watch**:

* [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
* [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
* [Neural machine translation with a Transformer and Keras](https://www.tensorflow.org/text/tutorials/transformer)
* [tf.data: Build TensorFlow input pipelines](https://www.tensorflow.org/guide/data)
* [ted_hrlr_translate (TensorFlow Datasets catalog)](https://www.tensorflow.org/datasets/catalog/ted_hrlr_translate)
* [Training a new tokenizer from an old one (Hugging Face course)](https://huggingface.co/learn/llm-course/chapter6/2)
* [WordPiece tokenization (Hugging Face course)](https://huggingface.co/learn/llm-course/chapter6/6)
* [neuralmind/bert-base-portuguese-cased (BERTimbau Base)](https://huggingface.co/neuralmind/bert-base-portuguese-cased)
* [bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased)

**As references**:

* [tfds.load](https://www.tensorflow.org/datasets/api_docs/python/tfds/load)
* [BERT in transformers (BertTokenizerFast)](https://huggingface.co/docs/transformers/v4.46.0/en/model_doc/bert)
* [tf.data.Dataset](https://www.tensorflow.org/api_docs/python/tf/data/Dataset)
* [tf.py_function](https://www.tensorflow.org/api_docs/python/tf/py_function)
* [tf.linalg.band_part](https://www.tensorflow.org/api_docs/python/tf/linalg/band_part)

## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* How to use Transformers for machine translation
* How to use TensorFlow Datasets
* What is a sub-word tokenizer, and how do you train one on your own data?
* How to build a `tf.data` input pipeline (encode, filter, cache, shuffle, pad, batch and prefetch)
* What are padding masks and look-ahead masks, and why does a Transformer need them?
* How to write a custom train loop for a Transformer

## Requirements

### General

* Allowed editors: `vi`, `vim`, `emacs`
* All your files will be interpreted/compiled on Ubuntu 20.04 LTS using `python3` (version 3.9)
* Your files will be executed with `numpy` (version 1.25.2), `tensorflow` (version 2.15), `tensorflow_datasets` and `transformers`
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style (version 2.11.1)
* All your modules should have documentation (`python3 -c 'print(__import__("my_module").__doc__)'`)
* All your classes should have documentation (`python3 -c 'print(__import__("my_module").MyClass.__doc__)'`)
* All your functions (inside and outside a class) should have documentation (`python3 -c 'print(__import__("my_module").my_function.__doc__)'` and `python3 -c 'print(__import__("my_module").MyClass.my_function.__doc__)'`)
* The dataset files import `import tensorflow_datasets as tfds`, `import transformers` and (from task 2) `import tensorflow as tf`; `4-create_masks.py` imports only `import tensorflow as tf`
* You should not import any module unless it is being used
* All your files must be executable
* The length of your files will be tested using `wc`

## Quiz questions

#### Question #0

What does a look-ahead mask do in the decoder of a Transformer?

 * It hides padding tokens from the encoder

 * It stops each position from attending to positions that come after it

 * It removes the start and end tokens from the target

 * It limits the number of attention heads

#### Question #1

In this project, the padding mask marks which positions?

 * Positions whose token id is 0

 * Positions holding the start token

 * The last position of every sentence

 * Positions whose token id is larger than the vocabulary size

#### Question #2

What does `tf.data.Dataset.padded_batch` do?

 * It drops every example that is shorter than the longest one

 * It groups examples into batches and pads each example to the length of the longest one in its batch

 * It sorts the dataset by sentence length

 * It repeats the dataset for several epochs

#### Question #3

Why is the `encode` method wrapped with `tf.py_function` before it is used with `Dataset.map`?

 * To run the Python tokenizer code eagerly inside a `tf.data` pipeline that otherwise runs as a graph

 * To make the tokenizer run on the GPU

 * To convert the tokens to strings

 * To shuffle the dataset

#### Question #4

What is the main benefit of a sub-word tokenizer such as WordPiece?

 * It gives every word in the language its own token

 * It can represent rare or unseen words by splitting them into smaller known pieces

 * It removes the need for a vocabulary

 * It only works on English text

#### Question #5

In this project's `Dataset`, which token id is used as the start-of-sentence token for a language?

 * 0

 * 1

 * The tokenizer's `vocab_size`

 * The tokenizer's `vocab_size + 1`

#### Question #6

What does calling `prefetch(tf.data.experimental.AUTOTUNE)` at the end of the training pipeline do?

 * It downloads the dataset again before each epoch

 * It prepares the next batches while the model is training on the current one

 * It caches the dataset on disk

 * It filters out long sentences

## Tasks
---
### 0. Dataset

Create the class `Dataset` that loads and preps a dataset for machine translation:

- Class constructor `def __init__(self):`
  - creates the instance attributes:
    - `data_train`, which contains the `ted_hrlr_translate/pt_to_en` `tf.data.Dataset` `train` split, loaded `as_supervised`
    - `data_valid`, which contains the `ted_hrlr_translate/pt_to_en` `tf.data.Dataset` `validation` split, loaded `as_supervised`
    - `tokenizer_pt` is the Portuguese tokenizer created from the training set
    - `tokenizer_en` is the English tokenizer created from the training set
- Create the instance method `def tokenize_dataset(self, data):` that creates sub-word tokenizers for our dataset:
  - `data` is a `tf.data.Dataset` whose examples are formatted as a tuple `(pt, en)`
    - `pt` is the `tf.Tensor` containing the Portuguese sentence
    - `en` is the `tf.Tensor` containing the corresponding English sentence
  - Use a pre-trained tokenizer:
    - use the pretrained model `neuralmind/bert-base-portuguese-cased` for the `portuguese` text
    - use the pretrained model `bert-base-uncased` for the `english` text
  - Train both tokenizers on the dataset sentences
  - Set the maximum vocabulary size to `2**13`
  - Returns: `tokenizer_pt, tokenizer_en`
    - `tokenizer_pt` is the Portuguese tokenizer
    - `tokenizer_en` is the English tokenizer

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/transformer_apps`
- File: `0-dataset.py`

---
### 1. Encode Tokens

Update the class `Dataset`:

- Create the instance method `def encode(self, pt, en):` that encodes a translation into tokens:
  - `pt` is the `tf.Tensor` containing the Portuguese sentence
  - `en` is the `tf.Tensor` containing the corresponding English sentence
  - The tokenized sentences should include the start and end of sentence tokens
  - The start token should be indexed as `vocab_size`
  - The end token should be indexed as `vocab_size + 1`
  - Returns: `pt_tokens, en_tokens`
    - `pt_tokens` is a `np.ndarray` containing the Portuguese tokens
    - `en_tokens` is a `np.ndarray` containing the English tokens

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/transformer_apps`
- File: `1-dataset.py`

---
### 2. TF Encode

Update the class `Dataset`:

- Create the instance method `def tf_encode(self, pt, en):` that acts as a `tensorflow` wrapper for the `encode` instance method
  - Make sure to set the shape of the `pt` and `en` return tensors (`[None]`)
- Update the class constructor `def __init__(self):`
  - update the `data_train` and `data_valid` attributes by tokenizing the examples with `tf_encode`

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/transformer_apps`
- File: `2-dataset.py`

---
### 3. Pipeline

Update the class `Dataset` to set up the data pipeline:

- Update the class constructor `def __init__(self, batch_size, max_len):`
  - `batch_size` is the batch size for training/validation
  - `max_len` is the maximum number of tokens allowed per example sentence
  - update the `data_train` attribute by performing the following actions:
    - filter out all examples that have either sentence with more than `max_len` tokens
    - cache the dataset to increase performance
    - shuffle the entire dataset (the repo uses a buffer of `20000`)
    - split the dataset into padded batches of size `batch_size`
    - prefetch the dataset using `tf.data.experimental.AUTOTUNE` to increase performance
  - update the `data_valid` attribute by performing the following actions:
    - filter out all examples that have either sentence with more than `max_len` tokens
    - split the dataset into padded batches of size `batch_size`

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/transformer_apps`
- File: `3-dataset.py`

---
### 4. Create Masks

Create the function `def create_masks(inputs, target):` that creates all masks for training/validation:

- `inputs` is a `tf.Tensor` of shape `(batch_size, seq_len_in)` that contains the input sentence
- `target` is a `tf.Tensor` of shape `(batch_size, seq_len_out)` that contains the target sentence
- This function should only use `tensorflow` operations in order to properly function in the training step
- Returns: `encoder_mask, combined_mask, decoder_mask`
  - `encoder_mask` is the `tf.Tensor` padding mask of shape `(batch_size, 1, 1, seq_len_in)` to be applied in the encoder
  - `combined_mask` is the `tf.Tensor` of shape `(batch_size, 1, seq_len_out, seq_len_out)` used in the 1st attention block in the decoder to pad and mask future tokens in the input received by the decoder. It takes the maximum between a look-ahead mask and the decoder target padding mask.
  - `decoder_mask` is the `tf.Tensor` padding mask of shape `(batch_size, 1, 1, seq_len_in)` used in the 2nd attention block in the decoder

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/transformer_apps`
- File: `4-create_masks.py`

---
### 5. Train

Build and train a Transformer for Portuguese to English machine translation on the dataset pipeline and masks from the previous tasks. The Transformer network goes in `5-transformer.py` and the training code in `5-train.py`.

In the repo, both files contain only the `#!/usr/bin/env python3` line, so this task was not finished there.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/transformer_apps`
- File: `5-transformer.py, 5-train.py`
