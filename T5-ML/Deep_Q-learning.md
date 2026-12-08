# Project: Deep Q-learning
----

## Resources

**As references**:

* [Breakout (Arcade Learning Environment documentation)](https://ale.farama.org/environments/breakout/)
## Learning Objectives

At the end of this project, you are expected to be able to explain to anyone, **without the help of Google**:

### General

* What is Deep Q-learning?
* What is the policy network?
* What is replay memory?
* What is the target network?
* Why must we utilize two separate networks during training?
* What is keras-rl? How do you use it?
* What is Double DQN, and how does it change the target used for training?
* What is a dueling network architecture?
## Requirements

### General

* Your files will be run with `python3` and use `gymnasium` (with the Atari environments), `tensorflow` and `keras-rl2`
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* All your modules, classes and functions should have documentation
* All your files must be executable

## Tasks
---
### 0. Breakout

Write a python script `train.py` that utilizes `keras`, `keras-rl2`, and `gymnasium` to train an agent that can play Atari's Breakout:

- The environment is `ALE/Breakout-v5`, made with `frameskip=1` and wrapped in `AtariPreprocessing` (frame skip of 4, grayscale, scaled observations, a terminal state on each lost life)
- `keras-rl2` expects the older Gym API, so wrap the environment so that `step()` returns `(obs, reward, done, info)` and `reset()` returns only the observation
- Build the Q-network as a `keras` model: three `Conv2D` layers (32 8x8 filters with stride 4, 64 4x4 with stride 2, 64 3x3 with stride 1, `channels_first`), then `Flatten`, a 1024-unit `Dense` layer, and a linear output with one unit per action
- The input is a stack of 4 frames, so the input shape is `(4, 84, 84)`
- Use `SequentialMemory` (250,000 experiences, `window_length=4`) as replay memory
- Use a `LinearAnnealedPolicy` around `EpsGreedyQPolicy`, annealing epsilon from `1.0` to `0.1` over 1,000,000 steps
- Use keras-rl2's `DQNAgent` with Double DQN enabled, 50,000 warm-up steps, a target network update every 10,000 steps, `gamma=0.99`, a batch size of 32, training every 4 steps and a Huber loss (`delta_clip=1.0`)
- Clip rewards to `[-1, 1]` while training
- Compile with `Adam` (learning rate `0.00025`)
- The script takes an optional base file name (default `policy`) and an optional number of steps (default 1,000,000)
- Save checkpoints every 250,000 steps and log training to `<base>_log.json`
- Your script should save the final policy network as `<base>.h5`, so the default is `policy.h5`

```
$ ./train.py
...
$ ./train.py my_policy 2000000
...
$
```

The repo's `dqn_breakout_log.json` covers a run of about 10 million steps. The average (clipped) reward per episode rose from about 0.3 over the first 200 episodes to about 5.9 over the last 200.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/deep_q_learning`
- File: `train.py`


---
### 1. Play

Write a python script `play.py` that can display a game played by the agent trained by `train.py`:

- Load the policy network saved in `policy.h5` (or `<base>.h5` when a base file name is given on the command line)
- Build the agent with the same network shape that was used to save the weights
- Your agent should use the `GreedyQPolicy`
- Make the environment with `render_mode='human'` so the game is displayed, and do not end the episode when a life is lost
- Do not clip rewards when playing
- Play 10 episodes by default; a second command line argument changes the number of episodes

```
$ ./play.py
$ ./play.py my_policy 3
$
```

Note: in the repo, `play.py` builds a dueling network (separate value and advantage streams combined in a `Lambda` layer) while `train.py` trains the plain network above, and its `dqn.compile` call is mis-indented. `train2.py` is a second version of the training script that uses the dueling network.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `reinforcement_learning/deep_q_learning`
- File: `play.py`
