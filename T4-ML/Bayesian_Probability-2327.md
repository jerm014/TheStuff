# Project 2327: Bayesian Probability
----

## Resources

**Read or watch**:

* [Bayes theorem, the geometry of changing beliefs](https://www.youtube.com/watch?v=HZGCoVF3YvM)
* [Bayesian probability](https://en.wikipedia.org/wiki/Bayesian_probability)
* [Bayes' theorem](https://en.wikipedia.org/wiki/Bayes%27_theorem)
* [Bayesian inference](https://en.wikipedia.org/wiki/Bayesian_inference)
* [Prior probability](https://en.wikipedia.org/wiki/Prior_probability)
* [Likelihood function](https://en.wikipedia.org/wiki/Likelihood_function)
* [Marginal likelihood](https://en.wikipedia.org/wiki/Marginal_likelihood)
* [Posterior probability](https://en.wikipedia.org/wiki/Posterior_probability)
* [Binomial distribution](https://en.wikipedia.org/wiki/Binomial_distribution)
* [Beta distribution](https://en.wikipedia.org/wiki/Beta_distribution)
* [Conjugate prior](https://en.wikipedia.org/wiki/Conjugate_prior)

**As references**:

* [numpy.linspace](https://numpy.org/doc/stable/reference/generated/numpy.linspace.html)
* [numpy.isclose](https://numpy.org/doc/stable/reference/generated/numpy.isclose.html)
* [math (factorial)](https://docs.python.org/3/library/math.html)
* [scipy.special.betainc](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.betainc.html)
## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What is Bayesian probability?
* What is Bayes' rule and how do you use it?
* What is a prior?
* What is a likelihood?
* What is a marginal probability, and how is it computed from the prior and likelihood?
* What is a posterior?
* Why is the beta distribution a natural prior for a binomial likelihood?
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
* All your files must be executable
* The length of your files will be tested using `wc`

## Quiz questions

#### Question #0

Which expression is Bayes' rule?

 * `P(A | B) = P(B | A) * P(A) / P(B)`

 * `P(A | B) = P(A) * P(B)`

 * `P(A | B) = P(A) + P(B) - P(A ∩ B)`

 * `P(A | B) = P(B | A) / P(A)`

#### Question #1

In Bayesian inference, the prior is:

 * The probability of the data given a hypothesis

 * The belief about a hypothesis before seeing the data

 * The belief about a hypothesis after seeing the data

 * The total probability of the data over all hypotheses

#### Question #2

The posterior is proportional to:

 * The likelihood divided by the prior

 * The likelihood times the prior

 * The marginal times the prior

 * The prior alone

#### Question #3

If `P(A) = 0.5`, `P(B | A) = 0.4` and `P(B) = 0.25`, what is `P(A | B)`?

 * 0.2

 * 0.5

 * 0.625

 * 0.8

#### Question #4

`x` successes are observed in `n` independent trials, each with success probability `p`. What is the likelihood of the data?

 * `p ** x * (1 - p) ** (n - x)`

 * `n! / (x! * (n - x)!) * p ** x * (1 - p) ** (n - x)`

 * `n! / (x! * (n - x)!) * p ** (n - x) * (1 - p) ** x`

 * `x / n`

#### Question #5

Over a discrete set of hypotheses, the marginal probability of the data is:

 * The largest intersection (likelihood times prior) among the hypotheses

 * The sum of the intersections (likelihood times prior) over all hypotheses

 * The product of the priors

 * The likelihood of the most probable hypothesis

#### Question #6

With a uniform prior on `p` and a binomial likelihood with `x` successes in `n` trials, the posterior of `p` is:

 * Normal with mean `x / n`

 * Beta with parameters `x + 1` and `n - x + 1`

 * Uniform on `[0, 1]`

 * Poisson with rate `x`

----
## Tasks
---
### 0. Likelihood

You are conducting a study on a revolutionary cancer drug and are looking to find the probability that a patient who takes this drug will develop severe side effects. During your trials, `n` patients take the drug and `x` patients develop severe side effects. You can assume that `x` follows a binomial distribution.

Write a function `def likelihood(x, n, P):` that calculates the likelihood of obtaining this data given various hypothetical probabilities of developing severe side effects:

- `x` is the number of patients that develop severe side effects
- `n` is the total number of patients observed
- `P` is a 1D `numpy.ndarray` containing the various hypothetical probabilities of developing severe side effects
- If `n` is not a positive integer, raise a `ValueError` with the message `n must be a positive integer`
- If `x` is not an integer that is greater than or equal to `0`, raise a `ValueError` with the message `x must be an integer that is greater than or equal to 0`
- If `x` is greater than `n`, raise a `ValueError` with the message `x cannot be greater than n`
- If `P` is not a 1D `numpy.ndarray`, raise a `TypeError` with the message `P must be a 1D numpy.ndarray`
- If any value in `P` is not in the range `[0, 1]`, raise a `ValueError` with the message `All values in P must be in the range [0, 1]`
- Returns: a 1D `numpy.ndarray` containing the likelihood of obtaining the data, `x` and `n`, for each probability in `P`, respectively

```
$ cat 0-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    import numpy as np
    likelihood = __import__('0-likelihood').likelihood

    P = np.linspace(0, 1, 11) # [0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0]
    print(likelihood(26, 130, P))
$ ./0-main.py
[0.00000000e+00 2.71330957e-04 8.71800070e-02 3.07345706e-03
 5.93701546e-07 1.14387595e-12 1.09257177e-20 6.10151799e-32
 9.54415702e-49 1.00596671e-78 0.00000000e+00]
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/bayesian_prob`
- File: `0-likelihood.py`

---
### 1. Intersection

Based on `0-likelihood.py`, write a function `def intersection(x, n, P, Pr):` that calculates the intersection of obtaining this data with the various hypothetical probabilities:

- `x` is the number of patients that develop severe side effects
- `n` is the total number of patients observed
- `P` is a 1D `numpy.ndarray` containing the various hypothetical probabilities of developing severe side effects
- `Pr` is a 1D `numpy.ndarray` containing the prior beliefs of `P`
- If `n` is not a positive integer, raise a `ValueError` with the message `n must be a positive integer`
- If `x` is not an integer that is greater than or equal to `0`, raise a `ValueError` with the message `x must be an integer that is greater than or equal to 0`
- If `x` is greater than `n`, raise a `ValueError` with the message `x cannot be greater than n`
- If `P` is not a 1D `numpy.ndarray`, raise a `TypeError` with the message `P must be a 1D numpy.ndarray`
- If `Pr` is not a `numpy.ndarray` with the same shape as `P`, raise a `TypeError` with the message `Pr must be a numpy.ndarray with the same shape as P`
- If any value in `P` or `Pr` is not in the range `[0, 1]`, raise a `ValueError` with the message `All values in {P} must be in the range [0, 1]` where `{P}` is the incorrect variable
- If `Pr` does not sum to `1`, raise a `ValueError` with the message `Pr must sum to 1` **Hint: use [numpy.isclose](https://numpy.org/doc/stable/reference/generated/numpy.isclose.html)**
- All exceptions should be raised in the above order
- Returns: a 1D `numpy.ndarray` containing the intersection of obtaining `x` and `n` with each probability in `P`, respectively

```
$ cat 1-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    import numpy as np
    intersection = __import__('1-intersection').intersection

    P = np.linspace(0, 1, 11)
    Pr = np.ones(11) / 11 # this prior assumes that everything is equally as likely
    print(intersection(26, 130, P, Pr))
$ ./1-main.py
[0.00000000e+00 2.46664506e-05 7.92545518e-03 2.79405187e-04
 5.39728678e-08 1.03988723e-13 9.93247059e-22 5.54683454e-33
 8.67650639e-50 9.14515194e-80 0.00000000e+00]
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/bayesian_prob`
- File: `1-intersection.py`

---
### 2. Marginal Probability

Based on `1-intersection.py`, write a function `def marginal(x, n, P, Pr):` that calculates the marginal probability of obtaining the data:

- `x` is the number of patients that develop severe side effects
- `n` is the total number of patients observed
- `P` is a 1D `numpy.ndarray` containing the various hypothetical probabilities of patients developing severe side effects
- `Pr` is a 1D `numpy.ndarray` containing the prior beliefs about `P`
- If `n` is not a positive integer, raise a `ValueError` with the message `n must be a positive integer`
- If `x` is not an integer that is greater than or equal to `0`, raise a `ValueError` with the message `x must be an integer that is greater than or equal to 0`
- If `x` is greater than `n`, raise a `ValueError` with the message `x cannot be greater than n`
- If `P` is not a 1D `numpy.ndarray`, raise a `TypeError` with the message `P must be a 1D numpy.ndarray`
- If `Pr` is not a `numpy.ndarray` with the same shape as `P`, raise a `TypeError` with the message `Pr must be a numpy.ndarray with the same shape as P`
- If any value in `P` or `Pr` is not in the range `[0, 1]`, raise a `ValueError` with the message `All values in {P} must be in the range [0, 1]` where `{P}` is the incorrect variable
- If `Pr` does not sum to `1`, raise a `ValueError` with the message `Pr must sum to 1`
- All exceptions should be raised in the above order
- Returns: the marginal probability of obtaining `x` and `n`

```
$ cat 2-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    import numpy as np
    marginal = __import__('2-marginal').marginal

    P = np.linspace(0, 1, 11)
    Pr = np.ones(11) / 11
    print(marginal(26, 130, P, Pr))
$ ./2-main.py
0.00822958079142658
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/bayesian_prob`
- File: `2-marginal.py`

---
### 3. Posterior

Based on `2-marginal.py`, write a function `def posterior(x, n, P, Pr):` that calculates the posterior probability for the various hypothetical probabilities of developing severe side effects given the data:

- `x` is the number of patients that develop severe side effects
- `n` is the total number of patients observed
- `P` is a 1D `numpy.ndarray` containing the various hypothetical probabilities of developing severe side effects
- `Pr` is a 1D `numpy.ndarray` containing the prior beliefs of `P`
- If `n` is not a positive integer, raise a `ValueError` with the message `n must be a positive integer`
- If `x` is not an integer that is greater than or equal to `0`, raise a `ValueError` with the message `x must be an integer that is greater than or equal to 0`
- If `x` is greater than `n`, raise a `ValueError` with the message `x cannot be greater than n`
- If `P` is not a 1D `numpy.ndarray`, raise a `TypeError` with the message `P must be a 1D numpy.ndarray`
- If `Pr` is not a `numpy.ndarray` with the same shape as `P`, raise a `TypeError` with the message `Pr must be a numpy.ndarray with the same shape as P`
- If any value in `P` or `Pr` is not in the range `[0, 1]`, raise a `ValueError` with the message `All values in {P} must be in the range [0, 1]` where `{P}` is the incorrect variable
- If `Pr` does not sum to `1`, raise a `ValueError` with the message `Pr must sum to 1`
- All exceptions should be raised in the above order
- Returns: the posterior probability of each probability in `P` given `x` and `n`, respectively

```
$ cat 3-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    import numpy as np
    posterior = __import__('3-posterior').posterior

    P = np.linspace(0, 1, 11)
    Pr = np.ones(11) / 11
    print(posterior(26, 130, P, Pr))
$ ./3-main.py
[0.00000000e+00 2.99729127e-03 9.63044824e-01 3.39513268e-02
 6.55839819e-06 1.26359684e-11 1.20692303e-19 6.74011797e-31
 1.05430721e-47 1.11125368e-77 0.00000000e+00]
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/bayesian_prob`
- File: `3-posterior.py`

---
### 4. Continuous Posterior

Based on `3-posterior.py`, write a function `def posterior(x, n, p1, p2):` that calculates the posterior probability that the probability of developing severe side effects falls within a specific range given the data:

- `x` is the number of patients that develop severe side effects
- `n` is the total number of patients observed
- `p1` is the lower bound on the range
- `p2` is the upper bound on the range
- You can assume the prior beliefs of `p` follow a uniform distribution
- If `n` is not a positive integer, raise a `ValueError` with the message `n must be a positive integer`
- If `x` is not an integer that is greater than or equal to `0`, raise a `ValueError` with the message `x must be an integer that is greater than or equal to 0`
- If `x` is greater than `n`, raise a `ValueError` with the message `x cannot be greater than n`
- If `p1` or `p2` are not floats within the range `[0, 1]`, raise a `ValueError` with the message `{p} must be a float in the range [0, 1]` where `{p}` is the corresponding variable
- If `p2` <= `p1`, raise a `ValueError` with the message `p2 must be greater than p1`
- The only import you are allowed to use is `from scipy import special`
- Returns: the posterior probability that `p` is within the range `[p1, p2]` given `x` and `n`

```
$ cat 100-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    posterior = __import__('100-continuous').posterior

    print(posterior(26, 130, 0.17, 0.23))
$ ./100-main.py
0.6098093274896221
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/bayesian_prob`
- File: `100-continuous.py`
