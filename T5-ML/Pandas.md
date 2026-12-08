# Project: Pandas
----

## Resources

**Read or watch**:

* [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html)
* [Intro to data structures](https://pandas.pydata.org/docs/user_guide/dsintro.html)
* [IO tools (text, CSV, HDF5, ...)](https://pandas.pydata.org/docs/user_guide/io.html)
* [Indexing and selecting data](https://pandas.pydata.org/docs/user_guide/indexing.html)
* [MultiIndex / advanced indexing](https://pandas.pydata.org/docs/user_guide/advanced.html)
* [Merge, join, concatenate and compare](https://pandas.pydata.org/docs/user_guide/merging.html)
* [Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html)
* [Group by: split-apply-combine](https://pandas.pydata.org/docs/user_guide/groupby.html)
* [Time series / date functionality](https://pandas.pydata.org/docs/user_guide/timeseries.html)
* [Chart visualization](https://pandas.pydata.org/docs/user_guide/visualization.html)

**As references**:

* [pandas documentation](https://pandas.pydata.org/docs/index.html)
* [pandas.DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)
* [pandas.read_csv](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html)
* [pandas.to_datetime](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html)
* [pandas.DataFrame.rename](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.rename.html)
* [pandas.DataFrame.set_index](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.set_index.html)
* [pandas.DataFrame.sort_values](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_values.html)
* [pandas.DataFrame.dropna](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dropna.html)
* [pandas.DataFrame.fillna](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.fillna.html)
* [pandas.concat](https://pandas.pydata.org/docs/reference/api/pandas.concat.html)
* [pandas.DataFrame.swaplevel](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.swaplevel.html)
* [pandas.DataFrame.describe](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html)
* [pandas.DataFrame.resample](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.resample.html)
* [pandas.DataFrame.plot](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.plot.html)
## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What is `pandas`?
* What is a `pd.DataFrame`? How do you create one?
* How to load data from a file
* How to perform indexing on a `pd.DataFrame`
* How to use hierarchical indexing with a `pd.DataFrame`
* How to slice a `pd.DataFrame`
* How to reassign columns
* How to sort a `pd.DataFrame`
* How to use boolean logic with a `pd.DataFrame`
* How to merge/concatenate/join `pd.DataFrame`s
* How to handle missing values in a `pd.DataFrame`
* How to work with timestamps and resample time series data
* How to get statistical information from a `pd.DataFrame`
* How to visualize a `pd.DataFrame`
## Requirements

### General

* Your files will be run with `python3` and use `pandas`, `numpy` and `matplotlib`
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style
* All your modules and functions should have documentation
* All your files must be executable
## Datasets

Most tasks use two files of one-minute Bitcoin price data: `coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv` and `bitstampUSD_1-min_data_2012-01-01_to_2020-04-22.csv`. Each has the columns `Timestamp`, `Open`, `High`, `Low`, `Close`, `Volume_(BTC)`, `Volume_(Currency)` and `Weighted_Price`. They are not included in the repo.

## Quiz questions

#### Question #0

Which pandas function loads a comma-separated file into a `pd.DataFrame`?

 * `pd.load_csv`

 * `pd.read_csv`

 * `pd.DataFrame.from_csv_file`

 * `pd.open`

#### Question #1

Which indexer selects rows and columns by integer position rather than by label?

 * `df.loc`

 * `df.at`

 * `df.iloc`

 * `df.ix`

#### Question #2

A `Timestamp` column holds Unix times counted in seconds. Which call turns it into datetime values?

 * `pd.to_datetime(df['Timestamp'], unit='s')`

 * `pd.to_datetime(df['Timestamp'], unit='D')`

 * `df['Timestamp'].astype(str)`

 * `pd.to_timedelta(df['Timestamp'])`

#### Question #3

Which method fills each missing value with the last valid value above it in the same column?

 * `df.bfill()`

 * `df.dropna()`

 * `df.ffill()`

 * `df.interpolate(method='nearest')`

#### Question #4

What does `pd.concat([df2, df1], keys=['bitstamp', 'coinbase'])` add to the result?

 * A new column named `keys`

 * An outer index level that labels which input each row came from

 * A sort of the rows by the key names

 * Nothing; `keys` is ignored when concatenating rows

#### Question #5

What does `df.T` return?

 * The first row of `df`

 * The transpose of `df`, with rows and columns swapped

 * The data types of each column

 * The total of each column

#### Question #6

By default, which statistics does `df.describe()` report for each numeric column?

 * Only the mean and the median

 * Count, mean, standard deviation, minimum, 25th, 50th and 75th percentiles, and maximum

 * Count, number of unique values, most common value and its frequency

 * Sum, product and variance

#### Question #7

What must a `pd.DataFrame` have (unless `on` or `level` is given) for `df.resample('D')` to work?

 * A datetime-like index

 * A column named `Date`

 * No missing values

 * A `RangeIndex`

## Tasks
---
### 0. From Numpy

Write a function `def from_numpy(array):` that creates a `pd.DataFrame` from a `np.ndarray`:

- `array` is the `np.ndarray` from which you should create the `pd.DataFrame`
- The columns of the `pd.DataFrame` should be labeled in alphabetical order and capitalized. There will not be more than 26 columns.
- Returns: the newly created `pd.DataFrame`

```
$ cat 0-main.py
#!/usr/bin/env python3

import numpy as np
from_numpy = __import__('0-from_numpy').from_numpy

np.random.seed(0)
A = np.random.randn(5, 8)
print(from_numpy(A))
B = np.random.randn(9, 3)
print(from_numpy(B))
$ ./0-main.py
          A         B         C  ...         F         G         H
0  1.764052  0.400157  0.978738  ... -0.977278  0.950088 -0.151357
1 -0.103219  0.410599  0.144044  ...  0.121675  0.443863  0.333674
2  1.494079 -0.205158  0.313068  ...  0.653619  0.864436 -0.742165
3  2.269755 -1.454366  0.045759  ...  1.469359  0.154947  0.378163
4 -0.887786 -1.980796 -0.347912  ...  1.202380 -0.387327 -0.302303

[5 rows x 8 columns]
          A         B         C
0 -1.048553 -1.420018 -1.706270
1  1.950775 -0.509652 -0.438074
2 -1.252795  0.777490 -1.613898
3 -0.212740 -0.895467  0.386902
4 -0.510805 -1.180632 -0.028182
5  0.428332  0.066517  0.302472
6 -0.634322 -0.362741 -0.672460
7 -0.359553 -0.813146 -1.726283
8  0.177426 -0.401781 -1.630198
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `0-from_numpy.py`


---
### 1. From Dictionary

Write a python script that creates a `pd.DataFrame` from a dictionary:

- The first column should be labeled `First` and have the values `0.0`, `0.5`, `1.0`, and `1.5`
- The second column should be labeled `Second` and have the values `one`, `two`, `three`, `four`
- The rows should be labeled `A`, `B`, `C`, and `D`, respectively
- The `pd.DataFrame` should be saved into the variable `df`

```
$ cat 1-main.py
#!/usr/bin/env python3

df = __import__('1-from_dictionary').df

print(df)
$ ./1-main.py
   First Second
A    0.0    one
B    0.5    two
C    1.0  three
D    1.5   four
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `1-from_dictionary.py`


---
### 2. From File

Write a function `def from_file(filename, delimiter):` that loads data from a file as a `pd.DataFrame`:

- `filename` is the file to load from
- `delimiter` is the column separator
- Returns: the loaded `pd.DataFrame`

```
$ cat 2-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file

df1 = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')
print(df1.head())
df2 = from_file('bitstampUSD_1-min_data_2012-01-01_to_2020-04-22.csv', ',')
print(df2.tail())
$ ./2-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `2-from_file.py`


---
### 3. Rename

Write a function `def rename(df):` that takes a `pd.DataFrame` as input:

- `df` is a `pd.DataFrame` containing a column named `Timestamp`
- Rename the column `Timestamp` to `Datetime`
- Convert the timestamp values to datetime values (the timestamps are in seconds)
- Keep only the `Datetime` and `Close` columns
- Returns: the modified `pd.DataFrame`

```
$ cat 3-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file
rename = __import__('3-rename').rename

df = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')

df = rename(df)

print(df.tail())
$ ./3-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `3-rename.py`


---
### 4. To Numpy

Write a function `def array(df):` that takes a `pd.DataFrame` as input:

- `df` is a `pd.DataFrame` containing columns named `High` and `Close`
- Select the last 10 rows of the `High` and `Close` columns
- Convert these selected values into a `numpy.ndarray`
- Returns: the `numpy.ndarray`

```
$ cat 4-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file
array = __import__('4-array').array

df = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')

A = array(df)

print(A)
$ ./4-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `4-array.py`


---
### 5. Slice

Write a function `def slice(df):` that takes a `pd.DataFrame`:

- Extract the columns `High`, `Low`, `Close`, and `Volume_(BTC)`
- Select every 60th row from these columns
- Returns: the sliced `pd.DataFrame`

```
$ cat 5-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file
slice = __import__('5-slice').slice

df = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')

df = slice(df)

print(df.tail())
$ ./5-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `5-slice.py`


---
### 6. Flip it and Switch it

Write a function `def flip_switch(df):` that takes a `pd.DataFrame`:

- Sort the data in reverse chronological order
- Transpose the sorted dataframe
- Returns: the transformed `pd.DataFrame`

```
$ cat 6-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file
flip_switch = __import__('6-flip_switch').flip_switch

df = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')

df = flip_switch(df)

print(df.tail(8))
$ ./6-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `6-flip_switch.py`


---
### 7. Sort

Write a function `def high(df):` that takes a `pd.DataFrame`:

- Sort it by the `High` price in descending order
- Returns: the sorted `pd.DataFrame`

```
$ cat 7-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file
high = __import__('7-high').high

df = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')

df = high(df)

print(df.head())
$ ./7-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `7-high.py`


---
### 8. Prune

Write a function `def prune(df):` that takes a `pd.DataFrame`:

- Remove any entries where `Close` has `NaN` values
- Returns: the modified `pd.DataFrame`

```
$ cat 8-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file
prune = __import__('8-prune').prune

df = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')

df = prune(df)

print(df.head())
$ ./8-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `8-prune.py`


---
### 9. Fill

Write a function `def fill(df):` that takes a `pd.DataFrame`:

- Remove the column `Weighted_Price`
- Missing values in `Close` should be set to the previous row's value
- Missing values in `High`, `Low`, and `Open` should be set to the same row's `Close` value
- Missing values in `Volume_(BTC)` and `Volume_(Currency)` should be set to `0`
- Returns: the modified `pd.DataFrame`

```
$ cat 9-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file
fill = __import__('9-fill').fill

df = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')

df = fill(df)

print(df.head())
print(df.tail())
$ ./9-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `9-fill.py`


---
### 10. Indexing

Write a function `def index(df):` that takes a `pd.DataFrame`:

- Set the `Timestamp` column as the index of the dataframe
- Returns: the modified `pd.DataFrame`

```
$ cat 10-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file
index = __import__('10-index').index

df = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')

df = index(df)

print(df.tail())
$ ./10-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `10-index.py`


---
### 11. Concat

Write a function `def concat(df1, df2):` that takes two `pd.DataFrame` objects:

- `df1` is the first `pd.DataFrame` (coinbase)
- `df2` is the second `pd.DataFrame` (bitstamp)
- Index both dataframes on their `Timestamp` columns, using `index = __import__('10-index').index`
- Include all timestamps from `df2` (bitstamp) up to and including timestamp `1417411920`
- Concatenate the selected rows from `df2` to the top of `df1` (coinbase)
- Add keys to the concatenated data, labeling the rows from `df2` as `bitstamp` and the rows from `df1` as `coinbase`
- Returns: the concatenated `pd.DataFrame`

```
$ cat 11-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file
concat = __import__('11-concat').concat

df1 = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')
df2 = from_file('bitstampUSD_1-min_data_2012-01-01_to_2020-04-22.csv', ',')

df = concat(df1, df2)

print(df)
$ ./11-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `11-concat.py`


---
### 12. Hierarchy

Based on 11-concat.py, write a function `def hierarchy(df1, df2):` that takes two `pd.DataFrame` objects:

- Rearrange the MultiIndex so that `Timestamp` is the first level
- Concatenate the bitstamp and coinbase tables from timestamps `1417411980` to `1417417980`, inclusive
- Add keys to the data, labeling rows from `df2` as `bitstamp` and rows from `df1` as `coinbase`
- Ensure the data is displayed in chronological order
- Returns: the concatenated `pd.DataFrame`

```
$ cat 12-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file
hierarchy = __import__('12-hierarchy').hierarchy

df1 = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')
df2 = from_file('bitstampUSD_1-min_data_2012-01-01_to_2020-04-22.csv', ',')

df = hierarchy(df1, df2)

print(df)
$ ./12-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `12-hierarchy.py`


---
### 13. Analyze

Write a function `def analyze(df):` that takes a `pd.DataFrame`:

- Compute descriptive statistics for all columns except the `Timestamp` column
- Returns: a new `pd.DataFrame` containing these statistics

```
$ cat 13-main.py
#!/usr/bin/env python3

from_file = __import__('2-from_file').from_file
analyze = __import__('13-analyze').analyze

df = from_file('coinbaseUSD_1-min_data_2014-12-01_to_2019-01-09.csv', ',')

stats = analyze(df)

print(stats)
$ ./13-main.py
...
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `13-analyze.py`


---
### 14. Visualize

Write a script that cleans the coinbase data and plots it:

- Remove the column `Weighted_Price`
- Rename the column `Timestamp` to `Date`
- Convert the timestamp values to date values
- Index the data frame on `Date`
- Missing values in `Close` should be set to the previous row value
- Missing values in `High`, `Low`, `Open` should be set to the same row's `Close` value
- Missing values in `Volume_(BTC)` and `Volume_(Currency)` should be set to `0`
- Plot the data from 2017 and beyond at daily intervals and group the values of the same day such that: `High` is the max, `Low` is the min, `Open` and `Close` are the mean, `Volume(BTC)` and `Volume(Currency)` are the sum

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/pandas`
- File: `14-visualize.py`
