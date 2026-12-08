# Project: Policy Gradients
----

## Resources

**As references**:

* [Cart Pole (Gymnasium documentation)](https://gymnasium.farama.org/environments/classic_control/cart_pole/)
## Learning Objectives

At the end of this project, you are expected to be able to explain to anyone, **without the help of Google**:

### General

* What is a policy?
* How do you calculate a policy gradient?
* What is the Monte-Carlo policy gradient (REINFORCE)?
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
