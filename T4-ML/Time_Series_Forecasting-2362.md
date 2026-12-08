# Project 2362: Time Series Forecasting
----

## Resources

**Read or watch**:

* [Time series](https://en.wikipedia.org/wiki/Time_series)
* [Stationary process](https://en.wikipedia.org/wiki/Stationary_process)
* [Forecasting: Principles and Practice: Stationarity and differencing](https://otexts.com/fpp3/stationarity.html)
* [Time Series Forecasting as Supervised Learning](https://machinelearningmastery.com/time-series-forecasting-supervised-learning/)
* [Time series forecasting (TensorFlow tutorial)](https://www.tensorflow.org/tutorials/structured_data/time_series)
* [tf.data: Build TensorFlow input pipelines](https://www.tensorflow.org/guide/data)
* [Better performance with the tf.data API](https://www.tensorflow.org/guide/data_performance)
* [Understanding LSTM Networks](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)

**As references**:

* [tf.data.Dataset](https://www.tensorflow.org/api_docs/python/tf/data/Dataset)
* [tf.keras.layers.LSTM](https://www.tensorflow.org/api_docs/python/tf/keras/layers/LSTM)
* [tf.keras.layers.GRU](https://www.tensorflow.org/api_docs/python/tf/keras/layers/GRU)
* [tf.keras.layers.Bidirectional](https://www.tensorflow.org/api_docs/python/tf/keras/layers/Bidirectional)
* [tf.keras.callbacks.EarlyStopping](https://www.tensorflow.org/api_docs/python/tf/keras/callbacks/EarlyStopping)
* [tf.keras.callbacks.ModelCheckpoint](https://www.tensorflow.org/api_docs/python/tf/keras/callbacks/ModelCheckpoint)
* [tf.keras.callbacks.ReduceLROnPlateau](https://www.tensorflow.org/api_docs/python/tf/keras/callbacks/ReduceLROnPlateau)
* [sklearn.preprocessing.MinMaxScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MinMaxScaler.html)
* [pandas.DataFrame.resample](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.resample.html)
## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What is time series forecasting?
* What is a stationary process?
* What is a sliding window?
* How to preprocess time series data
* How to create a data pipeline in tensorflow for time series data
* How to perform time series forecasting with RNNs in tensorflow
## Requirements

### General

* Allowed editors: `vi`, `vim`, `emacs`
* All your files will be interpreted/compiled on Ubuntu 20.04 LTS using `python3` (version 3.9)
* Your files will be executed with `numpy` (version 1.26.4), `tensorflow` (version 2.15), `pandas` (version 2.2.3), `scikit-learn` (version 1.5.0) and `matplotlib` (version 3.9.4), the versions the project was tested with
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style (version 2.11.1)
* All your modules should have documentation (`python3 -c 'print(__import__("my_module").__doc__)'`)
* All your functions (inside and outside a class) should have documentation (`python3 -c 'print(__import__("my_module").my_function.__doc__)'`)
* The code uses `import numpy as np`, `import pandas as pd`, `import tensorflow as tf`, `from sklearn.preprocessing import MinMaxScaler`, `import matplotlib.pyplot as plt` and the standard library modules `os`, `argparse`, `pickle` and `time`
* All your files must be executable

## Quiz questions

#### Question #0

What is a time series?

 * A set of observations with no particular order

 * A sequence of data points recorded in time order

 * A table of independent samples drawn at random

 * A list of model hyperparameters

#### Question #1

What does it mean for a time series process to be stationary?

 * Its values never change

 * Its statistical properties, such as mean and variance, do not change over time

 * It always trends upward

 * It has no noise

#### Question #2

In this project, the model looks at the past 24 hours of data to predict the close price of the next hour. What is this technique called?

 * Data augmentation

 * The sliding window method

 * Dropout

 * One-hot encoding

#### Question #3

Why should the validation set of a time series be taken from the end of the series instead of sampled at random?

 * Random sampling is slower

 * So the model is evaluated on data that comes after the data it was trained on, without seeing the future during training

 * Because the validation set must be larger than the training set

 * Random sampling is not allowed by `tf.data`

#### Question #4

What does calling `prefetch` on a `tf.data.Dataset` do?

 * It downloads the dataset from the internet

 * It prepares the next batches while the model is still training on the current one

 * It sorts the elements by their labels

 * It removes duplicate elements

#### Question #5

What does `MinMaxScaler` do with its default settings?

 * Scales each feature to the range [0, 1]

 * Scales each feature to zero mean and unit variance

 * Removes outliers from each feature

 * Converts each feature to a percentage change

#### Question #6

Why does mean squared error penalize large forecasting errors more than small ones?

 * It takes the absolute value of each error

 * It squares each error before averaging, so larger errors grow faster than smaller ones

 * It ignores errors below a threshold

 * It divides each error by the actual price

## Tasks
---
### 0. When to Invest

Bitcoin (BTC) price movements draw the attention of traders, investors and technologists alike. Can you use a recurrent neural network to forecast where the price is heading next?

Create a script `forecast_btc.py` that creates, trains, and validates a keras model for the forecasting of BTC:

- Your model should use the past 24 hours of BTC data to predict the value of BTC at the close of the following hour
- The datasets (Coinbase and Bitstamp) are formatted such that every row represents a 60 second time window containing:
  - The start time of the time window in Unix time
  - The open price in USD at the start of the time window
  - The high price in USD within the time window
  - The low price in USD within the time window
  - The close price in USD at the end of the time window
  - The amount of BTC transacted in the time window
  - The amount of USD transacted in the time window
  - The volume-weighted average price in USD for the time window
- Your model should use an RNN architecture of your choosing (the script supports `lstm`, `gru` and `bidirectional`)
- Your model should use mean-squared error (MSE) as its cost function
- You should use a `tf.data.Dataset` to feed data to your model

Because the dataset is raw, you will need to create a script, `preprocess.py`, to preprocess this data. Here are some things to consider:

- Are all of the data points useful?
- Are all of the data features useful?
- Should you rescale the data?
- Is the current time window relevant?
- How should you save this preprocessed data?

`preprocess.py` takes the paths of both raw CSV files and an output directory:

```
--coinbase: Path to Coinbase dataset CSV file (required)
--bitstamp: Path to Bitstamp dataset CSV file (required)
--output: Output directory for preprocessed data (default: "preprocessed_data")
```

It merges both exchanges, drops rows with missing or non-positive prices, aggregates the minute data to hourly candles, builds 24-hour windows of six features (`Open`, `High`, `Low`, `Close`, `Volume_(BTC)`, `Weighted_Price`) with the next hour's close as the target, scales everything with `MinMaxScaler`, splits the windows 80/20 into training and validation sets in time order, and saves them as `.npy` files along with the fitted scaler and feature list.

`forecast_btc.py` takes:

```
--data_dir: Directory with preprocessed data (default: "preprocessed_data")
--model_type: Type of RNN model to use (choices: "lstm" (default), "gru", "bidirectional")
--epochs: Number of training epochs (default: 50)
--batch_size: Batch size for training (default: 32)
--output: Output directory for model and results (default: "model_output")
```

It trains with early stopping, checkpointing of the best model and learning rate reduction on plateau, then reports MSE, RMSE, MAE and MAPE in USD on the validation set and saves loss and prediction plots plus a `metrics.txt` file to the output directory.

The raw CSV files are not part of the repository, so the preprocessing and training runs below are shown without their console output. The shapes and metrics are read from the saved results in the repository.

```
$ python3 preprocess.py --coinbase data/coinbase.csv --bitstamp data/bitstamp.csv --output preprocessed_data
...
$ python3 -c "import numpy as np; [print(n, np.load('preprocessed_data/' + n + '.npy').shape) for n in ('X_train', 'y_train', 'X_val', 'y_val')]"
X_train (55432, 24, 6)
y_train (55432,)
X_val (13858, 24, 6)
y_val (13858,)
$ python3 forecast_btc.py --model_type bidirectional --epochs 100 --batch_size 64 --output BIDIRECTIONAL_100_64
...
$ cat BIDIRECTIONAL_100_64/metrics.txt
Model Type: bidirectional
Training Time: 1380.00 seconds
Mean Squared Error (MSE): 11167.72
Root Mean Squared Error (RMSE): 105.68
Mean Absolute Error (MAE): 61.84
Mean Absolute Percentage Error (MAPE): 0.93%
$
```

Every combination of model type (`lstm`, `gru`, `bidirectional`), epochs (50, 100) and batch size (32, 64, 128) was trained into its own `MODEL_EPOCHS_BATCHSIZE` folder, and `analyze_with_your_real_eyes.py` collects their `metrics.txt` files and compares them:

```
$ python3 analyze_with_your_real_eyes.py
Collected Metrics:
       Model Type  Training Time  ...  Epochs  BatchSize
0   bidirectional        1447.38  ...     100        128
1   bidirectional        1778.35  ...     100         32
2   bidirectional        1380.00  ...     100         64
3   bidirectional         485.29  ...      50        128
4   bidirectional        1051.21  ...      50         32
5   bidirectional        1717.93  ...      50         64
6             gru         477.86  ...     100        128
7             gru         575.54  ...     100         32
8             gru         418.75  ...     100         64
9             gru        1014.29  ...      50        128
10            gru        1100.76  ...      50         32
11            gru         344.55  ...      50         64
12           lstm         409.91  ...     100        128
13           lstm         820.90  ...     100         32
14           lstm         422.94  ...     100         64
15           lstm         312.75  ...      50        128
16           lstm         688.53  ...      50         32
17           lstm         633.15  ...      50         64

[18 rows x 10 columns]

Overall Averages:
Training Time                              837.782778
Mean Squared Error (MSE)                 36074.574444
Root Mean Squared Error (RMSE)             168.965556
Mean Absolute Error (MAE)                  124.722778
Mean Absolute Percentage Error (MAPE)        1.796667
dtype: float64

Averages by Model Type:
               Training Time  ...  Mean Absolute Percentage Error (MAPE)
Model                         ...
BIDIRECTIONAL    1310.026667  ...                               1.058333
GRU               655.291667  ...                               2.183333
LSTM              548.030000  ...                               2.148333

[3 rows x 5 columns]

Configurations Sorted by MSE (lowest to highest):
                   Folder  Mean Squared Error (MSE)  Training Time
2    BIDIRECTIONAL_100_64                  11167.72        1380.00
10              GRU_50_32                  11354.79        1100.76
5     BIDIRECTIONAL_50_64                  11390.00        1717.93
1    BIDIRECTIONAL_100_32                  11496.48        1778.35
4     BIDIRECTIONAL_50_32                  13351.47        1051.21
0   BIDIRECTIONAL_100_128                  13455.56        1447.38
16             LSTM_50_32                  14094.68         688.53
9              GRU_50_128                  15474.52        1014.29
13            LSTM_100_32                  16732.99         820.90
7              GRU_100_32                  17052.47         575.54
17             LSTM_50_64                  24606.13         633.15
12           LSTM_100_128                  28171.28         409.91
8              GRU_100_64                  28950.43         418.75
3    BIDIRECTIONAL_50_128                  31579.48         485.29
14            LSTM_100_64                  44294.40         422.94
11              GRU_50_64                  49537.06         344.55
15            LSTM_50_128                 109734.46         312.75
6             GRU_100_128                 196898.42         477.86
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/time_series`
- File: `forecast_btc.py, preprocess.py, analyze_with_your_real_eyes.py, README.md`

---
### 1. Everyone wants to know

Everyone wants to know how to make money with BTC! Write a blog post explaining your process in completing the task above:

- An introduction to Time Series Forecasting
- An explanation of your preprocessing method and why you chose it
- An explanation of how you set up your `tf.data.Dataset` for your model inputs
- An explanation of the model architecture that you used
- A results section containing the model performance and corresponding graphs
- A conclusion of your experience, your thoughts on forecasting BTC, and a link to your github with the relevant code

Your posted article should include at least one picture, at the top. Publish your blog post on Medium or LinkedIn, and share it at least on LinkedIn.

When done, please add all URLs below (blog post, shared link, etc.)

Please, remember that these blogs must be written in English to further your technical ability in a variety of settings.

The draft of the post, "Bitcoin Price Forecasting with RNNs", is kept in the repository.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `supervised_learning/time_series`
- File: `blog_post.md`
