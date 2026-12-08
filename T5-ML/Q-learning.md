# Project: Q-learning
----

## Resources

**As references**:

* [Frozen Lake (Gymnasium documentation)](https://gymnasium.farama.org/environments/toy_text/frozen_lake/)
## Learning Objectives

At the end of this project, you are expected to be able to explain to anyone, **without the help of Google**:

### General

* What is a Markov Decision Process?
* What is an environment?
* What is an agent?
* What is a state?
* What is a policy function?
* What is a value function? a state-value function? an action-value function?
* What is a discount factor?
* What is the Bellman equation?
* What is epsilon greedy?
* What is Q-learning?
## Requirements

### General

* Your files will be run with `python3` and use `numpy` and `gymnasium`
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style
* All your modules and functions should have documentation
* All your files must be executable

## Tasks
---
### 0. Load the Environment

Write a function `def load_frozen_lake(desc=None, map_name=None, is_slippery=False):` that loads the pre-made `FrozenLakeEnv` environment from `gymnasium`:

- `desc` is either `None` or a list of lists containing a custom description of the map to load for the environment
- `map_name` is either `None` or a string containing the pre-made map to load
- Note: If both `desc` and `map_name` are `None`, the environment will load a randomly generated 8x8 map
- `is_slippery` is a boolean to determine if the ice is slippery
- The environment is made with `render_mode="ansi"` so that later tasks can render the board as text
- Returns: the environment

```
$ cat 0-main.py
#!/usr/bin/env python3

load_frozen_lake = __import__('0-load_env').load_frozen_lake

env = load_frozen_lake()
print(env.unwrapped.desc)
print(len(env.unwrapped.P[0][0]))
print(env.unwrapped.P[0][0])

env = load_frozen_lake(is_slippery=True)
print(env.unwrapped.desc)
print(len(env.unwrapped.P[0][0]))
print(env.unwrapped.P[0][0])

desc = [['S', 'F', 'F'], ['F', 'H', 'H'], ['F', 'F', 'G']]
env = load_frozen_lake(desc=desc)
print(env.unwrapped.desc)

env = load_frozen_lake(map_name='4x4')
print(env.unwrapped.desc)
$ ./0-main.py
[[b'S' b'F' b'F' b'H' b'F' b'F' b'F' b'F']
 [b'F' b'F' b'F' b'F' b'F' b'F' b'F' b'F']
 [b'F' b'F' b'F' b'F' b'F' b'F' b'F' b'F']
 [b'F' b'F' b'F' b'F' b'F' b'F' b'F' b'F']
 [b'F' b'F' b'F' b'F' b'F' b'H' b'F' b'F']
 [b'F' b'F' b'F' b'F' b'H' b'F' b'F' b'F']
 [b'F' b'F' b'F' b'F' b'F' b'F' b'H' b'F']
 [b'H' b'H' b'F' b'F' b'H' b'H' b'H' b'G']]
1
[(1.0, 0, 0, False)]
[[b'S' b'F' b'F' b'F' b'F' b'F' b'F' b'F']
 [b'F' b'H' b'H' b'F' b'H' b'H' b'F' b'F']
 [b'F' b'F' b'H' b'F' b'F' b'H' b'H' b'F']
 [b'F' b'F' b'F' b'F' b'F' b'F' b'F' b'F']
 [b'F' b'F' b'F' b'F' b'F' b'F' b'F' b'F']
 [b'F' b'F' b'F' b'F' b'F' b'H' b'F' b'F']
 [b'F' b'F' b'F' b'F' b'F' b'F' b'H' b'H']
 [b'F' b'F' b'F' b'F' b'H' b'F' b'F' b'G']]
3
[(0.33333333333333337, 0, 0, False), (0.3333333333333333, 0, 0, False), (0.33333333333333337, 8, 0, False)]
[[b'S' b'F' b'F']
 [b'F' b'H' b'H']
 [b'F' b'F' b'G']]
[[b'S' b'F' b'F' b'F']
 [b'F' b'H' b'F' b'H']
 [b'F' b'F' b'F' b'H']
 [b'H' b'F' b'F' b'G']]
$
```

The two 8x8 maps are generated at random, so yours will look different.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/q_learning`
- File: `0-load_env.py`


---
### 1. Initialize Q-table

Write a function `def q_init(env):` that initializes the Q-table:

- `env` is the `FrozenLakeEnv` instance
- Returns: the Q-table as a `numpy.ndarray` of zeros with shape (number of states, number of actions)

```
$ cat 1-main.py
#!/usr/bin/env python3

load_frozen_lake = __import__('0-load_env').load_frozen_lake
q_init = __import__('1-q_init').q_init

env = load_frozen_lake()
Q = q_init(env)
print(Q.shape)
env = load_frozen_lake(is_slippery=True)
Q = q_init(env)
print(Q.shape)
desc = [['S', 'F', 'F'], ['F', 'H', 'H'], ['F', 'F', 'G']]
env = load_frozen_lake(desc=desc)
Q = q_init(env)
print(Q.shape)
env = load_frozen_lake(map_name='4x4')
Q = q_init(env)
print(Q.shape)
$ ./1-main.py
(64, 4)
(64, 4)
(9, 4)
(16, 4)
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/q_learning`
- File: `1-q_init.py`


---
### 2. Epsilon Greedy

Write a function `def epsilon_greedy(Q, state, epsilon):` that uses epsilon-greedy to determine the next action:

- `Q` is a `numpy.ndarray` containing the q-table
- `state` is the current state
- `epsilon` is the epsilon to use for the calculation
- You should sample `p` with `numpy.random.uniform` to determine if your algorithm should explore or exploit
- If exploring, you should pick the next action with `numpy.random.randint` from all possible actions
- Returns: the next action index

```
$ cat 2-main.py
#!/usr/bin/env python3

load_frozen_lake = __import__('0-load_env').load_frozen_lake
q_init = __import__('1-q_init').q_init
epsilon_greedy = __import__('2-epsilon_greedy').epsilon_greedy
import numpy as np

desc = [['S', 'F', 'F'], ['F', 'H', 'H'], ['F', 'F', 'G']]
env = load_frozen_lake(desc=desc)
Q = q_init(env)
Q[7] = np.array([0.5, 0.7, 1, -1])
np.random.seed(0)
print(epsilon_greedy(Q, 7, 0.5))
np.random.seed(1)
print(epsilon_greedy(Q, 7, 0.5))
$ ./2-main.py
2
0
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/q_learning`
- File: `2-epsilon_greedy.py`


---
### 3. Q-learning

Write the function `def train(env, Q, episodes=5000, max_steps=100, alpha=0.1, gamma=0.99, epsilon=1, min_epsilon=0.1, epsilon_decay=0.05):` that performs Q-learning:

- `env` is the `FrozenLakeEnv` instance
- `Q` is a `numpy.ndarray` containing the Q-table
- `episodes` is the total number of episodes to train over
- `max_steps` is the maximum number of steps per episode
- `alpha` is the learning rate
- `gamma` is the discount rate
- `epsilon` is the initial threshold for epsilon greedy
- `min_epsilon` is the minimum value that `epsilon` should decay to
- `epsilon_decay` is the decay rate for updating `epsilon` between episodes
- When the agent falls in a hole, the reward should be updated to be `-1`
- You should use `epsilon_greedy = __import__('2-epsilon_greedy').epsilon_greedy`
- Returns: `Q, total_rewards`
    - `Q` is the updated Q-table
    - `total_rewards` is a list containing the rewards per episode

```
$ cat 3-main.py
#!/usr/bin/env python3

load_frozen_lake = __import__('0-load_env').load_frozen_lake
q_init = __import__('1-q_init').q_init
train = __import__('3-q_learning').train
import numpy as np

np.random.seed(0)
desc = [['S', 'F', 'F'], ['F', 'H', 'H'], ['F', 'F', 'G']]
env = load_frozen_lake(desc=desc)
Q = q_init(env)

Q, total_rewards  = train(env, Q)
print(Q)
split_rewards = np.split(np.array(total_rewards), 10)
for i, rewards in enumerate(split_rewards):
    print((i+1) * 500, ':', np.mean(rewards))
$ ./3-main.py
[[ 0.96059592  0.970299    0.95098447  0.96059382]
 [ 0.96059554 -0.77123208  0.00940657  0.37512905]
 [ 0.18060665 -0.1         0.          0.        ]
 [ 0.97029878  0.9801     -0.99999993  0.96059583]
 [ 0.          0.          0.          0.        ]
 [ 0.          0.          0.          0.        ]
 [ 0.98009718  0.98009918  0.99        0.97029803]
 [ 0.98009899  0.98999739  1.         -0.99999946]
 [ 0.          0.          0.          0.        ]]
500 : 0.796
1000 : 0.88
1500 : 0.9
2000 : 0.9
2500 : 0.876
3000 : 0.844
3500 : 0.896
4000 : 0.892
4500 : 0.852
5000 : 0.928
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/q_learning`
- File: `3-q_learning.py`


---
### 4. Play

Write a function `def play(env, Q, max_steps=100):` that has the trained agent play an episode:

- `env` is the `FrozenLakeEnv` instance, made with `render_mode="ansi"`
- `Q` is a `numpy.ndarray` containing the Q-table
- `max_steps` is the maximum number of steps in the episode
- Each state of the board should be rendered, starting with the board before the first move
- You should always exploit the Q-table (no exploration)
- Returns: `total_reward, all_renders`
    - `total_reward` is the total reward for the episode
    - `all_renders` is a list of the rendered outputs representing the board state at each step

```
$ cat 4-main.py
#!/usr/bin/env python3

load_frozen_lake = __import__('0-load_env').load_frozen_lake
q_init = __import__('1-q_init').q_init
train = __import__('3-q_learning').train
play = __import__('4-play').play

import numpy as np

np.random.seed(0)
desc = [['S', 'F', 'F'], ['F', 'H', 'H'], ['F', 'F', 'G']]
env = load_frozen_lake(desc=desc)
Q = q_init(env)

Q, _ = train(env, Q)

env.reset()
total_rewards, rendered_outputs = play(env, Q)

print(f'Total Rewards: {total_rewards}')
for output in rendered_outputs:
    print(output)
$ ./4-main.py
Total Rewards: 1

[41mS[0mFF
FHH
FFG

  (Down)
SFF
[41mF[0mHH
FFG

  (Down)
SFF
FHH
[41mF[0mFG

  (Right)
SFF
FHH
F[41mF[0mG

  (Right)
SFF
FHH
FF[41mG[0m

$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/q_learning`
- File: `4-play.py`
