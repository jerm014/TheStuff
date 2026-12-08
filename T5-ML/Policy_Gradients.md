# Project: Policy Gradients
----

## Resources

**Read or watch**:

* [Policy gradient method](https://en.wikipedia.org/wiki/Policy_gradient_method)
* [Softmax function](https://en.wikipedia.org/wiki/Softmax_function)
* [Part 3: Intro to Policy Optimization (OpenAI Spinning Up)](https://spinningup.openai.com/en/latest/spinningup/rl_intro3.html)
* [Vanilla Policy Gradient (OpenAI Spinning Up)](https://spinningup.openai.com/en/latest/algorithms/vpg.html)
* [Policy Gradient Algorithms (Lil'Log)](https://lilianweng.github.io/posts/2018-04-08-policy-gradient/)
* [Deep Reinforcement Learning: Pong from Pixels (Andrej Karpathy)](https://karpathy.github.io/2016/05/31/rl/)
* [Unit 4 Introduction: Policy Gradient with REINFORCE (Hugging Face Deep RL Course)](https://huggingface.co/learn/deep-rl-course/unit4/introduction)
* [Policy Gradient Methods for Reinforcement Learning with Function Approximation (Sutton et al., NeurIPS 1999)](https://papers.nips.cc/paper/1713-policy-gradient-methods-for-reinforcement-learning-with-function-approximation)
* [Reinforcement Learning: An Introduction (Sutton & Barto, 2nd edition)](https://incompleteideas.net/book/the-book-2nd.html)

**As references**:

* [Cart Pole (Gymnasium documentation)](https://gymnasium.farama.org/environments/classic_control/cart_pole/)
* [Make and register (Gymnasium documentation)](https://gymnasium.farama.org/api/registry/)
* [Env (Gymnasium documentation)](https://gymnasium.farama.org/api/env/)
* [numpy.dot](https://numpy.org/doc/stable/reference/generated/numpy.dot.html)
* [numpy.exp](https://numpy.org/doc/stable/reference/generated/numpy.exp.html)
* [numpy.outer](https://numpy.org/doc/stable/reference/generated/numpy.outer.html)
* [numpy.random.choice](https://numpy.org/doc/stable/reference/random/generated/numpy.random.choice.html)
* [matplotlib.pyplot.plot](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html)
## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What is a policy?
* What is the difference between a value-based and a policy-based method?
* What is the policy gradient theorem?
* What is the log-derivative (likelihood ratio) trick?
* How do you calculate a policy gradient?
* What is the Monte-Carlo policy gradient (REINFORCE)?
* What is a discounted return, and how is it computed over an episode?
* Why does a softmax policy suit a problem with a small, discrete set of actions?
## Requirements

### General

* Your files will be run with `python3` and use `numpy`, `gymnasium` and `matplotlib`
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style
* All your modules and functions should have documentation
* All your files must be executable

## Quiz questions

#### Question #0

What does a policy gradient method optimize directly?

 * A Q-table

 * The parameters of the policy, by gradient ascent on the expected return

 * The replay buffer

 * The discount factor

#### Question #1

Why is REINFORCE called a Monte-Carlo policy gradient method?

 * It uses the full return of a sampled episode instead of a bootstrapped estimate

 * It needs a model of the environment

 * It uses a target network

 * It picks actions uniformly at random

#### Question #2

What does the softmax function output?

 * Unbounded real numbers

 * A one-hot vector

 * Non-negative values that sum to 1

 * Values that are always 0.5

#### Question #3

Why subtract the largest logit before taking `exp` in a softmax?

 * To avoid overflow without changing the resulting probabilities

 * To make the probabilities sum to 2

 * To always pick the greedy action

 * To add exploration

#### Question #4

For a linear softmax policy `pi = softmax(s @ W)`, what is the gradient of `log pi(a | s)` with respect to `W`?

 * `s`

 * `onehot(a)`

 * `pi - s`

 * `outer(s, onehot(a) - pi)`

#### Question #5

What does the log-derivative trick state?

 * `grad p(x) = p(x) * grad log p(x)`

 * `grad p(x) = log grad p(x)`

 * `grad log p(x) = p(x) * grad p(x)`

 * `grad p(x) = 1 / p(x)`

#### Question #6

What is the action space of `CartPole-v1`?

 * `Discrete(2)`

 * `Discrete(4)`

 * `Box(4,)`

 * `Discrete(18)`

## Tasks
---
### 0. Simple Policy function

Write a function `def policy(matrix, weight):` that computes the policy with a weight of a matrix:

- `matrix` is the state (a 1D state is reshaped to one row)
- `weight` is the weight matrix
- The policy is the softmax of `matrix @ weight`, computed in a numerically stable way (subtract the row maximum before `exp`)
- Returns: the action probabilities

```
$ cat 0-main.py
#!/usr/bin/env python3
""" this is 0-main.py """

import numpy as np
policy = __import__('policy_gradient').policy


weight = np.ndarray((4, 2), buffer=np.array([
    [4.17022005e-01, 7.20324493e-01],
    [1.14374817e-04, 3.02332573e-01],
    [1.46755891e-01, 9.23385948e-02],
    [1.86260211e-01, 3.45560727e-01]
    ]))
state = np.ndarray((1, 4), buffer=np.array([
    [-0.04428214,  0.01636746,  0.01196594, -0.03095031]
    ]))

res = policy(state, weight)
print(res)
$ ./0-main.py
[[0.50351642 0.49648358]]
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/policy_gradients`
- File: `policy_gradient.py`


---
### 1. Compute the Monte-Carlo policy gradient

Using the previous function, write a function `def policy_gradient(state, weight):` that computes the Monte-Carlo policy gradient based on a state and a weight matrix:

- `state` is a matrix representing the current observation of the environment
- `weight` is a matrix of random weights
- Sample an action from the policy's probabilities
- The gradient is the outer product of the state with (one-hot of the chosen action minus the probabilities)
- Returns: the action and the gradient (in this order)

```
$ cat 1-main.py
#!/usr/bin/env python3
""" this is 1-main.py """

import gymnasium as gym
import numpy as np
import random
policy_gradient = __import__('policy_gradient').policy_gradient

def set_seed(env, seed=0):
    env.reset(seed=seed)
    np.random.seed(seed)
    random.seed(seed)

env = gym.make('CartPole-v1')
set_seed(env, 0)

weight = np.random.rand(4, 2)
state , _ = env.reset()
print(weight)
print(state)

action, grad = policy_gradient(state, weight)
print(action)
print(grad)

env.close()
$ ./1-main.py
[[0.5488135  0.71518937]
 [0.60276338 0.54488318]
 [0.4236548  0.64589411]
 [0.43758721 0.891773  ]]
[0.03132702 0.04127556 0.01066358 0.02294966]
1
[[-0.01554121  0.01554121]
 [-0.02047664  0.02047664]
 [-0.00529016  0.00529016]
 [-0.01138523  0.01138523]]
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/policy_gradients`
- File: `policy_gradient.py`


---
### 2. Implement the training

Write a function `def train(env, np_episodes, alpha=0.000045, gamma=0.98):` that implements a full training:

- `env` is the initial environment
- `np_episodes` is the number of episodes used for training
- `alpha` is the learning rate
- `gamma` is the discount factor
- You should use `policy_gradient = __import__('policy_gradient').policy_gradient`
- Start from random weights, run each episode to its end, compute the discounted return of every step, then update the weights by `alpha * gradient * return` for each step
- Print the current episode number and the score after each loop, in the format `Episode: {episode} Score: {score}`
- Returns: all values of the score (sum of all rewards during one episode loop)

```
$ cat 2-main.py
#!/usr/bin/env python3
""" this is 2-main.py """

import gymnasium as gym
import matplotlib.pyplot as plt
import numpy as np
import random
train = __import__('train').train

def set_seed(env, seed=0):
    env.reset(seed=seed)
    np.random.seed(seed)
    random.seed(seed)

env = gym.make('CartPole-v1')
set_seed(env, 0)

scores = train(env, 10000)

plt.plot(np.arange(len(scores)), scores)
plt.show()
env.close()
$ ./2-main.py
Episode: 0 Score: ...
Episode: 1 Score: ...
...
$
```

The script ends with a plot of the score of every episode.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/policy_gradients`
- File: `train.py`


---
### 3. Animate iteration

Update the prototype of the `train` function by adding a last optional parameter `show_result` (default: `False`).

When this parameter is `True`, the training should be shown on screen.

```
$ cat 3-main.py
#!/usr/bin/env python3
""" this is 3-main.py """
import gymnasium as gym
import matplotlib.pyplot as plt
import numpy as np
import random
train = __import__('train').train

def set_seed(env, seed=0):
    env.reset(seed=seed)
    np.random.seed(seed)
    random.seed(seed)

env = gym.make('CartPole-v1', render_mode="human")
set_seed(env, 0)

scores = train(env, 10000, 0.000045, 0.98, True)

env.close()
$ ./3-main.py
```

Note: in the repo, `train` accepts `show_result` but does not use it. The main file makes the environment with `render_mode="human"`, so every episode is drawn.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/policy_gradients`
- File: `train.py`
