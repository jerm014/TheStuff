# Project 2322: Multivariate Probability
----

## Resources

**Read or watch**:

* [Joint probability distribution](https://en.wikipedia.org/wiki/Joint_probability_distribution)
* [Marginal distribution](https://en.wikipedia.org/wiki/Marginal_distribution)
* [Covariance](https://en.wikipedia.org/wiki/Covariance)
* [Covariance matrix](https://en.wikipedia.org/wiki/Covariance_matrix)
* [Correlation](https://en.wikipedia.org/wiki/Correlation)
* [Pearson correlation coefficient](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient)
* [Multivariate normal distribution](https://en.wikipedia.org/wiki/Multivariate_normal_distribution)
* [The Multivariate Gaussian Distribution](https://cs229.stanford.edu/section/gaussians.pdf) (Stanford CS229 section notes)

**As references**:

* [numpy.mean](https://numpy.org/doc/stable/reference/generated/numpy.mean.html)
* [numpy.cov](https://numpy.org/doc/stable/reference/generated/numpy.cov.html)
* [numpy.corrcoef](https://numpy.org/doc/stable/reference/generated/numpy.corrcoef.html)
* [numpy.outer](https://numpy.org/doc/stable/reference/generated/numpy.outer.html)
* [numpy.linalg.det](https://numpy.org/doc/stable/reference/generated/numpy.linalg.det.html)
* [numpy.linalg.inv](https://numpy.org/doc/stable/reference/generated/numpy.linalg.inv.html)
* [numpy.random.multivariate_normal](https://numpy.org/doc/stable/reference/random/generated/numpy.random.multivariate_normal.html)
## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What is a joint (multivariate) probability distribution?
* What is a marginal distribution?
* What is covariance?
* What is the correlation coefficient, and how does it relate to covariance?
* What is a covariance matrix? What does its diagonal hold?
* What is a multivariate Gaussian distribution, and what parameters define it?
## Requirements

### General

* Allowed editors: `vi`, `vim`, `emacs`
* All your files will be interpreted/compiled on Ubuntu 20.04 LTS using `python3` (version 3.9)
* Your files will be executed with `numpy` (version 1.25.2)
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style (version 2.11.1)
* All your modules should have documentation (`python3 -c 'print(__import__("my_module").__doc__)'`)
* All your classes should have documentation (`python3 -c 'print(__import__("my_module").MyClass.__doc__)'`)
* All your functions (inside and outside a class) should have documentation (`python3 -c 'print(__import__("my_module").my_function.__doc__)'` and `python3 -c 'print(__import__("my_module").MyClass.my_function.__doc__)'`)
* Unless otherwise noted, you are not allowed to import any module except `import numpy as np`
* You are not allowed to use the function `numpy.cov`
* All your files must be executable
* The length of your files will be tested using `wc`

## Quiz questions

#### Question #0

What do the diagonal entries of a covariance matrix hold?

 * The means of each variable

 * The variances of each variable

 * The correlation coefficients of each variable with itself, which are always 0

 * The standard deviations of each variable

#### Question #1

A covariance matrix is always:

 * Diagonal

 * Symmetric

 * Upper triangular

 * Orthogonal

#### Question #2

Two variables have variances 36 and 100 and a covariance of -30. What is their correlation coefficient?

 * -0.05

 * -0.3

 * -0.5

 * -0.83

#### Question #3

What range can the Pearson correlation coefficient take?

 * 0 to 1

 * -1 to 1

 * 0 to infinity

 * Any real number

#### Question #4

When computing the unbiased sample covariance of `n` data points, the sum of the products of deviations is divided by:

 * `n`

 * `n - 1`

 * `n + 1`

 * `n ** 2`

#### Question #5

A correlation coefficient of 0 between two variables means:

 * The variables are independent

 * There is no linear relationship between the variables

 * One variable is constant

 * The variables have equal variance

#### Question #6

Which parameters fully define a multivariate normal distribution?

 * A mean vector and a covariance matrix

 * A single mean and a single variance

 * A mean vector and a correlation coefficient

 * A median vector and a range

#### Question #7

Given a joint distribution of `X` and `Y`, how do you get the marginal distribution of `X`?

 * Divide the joint distribution by the distribution of `Y`

 * Sum (or integrate) the joint distribution over all values of `Y`

 * Multiply the joint distribution by the distribution of `Y`

 * Take the joint distribution at `Y = 0`

----
## Tasks
---
### 0. Mean and Covariance

Write a function `def mean_cov(X):` that calculates the mean and covariance of a data set:

- `X` is a `numpy.ndarray` of shape `(n, d)` containing the data set:
  - `n` is the number of data points
  - `d` is the number of dimensions in each data point
- If `X` is not a 2D `numpy.ndarray`, raise a `TypeError` with the message `X must be a 2D numpy.ndarray`
- If `n` is less than 2, raise a `ValueError` with the message `X must contain multiple data points`
- Returns: `mean`, `cov`:
  - `mean` is a `numpy.ndarray` of shape `(1, d)` containing the mean of the data set
  - `cov` is a `numpy.ndarray` of shape `(d, d)` containing the covariance matrix of the data set
- You are not allowed to use the function `numpy.cov`

```
$ cat 0-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    import numpy as np
    mean_cov = __import__('0-mean_cov').mean_cov

    np.random.seed(0)
    X = np.random.multivariate_normal([12, 30, 10], [[36, -30, 15], [-30, 100, -20], [15, -20, 25]], 10000)
    mean, cov = mean_cov(X)
    print(mean)
    print(cov)
$ ./0-main.py
[[12.04341828 29.92870885 10.00515808]]
[[ 36.2007391  -29.79405239  15.37992641]
 [-29.79405239  97.77730626 -20.67970134]
 [ 15.37992641 -20.67970134  24.93956823]]
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/multivariate_prob`
- File: `0-mean_cov.py`

---
### 1. Correlation

Write a function `def correlation(C):` that calculates a correlation matrix:

- `C` is a `numpy.ndarray` of shape `(d, d)` containing a covariance matrix
  - `d` is the number of dimensions
- If `C` is not a `numpy.ndarray`, raise a `TypeError` with the message `C must be a numpy.ndarray`
- If `C` does not have shape `(d, d)`, raise a `ValueError` with the message `C must be a 2D square matrix`
- Returns a `numpy.ndarray` of shape `(d, d)` containing the correlation matrix

```
$ cat 1-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    import numpy as np
    correlation = __import__('1-correlation').correlation

    C = np.array([[36, -30, 15], [-30, 100, -20], [15, -20, 25]])
    Co = correlation(C)
    print(C)
    print(Co)
$ ./1-main.py
[[ 36 -30  15]
 [-30 100 -20]
 [ 15 -20  25]]
[[ 1.  -0.5  0.5]
 [-0.5  1.  -0.4]
 [ 0.5 -0.4  1. ]]
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/multivariate_prob`
- File: `1-correlation.py`

---
### 2. Initialize

Create the class `MultiNormal` that represents a Multivariate Normal distribution:

- class constructor `def __init__(self, data):`
  - `data` is a `numpy.ndarray` of shape `(d, n)` containing the data set:
    - `n` is the number of data points
    - `d` is the number of dimensions in each data point
  - If `data` is not a 2D `numpy.ndarray`, raise a `TypeError` with the message `data must be a 2D numpy.ndarray`
  - If `n` is less than 2, raise a `ValueError` with the message `data must contain multiple data points`
- Set the public instance variables:
  - `mean` - a `numpy.ndarray` of shape `(d, 1)` containing the mean of `data`
  - `cov` - a `numpy.ndarray` of shape `(d, d)` containing the covariance matrix `data`
- You are not allowed to use the function `numpy.cov`

```
$ cat 2-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    import numpy as np
    from multinormal import MultiNormal

    np.random.seed(0)
    data = np.random.multivariate_normal([12, 30, 10], [[36, -30, 15], [-30, 100, -20], [15, -20, 25]], 10000).T
    mn = MultiNormal(data)
    print(mn.mean)
    print(mn.cov)
$ ./2-main.py
[[12.04341828]
 [29.92870885]
 [10.00515808]]
[[ 36.2007391  -29.79405239  15.37992641]
 [-29.79405239  97.77730626 -20.67970134]
 [ 15.37992641 -20.67970134  24.93956823]]
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/multivariate_prob`
- File: `multinormal.py`

---
### 3. PDF

Update the class `MultiNormal`:

- public instance method `def pdf(self, x):` that calculates the PDF at a data point:
  - `x` is a `numpy.ndarray` of shape `(d, 1)` containing the data point whose PDF should be calculated
    - `d` is the number of dimensions of the `MultiNormal` instance
  - If `x` is not a `numpy.ndarray`, raise a `TypeError` with the message `x must be a numpy.ndarray`
  - If `x` is not of shape `(d, 1)`, raise a `ValueError` with the message `x must have the shape ({d}, 1)`
  - Returns the value of the PDF
- You are not allowed to use the function `numpy.cov`

```
$ cat 3-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    import numpy as np
    from multinormal import MultiNormal

    np.random.seed(0)
    data = np.random.multivariate_normal([12, 30, 10], [[36, -30, 15], [-30, 100, -20], [15, -20, 25]], 10000).T
    mn = MultiNormal(data)
    x = np.random.multivariate_normal([12, 30, 10], [[36, -30, 15], [-30, 100, -20], [15, -20, 25]], 1).T
    print(x)
    print(mn.pdf(x))
$ ./3-main.py
[[ 8.20311936]
 [32.84231319]
 [ 9.67254478]]
0.00022930236202143827
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/multivariate_prob`
- File: `multinormal.py`
