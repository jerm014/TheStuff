# Project 2299: Hyperparameter Tuning
----

![1](2299_1.jpg)

## Resources

**Read or watch**:

* [Hyperparameter Tuning in Practice](https://www.youtube.com/watch?v=wKkcBPp3F1Y&list=PLkDaE6sCZn6Hn0vK8co82zjQtt3T2Nkqc&index=27)
* [Improving Deep Learning Networks: Week 3 | Hyperparameter Tuning, Batch Optimization, Programming Frameworks](https://manmartgarc.github.io/posts/coursera/deep-learning-specialization/improving-dnn-nets/week3) (course notes: tuning process, random vs grid search, pandas vs caviar)
* [Structuring ML Projects: Week 1 | ML Strategy](https://manmartgarc.github.io/posts/coursera/deep-learning-specialization/structuring-ml-projects/week1) (course notes: orthogonalization, single number evaluation metric, satisficing and optimizing metrics)
* [Gaussian process](https://en.wikipedia.org/wiki/Gaussian_process)
* [Kriging](https://en.wikipedia.org/wiki/Kriging)
* [Machine learning - Introduction to Gaussian processes](https://www.youtube.com/watch?v=4vGiHC35j9s)
* [CPSC540: Gaussian Processes](https://www.cs.ubc.ca/~nando/540-2013/lectures/l6.pdf) (slides)
* [Quick Start to Gaussian Process Regression](https://towardsdatascience.com/quick-start-to-gaussian-process-regression-36d838810319/)
* [Gaussian processes](https://krasserm.github.io/2018/03/19/gaussian-processes/)
* [Machine learning - Bayesian optimization and multi-armed bandits](https://www.youtube.com/watch?v=vz3D36VXefI)
* [Bayesian Optimization](https://krasserm.github.io/2018/03/21/bayesian-optimization/)
* [Bayesian Optimization](https://www.cse.wustl.edu/~garnett/cse515t/spring_2015/files/lecture_notes/12.pdf)
* [A Tutorial on Bayesian Optimization](https://arxiv.org/abs/1807.02811)

**As references**:

* [GPy documentation](https://gpy.readthedocs.io/en/latest/)
  * [GPy.kern.src](https://gpy.readthedocs.io/en/latest/GPy.kern.src.html)
  * [GPy.plotting.gpy_plot](https://gpy.readthedocs.io/en/latest/GPy.plotting.gpy_plot.html)
* [GPyOpt documentation](https://gpyopt.readthedocs.io/en/latest/)
  * [GPyOpt.methods.bayesian_optimization](https://gpyopt.readthedocs.io/en/latest/GPyOpt.methods.html#module-GPyOpt.methods.bayesian_optimization)
  * [GPyOpt.core.task.space](https://gpyopt.readthedocs.io/en/latest/GPyOpt.core.task.html#module-GPyOpt.core.task.space)
* [scipy.stats.norm](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.norm.html)
* [numpy.linalg.inv](https://numpy.org/doc/stable/reference/generated/numpy.linalg.inv.html)
* [sklearn.mixture.GaussianMixture](https://scikit-learn.org/stable/modules/generated/sklearn.mixture.GaussianMixture.html)
## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What is Hyperparameter Tuning?
* What is random search? grid search?
* What is a Gaussian Process?
* What is a mean function?
* What is a Kernel function?
* What is Gaussian Process Regression/Kriging?
* What is Bayesian Optimization?
* What is an Acquisition function?
* What is Expected Improvement?
* What is Knowledge Gradient?
* What is Entropy Search/Predictive Entropy Search?
* What is GPy?
* What is GPyOpt?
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

### Install GPy and GPyOpt

```
pip install --user GPy
pip install --user gpyopt
```

## Quiz questions

#### Question #0

Why is random search often more efficient than grid search for hyperparameter tuning?

 * Random search always finds the global optimum

 * For the same number of trials, random search tries more distinct values of each hyperparameter, so the important ones get explored better

 * Random search needs no validation set

 * Grid search can only tune one hyperparameter at a time

#### Question #1

A Gaussian process is fully specified by which two things?

 * A learning rate and a batch size

 * A mean function and a covariance (kernel) function

 * A prior and a loss function

 * A number of clusters and a tolerance

#### Question #2

The project's RBF kernel is `k(x, x') = sigma_f^2 * exp(-(x - x')^2 / (2 * l^2))`. What happens when you increase the length parameter `l`?

 * Points far apart become more correlated, so the modelled function is smoother

 * The kernel becomes negative

 * Every point becomes uncorrelated with every other point

 * The output variance `sigma_f^2` doubles

#### Question #3

For the noiseless Gaussian process in this project, what is the predicted variance at an input that has already been sampled?

 * Equal to `sigma_f^2`

 * Infinite

 * Zero (up to numerical error)

 * Equal to the length parameter `l`

#### Question #4

How does the Expected Improvement acquisition function pick the next point to sample?

 * It picks the point with the lowest predicted mean only

 * It picks a point at random from the bounds

 * It picks the point where the expected amount of improvement over the best value seen so far is largest

 * It picks the point farthest from all sampled points

#### Question #5

In `BayesianOptimization`, what does the `xsi` parameter control?

 * The number of acquisition samples

 * The balance between exploration and exploitation

 * The kernel length scale

 * Whether to minimize or maximize

#### Question #6

When is Bayesian optimization most worth using?

 * When the objective is cheap to evaluate and has a known gradient

 * When the objective is an expensive black-box function, such as training a model with a given set of hyperparameters

 * Only when there is a single hyperparameter

 * When the search space is a small discrete set that can be listed in full

#### Question #7

In Andrew Ng's framing of evaluation metrics, what is a satisficing metric?

 * The metric you try to make as large as possible

 * A metric that only has to meet an acceptable threshold

 * The training loss

 * A metric averaged over several random seeds

## Tasks
---
### 0. Initialize Gaussian Process

Create the class `GaussianProcess` that represents a noiseless 1D Gaussian process:

- Class constructor: `def __init__(self, X_init, Y_init, l=1, sigma_f=1)`:
  - `X_init` is a `numpy.ndarray` of shape `(t, 1)` representing the inputs already sampled with the black-box function
  - `Y_init` is a `numpy.ndarray` of shape `(t, 1)` representing the outputs of the black-box function for each input in `X_init`
  - `t` is the number of initial samples
  - `l` is the length parameter for the kernel
  - `sigma_f` is the standard deviation given to the output of the black-box function
  - Sets the public instance attributes `X`, `Y`, `l`, and `sigma_f` corresponding to the respective constructor inputs
  - Sets the public instance attribute `K`, representing the current covariance kernel matrix for the Gaussian process
- Public instance method `def kernel(self, X1, X2)`: that calculates the covariance kernel matrix between two matrices:
  - `X1` is a `numpy.ndarray` of shape `(m, 1)`
  - `X2` is a `numpy.ndarray` of shape `(n, 1)`
  - the kernel should use the Radial Basis Function (RBF)
  - Returns: the covariance kernel matrix as a `numpy.ndarray` of shape `(m, n)`

```
root@alexa-ml2-1:~/hyperparameter_opt# cat 0-main.py
#!/usr/bin/env python3

GP = __import__('0-gp').GaussianProcess
import numpy as np


def f(x):
    """our 'black box' function"""
    return np.sin(5*x) + 2*np.sin(-2*x)

if __name__ == '__main__':
    np.random.seed(0)
    X_init = np.random.uniform(-np.pi, 2*np.pi, (2, 1))
    Y_init = f(X_init)

    gp = GP(X_init, Y_init, l=0.6, sigma_f=2)
    print(gp.X is X_init)
    print(gp.Y is Y_init)
    print(gp.l)
    print(gp.sigma_f)
    print(gp.K.shape, gp.K)
    print(np.allclose(gp.kernel(X_init, X_init), gp.K))
root@alexa-ml2-1:~/hyperparameter_opt# ./0-main.py
True
True
0.6
2
(2, 2) [[4.         0.13150595]
 [0.13150595 4.        ]]
True
root@alexa-ml2-1:~/hyperparameter_opt#
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `unsupervised_learning/hyperparameter_tuning`
- File: `0-gp.py`

---
### 1. Gaussian Process Prediction

Based on `0-gp.py`, update the class `GaussianProcess`:

- Public instance method `def predict(self, X_s)`: that predicts the mean and standard deviation of points in a Gaussian process:
  - `X_s` is a `numpy.ndarray` of shape `(s, 1)` containing all of the points whose mean and standard deviation should be calculated
    - `s` is the number of sample points
  - Returns: `mu, sigma`
    - `mu` is a `numpy.ndarray` of shape `(s,)` containing the mean for each point in `X_s`, respectively
    - `sigma` is a `numpy.ndarray` of shape `(s,)` containing the variance for each point in `X_s`, respectively

```
root@alexa-ml2-1:~/hyperparameter_opt# cat 1-main.py
#!/usr/bin/env python3

GP = __import__('1-gp').GaussianProcess
import numpy as np


def f(x):
    """our 'black box' function"""
    return np.sin(5*x) + 2*np.sin(-2*x)

if __name__ == '__main__':
    np.random.seed(0)
    X_init = np.random.uniform(-np.pi, 2*np.pi, (2, 1))
    Y_init = f(X_init)

    gp = GP(X_init, Y_init, l=0.6, sigma_f=2)
    X_s = np.random.uniform(-np.pi, 2*np.pi, (10, 1))
    mu, sig = gp.predict(X_s)
    print(mu.shape, mu)
    print(sig.shape, sig)
root@alexa-ml2-1:~/hyperparameter_opt# ./1-main.py
(10,) [ 0.20148983  0.93469135  0.14512328 -0.99831012  0.21779183 -0.05063668
 -0.00116747  0.03434981 -1.15092063  0.9221554 ]
(10,) [1.90890408 0.01512125 3.91606789 2.42958747 3.81083574 3.99817545
 3.99999903 3.9953012  3.05639472 0.37179608]
root@alexa-ml2-1:~/hyperparameter_opt#
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `unsupervised_learning/hyperparameter_tuning`
- File: `1-gp.py`

---
### 2. Update Gaussian Process

Based on `1-gp.py`, update the class `GaussianProcess`:

- Public instance method `def update(self, X_new, Y_new)`: that updates a Gaussian Process:
  - `X_new` is a `numpy.ndarray` of shape `(1,)` that represents the new sample point
  - `Y_new` is a `numpy.ndarray` of shape `(1,)` that represents the new sample function value
  - Updates the public instance attributes `X`, `Y`, and `K`

```
root@alexa-ml2-1:~/hyperparameter_opt# cat 2-main.py
#!/usr/bin/env python3

GP = __import__('2-gp').GaussianProcess
import numpy as np


def f(x):
    """our 'black box' function"""
    return np.sin(5*x) + 2*np.sin(-2*x)

if __name__ == '__main__':
    np.random.seed(0)
    X_init = np.random.uniform(-np.pi, 2*np.pi, (2, 1))
    Y_init = f(X_init)

    gp = GP(X_init, Y_init, l=0.6, sigma_f=2)
    X_new = np.random.uniform(-np.pi, 2*np.pi, 1)
    print('X_new:', X_new)
    Y_new = f(X_new)
    print('Y_new:', Y_new)
    gp.update(X_new, Y_new)
    print(gp.X.shape, gp.X)
    print(gp.Y.shape, gp.Y)
    print(gp.K.shape, gp.K)
root@alexa-ml2-1:~/hyperparameter_opt# ./2-main.py
X_new: [2.53931833]
Y_new: [1.99720866]
(3, 1) [[2.03085276]
 [3.59890832]
 [2.53931833]]
(3, 1) [[ 0.92485357]
 [-2.33925576]
 [ 1.99720866]]
(3, 3) [[4.         0.13150595 2.79327536]
 [0.13150595 4.         0.84109203]
 [2.79327536 0.84109203 4.        ]]
root@alexa-ml2-1:~/hyperparameter_opt#
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `unsupervised_learning/hyperparameter_tuning`
- File: `2-gp.py`

---
### 3. Initialize Bayesian Optimization

Create the class `BayesianOptimization` that performs Bayesian optimization on a noiseless 1D Gaussian process:

- Class constructor `def __init__(self, f, X_init, Y_init, bounds, ac_samples, l=1, sigma_f=1, xsi=0.01, minimize=True)`:
  - `f` is the black-box function to be optimized
  - `X_init` is a `numpy.ndarray` of shape `(t, 1)` representing the inputs already sampled with the black-box function
  - `Y_init` is a `numpy.ndarray` of shape `(t, 1)` representing the outputs of the black-box function for each input in `X_init`
  - `t` is the number of initial samples
  - `bounds` is a tuple of `(min, max)` representing the bounds of the space in which to look for the optimal point
  - `ac_samples` is the number of samples that should be analyzed during acquisition
  - `l` is the length parameter for the kernel
  - `sigma_f` is the standard deviation given to the output of the black-box function
  - `xsi` is the exploration-exploitation factor for acquisition
  - `minimize` is a `bool` determining whether optimization should be performed for minimization (`True`) or maximization (`False`)
  - Sets the following public instance attributes:
    - `f`: the black-box function
    - `gp`: an instance of the class `GaussianProcess`
    - `X_s`: a `numpy.ndarray` of shape `(ac_samples, 1)` containing all acquisition sample points, evenly spaced between `min` and `max`
    - `xsi`: the exploration-exploitation factor
    - `minimize`: a `bool` for minimization versus maximization
- You may use `GP = __import__('2-gp').GaussianProcess`

```
root@alexa-ml2-1:~/hyperparameter_opt# cat 3-main.py
#!/usr/bin/env python3

GP = __import__('2-gp').GaussianProcess
BO = __import__('3-bayes_opt').BayesianOptimization
import matplotlib.pyplot as plt
import numpy as np


def f(x):
    """our 'black box' function"""
    return np.sin(5*x) + 2*np.sin(-2*x)

if __name__ == '__main__':
    np.random.seed(0)
    X_init = np.random.uniform(-np.pi, 2*np.pi, (2, 1))
    Y_init = f(X_init)

    bo = BO(f, X_init, Y_init, (-np.pi, 2*np.pi), 50, l=2, sigma_f=3, xsi=0.05)
    print(bo.f is f)
    print(type(bo.gp) is GP)
    print(bo.gp.X is X_init)
    print(bo.gp.Y is Y_init)
    print(bo.gp.l)
    print(bo.gp.sigma_f)
    print(bo.X_s.shape, bo.X_s)
    print(bo.xsi)
    print(bo.minimize)
root@alexa-ml2-1:~/hyperparameter_opt# ./3-main.py
True
True
True
True
2
3
(50, 1) [[-3.14159265]
 [-2.94925025]
 [-2.75690784]
 [-2.56456543]
 [-2.37222302]
 [-2.17988062]
 [-1.98753821]
 [-1.7951958 ]
 [-1.60285339]
 [-1.41051099]
 [-1.21816858]
 [-1.02582617]
 [-0.83348377]
 [-0.64114136]
 [-0.44879895]
 [-0.25645654]
 [-0.06411414]
 [ 0.12822827]
 [ 0.32057068]
 [ 0.51291309]
 [ 0.70525549]
 [ 0.8975979 ]
 [ 1.08994031]
 [ 1.28228272]
 [ 1.47462512]
 [ 1.66696753]
 [ 1.85930994]
 [ 2.05165235]
 [ 2.24399475]
 [ 2.43633716]
 [ 2.62867957]
 [ 2.82102197]
 [ 3.01336438]
 [ 3.20570679]
 [ 3.3980492 ]
 [ 3.5903916 ]
 [ 3.78273401]
 [ 3.97507642]
 [ 4.16741883]
 [ 4.35976123]
 [ 4.55210364]
 [ 4.74444605]
 [ 4.93678846]
 [ 5.12913086]
 [ 5.32147327]
 [ 5.51381568]
 [ 5.70615809]
 [ 5.89850049]
 [ 6.0908429 ]
 [ 6.28318531]]
0.05
True
root@alexa-ml2-1:~/hyperparameter_opt#
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `unsupervised_learning/hyperparameter_tuning`
- File: `3-bayes_opt.py`

---
### 4. Bayesian Optimization - Acquisition

Based on `3-bayes_opt.py`, update the class `BayesianOptimization`:

- Public instance method `def acquisition(self)`: that calculates the next best sample location:
  - Uses the Expected Improvement acquisition function
  - Returns: `X_next, EI`
    - `X_next` is a `numpy.ndarray` of shape `(1,)` representing the next best sample point
    - `EI` is a `numpy.ndarray` of shape `(ac_samples,)` containing the expected improvement of each potential sample
- You may use `from scipy.stats import norm`

```
root@alexa-ml2-1:~/hyperparameter_opt# cat 4-main.py
#!/usr/bin/env python3

BO = __import__('4-bayes_opt').BayesianOptimization
import matplotlib.pyplot as plt
import numpy as np


def f(x):
    """our 'black box' function"""
    return np.sin(5*x) + 2*np.sin(-2*x)

if __name__ == '__main__':
    np.random.seed(0)
    X_init = np.random.uniform(-np.pi, 2*np.pi, (2, 1))
    Y_init = f(X_init)

    bo = BO(f, X_init, Y_init, (-np.pi, 2*np.pi), 50, l=0.6, sigma_f=2, xsi=0.05)
    X_next, EI = bo.acquisition()

    print(EI)
    print(X_next)

    plt.scatter(X_init.reshape(-1), Y_init.reshape(-1), color='g')
    plt.plot(bo.X_s.reshape(-1), EI.reshape(-1), color='r')
    plt.axvline(x=X_next)
    plt.show()
root@alexa-ml2-1:~/hyperparameter_opt# ./4-main.py
[6.77642382e-01 6.77642382e-01 6.77642382e-01 6.77642382e-01
 6.77642382e-01 6.77642382e-01 6.77642382e-01 6.77642382e-01
 6.77642379e-01 6.77642362e-01 6.77642264e-01 6.77641744e-01
 6.77639277e-01 6.77628755e-01 6.77588381e-01 6.77448973e-01
 6.77014261e-01 6.75778547e-01 6.72513223e-01 6.64262238e-01
 6.43934968e-01 5.95940851e-01 4.93763541e-01 3.15415142e-01
 1.01026267e-01 1.73225936e-03 4.29042673e-28 0.00000000e+00
 4.54945116e-13 1.14549081e-02 1.74765619e-01 3.78063126e-01
 4.19729153e-01 2.79303426e-01 7.84942221e-02 0.00000000e+00
 8.33323492e-02 3.25320033e-01 5.70580150e-01 7.20239593e-01
 7.65975535e-01 7.52693111e-01 7.24099594e-01 7.01220863e-01
 6.87941196e-01 6.81608621e-01 6.79006118e-01 6.78063616e-01
 6.77759591e-01 6.77671794e-01]
[4.55210364]
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `unsupervised_learning/hyperparameter_tuning`
- File: `4-bayes_opt.py`

---
### 5. Bayesian Optimization

Based on `4-bayes_opt.py`, update the class `BayesianOptimization`:

- Public instance method `def optimize(self, iterations=100)`: that optimizes the black-box function:
  - `iterations` is the maximum number of iterations to perform
  - If the next proposed point is one that has already been sampled, optimization should be stopped early
  - Returns: `X_opt, Y_opt`
    - `X_opt` is a `numpy.ndarray` of shape `(1,)` representing the optimal point
    - `Y_opt` is a `numpy.ndarray` of shape `(1,)` representing the optimal function value

```
root@alexa-ml2-1:~/hyperparameter_opt# cat 5-main.py
#!/usr/bin/env python3

BO = __import__('5-bayes_opt').BayesianOptimization
import matplotlib.pyplot as plt
import numpy as np


def f(x):
    """our 'black box' function"""
    return np.sin(5*x) + 2*np.sin(-2*x)

if __name__ == '__main__':
    np.random.seed(0)
    X_init = np.random.uniform(-np.pi, 2*np.pi, (2, 1))
    Y_init = f(X_init)

    bo = BO(f, X_init, Y_init, (-np.pi, 2*np.pi), 50, l=0.6, sigma_f=2)
    X_opt, Y_opt = bo.optimize(50)
    print('Optimal X:', X_opt)
    print('Optimal Y:', Y_opt)
    print('All sample inputs:', bo.gp.X)
root@alexa-ml2-1:~/hyperparameter_opt# ./5-main.py
Optimal X: [0.8975979]
Optimal Y: [-2.92478374]
All sample inputs: [[ 2.03085276]
 [ 3.59890832]
 [ 4.55210364]
 [ 5.89850049]
 [-3.14159265]
 [-0.83348377]
 [ 0.70525549]
 [-2.17988062]
 [ 3.01336438]
 [ 3.97507642]
 [ 1.28228272]
 [ 5.12913086]
 [ 0.12822827]
 [ 6.28318531]
 [-1.60285339]
 [-2.75690784]
 [-2.56456543]
 [ 0.8975979 ]
 [ 2.43633716]
 [-0.44879895]]
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `unsupervised_learning/hyperparameter_tuning`
- File: `5-bayes_opt.py`

---
### 6. Bayesian Optimization with GPyOpt

Write a python script that optimizes a machine learning model of your choice using GPyOpt:

- Your script should optimize at least 5 different hyperparameters. E.g. learning rate, number of units in a layer, dropout rate, L2 regularization weight, batch size
- Your model should be optimized on a single satisficing metric
- Your model should save a checkpoint of its best iteration during each training session
  - The filename of the checkpoint should specify the values of the hyperparameters being tuned
- Your model should perform early stopping
- Bayesian optimization should run for a maximum of 30 iterations
- Once optimization has been performed, your script should plot the convergence
- Your script should save a report of the optimization to the file `'bayes_opt.txt'`
- There are no restrictions on imports

Once you have finished your script, write a blog post describing your approach to this task. Your blog post should include:

- A description of what a Gaussian Process is
- A description of Bayesian Optimization
- The particular model that you chose to optimize
- The reasons you chose to focus on your specific hyperparameters
- The reason you chose your satisficing matric
- Your reasoning behind any other approach choices
- Any conclusions you made from performing this optimization
- Final thoughts

Your posts should have examples and at least one picture, at the top. Publish your blog post on Medium or LinkedIn, and share it at least on LinkedIn.

```
$ ./6-bayes_opt.py
...
$ cat bayes_opt.txt
Bayesian Optimization Report
==========================

Best score: -0.8581893912940759
Best parameters:
n_components: 3.0
covariance_type: 2.0
tol: 0.005424129459889577
reg_covar: 1.85577580431251e-05
max_iter: 110.0
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `unsupervised_learning/hyperparameter_tuning`
- File: `6-bayes_opt.py`

