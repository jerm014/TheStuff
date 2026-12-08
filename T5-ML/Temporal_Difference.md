# Project: Temporal Difference
----

## Resources

**Read or watch**:

* [Temporal difference learning](https://en.wikipedia.org/wiki/Temporal_difference_learning)
* [Monte Carlo method](https://en.wikipedia.org/wiki/Monte_Carlo_method)
* [State-action-reward-state-action (SARSA)](https://en.wikipedia.org/wiki/State%E2%80%93action%E2%80%93reward%E2%80%93state%E2%80%93action)
* [Q-learning](https://en.wikipedia.org/wiki/Q-learning)
* [Monte Carlo vs Temporal Difference Learning (Hugging Face Deep RL Course)](https://huggingface.co/learn/deep-rl-course/unit2/mc-vs-td)
* [Part 2: Kinds of RL Algorithms (OpenAI Spinning Up)](https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html)
* [A (Long) Peek into Reinforcement Learning](https://lilianweng.github.io/posts/2018-02-19-rl-overview/)
* [Reinforcement Learning: An Introduction (Sutton & Barto, 2nd edition; chapters 5, 6, 7 and 12 cover Monte Carlo, TD, n-step TD and eligibility traces)](https://incompleteideas.net/book/the-book-2nd.html)

**As references**:

* [Frozen Lake (Gymnasium documentation)](https://gymnasium.farama.org/environments/toy_text/frozen_lake/)
* [Make and register (Gymnasium documentation)](https://gymnasium.farama.org/api/registry/)
* [Env (Gymnasium documentation)](https://gymnasium.farama.org/api/env/)
* [numpy.zeros_like](https://numpy.org/doc/stable/reference/generated/numpy.zeros_like.html)
* [numpy.random.uniform](https://numpy.org/doc/stable/reference/random/generated/numpy.random.uniform.html)
* [numpy.random.randint](https://numpy.org/doc/stable/reference/random/generated/numpy.random.randint.html)
* [numpy.argmax](https://numpy.org/doc/stable/reference/generated/numpy.argmax.html)
* [numpy.exp](https://numpy.org/doc/stable/reference/generated/numpy.exp.html)
## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What is Monte Carlo?
* What is Temporal Difference?
* What is bootstrapping?
* What is n-step temporal difference?
* What is TD(&lambda;)?
* What is an eligibility trace?
* What is SARSA? SARSA(&lambda;)? SARSAMAX?
* What is 'on-policy' vs 'off-policy'?
## Requirements

### General

* Your files will be run with `python3` and use `numpy` and `gymnasium`
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style
* All your modules and functions should have documentation
* All your files must be executable

## Quiz questions

#### Question #0

When does Monte Carlo prediction update the value of a visited state?

 * After the episode ends, using the actual return

 * After every step, using the estimated value of the next state

 * Before the episode starts

 * Only when the agent reaches the goal

#### Question #1

What does bootstrapping mean in temporal difference learning?

 * Sampling the data with replacement

 * Updating an estimate from other estimates

 * Restarting the environment after each episode

 * Initializing the value table at random

#### Question #2

What is the one-step TD error?

 * `delta = r - V(s)`

 * `delta = V(s') - V(s)`

 * `delta = r + gamma * V(s') - V(s)`

 * `delta = gamma * r`

#### Question #3

What does TD(&lambda;) reduce to when &lambda; = 0?

 * One-step TD, TD(0)

 * Monte Carlo

 * SARSA

 * Q-learning

#### Question #4

Where does the name SARSA come from?

 * The tuple (state, action, reward, next state, next action) used in each update

 * State-Action-Reward-Search-Algorithm

 * Stochastic Approximation of Reward with Sampled Actions

 * The name of the algorithm's author

#### Question #5

Which statement about SARSA and Q-learning (SARSAMAX) is correct?

 * SARSA is off-policy and Q-learning is on-policy

 * SARSA is on-policy and Q-learning is off-policy

 * Both are on-policy

 * Both are off-policy

#### Question #6

What is an eligibility trace?

 * A decaying record of recently visited states (or state-action pairs) that spreads each TD error back over them

 * The list of terminal states

 * The replay buffer

 * A schedule for the learning rate

#### Question #7

In accumulating-trace TD(&lambda;), by what factor are all traces multiplied after each step?

 * `alpha`

 * `epsilon`

 * `1 - lambda`

 * `gamma * lambda`

## Tasks
---
### 0. Monte Carlo

Write the function `def monte_carlo(env, V, policy, episodes=5000, max_steps=100, alpha=0.1, gamma=0.99):` that performs the Monte Carlo algorithm:

- `env` is the environment instance
- `V` is a `numpy.ndarray` of shape `(s,)` containing the value estimate
- `policy` is a function that takes in a state and returns the next action to take
- `episodes` is the total number of episodes to train over
- `max_steps` is the maximum number of steps per episode
- `alpha` is the learning rate
- `gamma` is the discount rate
- Play each episode to the end, then walk it backwards to compute the discounted return of each state
- Returns: `V`, the updated value estimate

```
$ cat 0-main.py
#!/usr/bin/env python3

import gymnasium as gym
import numpy as np
import random
monte_carlo = __import__('0-monte_carlo').monte_carlo


def set_seed(env, seed=0):
    env.reset(seed=seed)
    np.random.seed(seed)
    random.seed(seed)

env = gym.make('FrozenLake8x8-v1')
set_seed(env, 0)

LEFT, DOWN, RIGHT, UP = 0, 1, 2, 3

def policy(s):
    p = np.random.uniform()
    if p > 0.5:
        if s % 8 != 7 and env.unwrapped.desc[s // 8, s % 8 + 1] != b'H':
            return RIGHT
        elif s // 8 != 7 and env.unwrapped.desc[s // 8 + 1, s % 8] != b'H':
            return DOWN
        elif s // 8 != 0 and env.unwrapped.desc[s // 8 - 1, s % 8] != b'H':
            return UP
        else:
            return LEFT
    else:
        if s // 8 != 7 and env.unwrapped.desc[s // 8 + 1, s % 8] != b'H':
            return DOWN
        elif s % 8 != 7 and env.unwrapped.desc[s // 8, s % 8 + 1] != b'H':
            return RIGHT
        elif s % 8 != 0 and env.unwrapped.desc[s // 8, s % 8 - 1] != b'H':
            return LEFT
        else:
            return UP

V = np.where(env.unwrapped.desc == b'H', -1, 1).reshape(64).astype('float64')
np.set_printoptions(precision=4)

print(monte_carlo(env, V, policy).reshape((8, 8)))
$ ./0-main.py
[[ 0.4305  0.729   0.6561  0.729   0.729   0.9     0.5905  0.5314]
 [ 0.2542  0.5314  0.5905  0.81    0.6561  0.3874  0.4783  0.3874]
 [ 0.729   0.2824  0.3487 -1.      1.      0.4783  0.4305  0.4305]
 [ 1.      0.4305  0.2288  0.5905  0.9    -1.      0.4783  0.4783]
 [ 1.      0.6561  0.5905 -1.      1.      1.      0.729   0.729 ]
 [ 1.     -1.     -1.      1.      1.      1.     -1.      0.9   ]
 [ 1.     -1.      1.      1.     -1.      1.     -1.      1.    ]
 [ 1.      1.      1.     -1.      1.      1.      1.      1.    ]]
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/temporal_difference`
- File: `0-monte_carlo.py`


---
### 1. TD(&lambda;)

Write the function `def td_lambtha(env, V, policy, lambtha, episodes=5000, max_steps=100, alpha=0.1, gamma=0.99):` that performs the TD(&lambda;) algorithm:

- `env` is the environment instance
- `V` is a `numpy.ndarray` of shape `(s,)` containing the value estimate
- `policy` is a function that takes in a state and returns the next action to take
- `lambtha` is the eligibility trace factor
- `episodes` is the total number of episodes to train over
- `max_steps` is the maximum number of steps per episode
- `alpha` is the learning rate
- `gamma` is the discount rate
- Keep an eligibility trace for every state: bump the trace of the current state, update every state by `alpha * delta * trace`, then decay all traces by `gamma * lambtha`
- Returns: `V`, the updated value estimate

```
$ cat 1-main.py
#!/usr/bin/env python3

import gymnasium as gym
import numpy as np
import random

td_lambtha = __import__('1-td_lambtha').td_lambtha

def set_seed(env, seed=0):
    env.reset(seed=seed)
    np.random.seed(seed)
    random.seed(seed)

env = gym.make('FrozenLake8x8-v1')
set_seed(env, 0)

LEFT, DOWN, RIGHT, UP = 0, 1, 2, 3

def policy(s):
    p = np.random.uniform()
    if p > 0.5:
        if s % 8 != 7 and env.unwrapped.desc[s // 8, s % 8 + 1] != b'H':
            return RIGHT
        elif s // 8 != 7 and env.unwrapped.desc[s // 8 + 1, s % 8] != b'H':
            return DOWN
        elif s // 8 != 0 and env.unwrapped.desc[s // 8 - 1, s % 8] != b'H':
            return UP
        else:
            return LEFT
    else:
        if s // 8 != 7 and env.unwrapped.desc[s // 8 + 1, s % 8] != b'H':
            return DOWN
        elif s % 8 != 7 and env.unwrapped.desc[s // 8, s % 8 + 1] != b'H':
            return RIGHT
        elif s % 8 != 0 and env.unwrapped.desc[s // 8, s % 8 - 1] != b'H':
            return LEFT
        else:
            return UP

V = np.where(env.unwrapped.desc == b'H', -1, 1).reshape(64).astype('float64')
np.set_printoptions(precision=4)

print(td_lambtha(env, V, policy, 0.9).reshape((8, 8)))
$ ./1-main.py
[[-0.8197 -0.8389 -0.8462 -0.8123 -0.764  -0.7915 -0.6869 -0.7692]
 [-0.8647 -0.8895 -0.9099 -0.8847 -0.7526 -0.7783 -0.7098 -0.7406]
 [-0.8833 -0.9191 -0.9517 -1.     -0.7988 -0.7229 -0.4986 -0.6516]
 [-0.8959 -0.9218 -0.9463 -0.9682 -0.9561 -1.     -0.4612 -0.6806]
 [-0.9252 -0.9356 -0.9476 -1.     -0.9247 -0.862  -0.5377 -0.4785]
 [-0.9255 -1.     -1.      0.8029 -0.8679 -0.8339 -1.     -0.222 ]
 [-0.9466 -1.     -0.5755  0.3756 -1.     -0.2279 -1.     -0.1423]
 [-0.9336 -0.9307 -0.8733 -1.      1.      0.6173  0.7587  1.    ]]
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/temporal_difference`
- File: `1-td_lambtha.py`


---
### 2. SARSA(&lambda;)

Write the function `def sarsa_lambtha(env, Q, lambtha, episodes=5000, max_steps=100, alpha=0.1, gamma=0.99, epsilon=1, min_epsilon=0.1, epsilon_decay=0.05):` that performs SARSA(&lambda;):

- `env` is the environment instance
- `Q` is a `numpy.ndarray` of shape `(s,a)` containing the Q table
- `lambtha` is the eligibility trace factor
- `episodes` is the total number of episodes to train over
- `max_steps` is the maximum number of steps per episode
- `alpha` is the learning rate
- `gamma` is the discount rate
- `epsilon` is the initial threshold for epsilon greedy
- `min_epsilon` is the minimum value that `epsilon` should decay to
- `epsilon_decay` is the decay rate for updating `epsilon` between episodes
- Choose each action epsilon-greedily and keep an eligibility trace for every state-action pair
- After each episode, decay `epsilon` exponentially toward `min_epsilon`
- Returns: `Q`, the updated Q table

```
$ cat 2-main.py
#!/usr/bin/env python3

import gymnasium as gym
import numpy as np
import random

sarsa_lambtha = __import__('2-sarsa_lambtha').sarsa_lambtha

def set_seed(env, seed=0):
    env.reset(seed=seed)
    np.random.seed(seed)
    random.seed(seed)

env = gym.make('FrozenLake8x8-v1')
set_seed(env, 0)
Q = np.random.uniform(size=(64, 4))
np.set_printoptions(precision=4)

print(sarsa_lambtha(env, Q, 0.9))
$ ./2-main.py
[[0.5917 0.5997 0.6283 0.5918]
 [0.5893 0.6355 0.5939 0.5845]
 [0.5568 0.572  0.688  0.5585]
 [0.5545 0.5946 0.7661 0.6201]
 [0.6226 0.6195 0.7369 0.614 ]
 [0.6931 0.6793 0.8213 0.6718]
 [0.7971 0.6918 0.6703 0.6686]
 [0.8024 0.6791 0.6563 0.6219]
...
 [0.7169 0.3961 0.5654 0.1833]
 [0.1448 0.4881 0.3556 0.9404]
 [0.7653 0.7487 0.9037 0.0834]]
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/temporal_difference`
- File: `2-sarsa_lambtha.py`
