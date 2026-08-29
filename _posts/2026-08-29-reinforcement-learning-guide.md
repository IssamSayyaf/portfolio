---
title: Reinforcement learning, theory to practice
date: 2026-08-29
tags: [reinforcement learning, deep learning, machine learning]
excerpt: MDPs and the Bellman equation, then value iteration, Monte Carlo, Q-learning and SARSA on a gridworld you can run, then PPO, SAC and RLHF. Built around the one distinction that explains most of the difference between the algorithms — what each one bootstraps from.
draft: false
---

Reinforcement learning is the branch where the training signal is a
consequence rather than a label. There is no correct answer for each input;
there is an environment, a scalar reward, and the problem of working out which
of the last two hundred decisions earned it.

This walks the standard path — the MDP formalism, the Bellman equation, the
classical tabular algorithms on a gridworld small enough to run, then the deep
methods that are actually used, and the RLHF loop that fine-tunes language
models.

```{note} Where this comes from
Adapted from [Eya Garci's guide to reinforcement learning](https://eyagarci.github.io/posts/Reinforcement-Learning/),
published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The
progression and the code are hers; the prose is rewritten, and the framing
around bootstrapping and the on-policy/off-policy split is mine.
```

## The pieces

```mermaid
flowchart LR
    Agent["Agent"] -->|"action aₜ"| Env["Environment"]
    Env -->|"state sₜ₊₁"| Agent
    Env -->|"reward rₜ₊₁"| Agent
```

- **Agent** — the thing making decisions.
- **Environment** — everything else, including the parts the agent cannot see.
- **State** — the environment's current situation, as presented to the agent.
- **Action** — what the agent may do from that state.
- **Reward** — a scalar arriving after the action; the entire supervision
  signal.
- **Policy** $\pi(a \mid s)$ — the agent's strategy, the thing being learned.

The goal is not to maximise the next reward but the discounted return

$$
G_t = \sum_{k=0}^{\infty} \gamma^k r_{t+k+1}
$$

with $\gamma \in [0,1)$. That discount is doing real work: it makes an
infinite sum finite, and it encodes how far ahead the agent cares to look.

## An environment to experiment on

A 5×5 grid, a goal, three obstacles, and a small penalty per step so that
dawdling costs something:

```python
import numpy as np


class SimpleGridWorld:
    def __init__(self, size=5):
        self.size = size
        self.state = [0, 0]
        self.goal = [4, 4]
        self.obstacles = [[2, 2], [2, 3], [3, 2]]

    def reset(self):
        self.state = [0, 0]
        return self.state.copy()

    def step(self, action):
        # 0 = up, 1 = right, 2 = down, 3 = left
        old_state = self.state.copy()

        if action == 0 and self.state[0] > 0:
            self.state[0] -= 1
        elif action == 1 and self.state[1] < self.size - 1:
            self.state[1] += 1
        elif action == 2 and self.state[0] < self.size - 1:
            self.state[0] += 1
        elif action == 3 and self.state[1] > 0:
            self.state[1] -= 1

        if self.state in self.obstacles:
            self.state = old_state       # bounce back
            reward = -10
        elif self.state == self.goal:
            reward = 100
        else:
            reward = -1                  # cost of moving

        done = self.state == self.goal
        return self.state.copy(), reward, done
```

The reward design here is worth pausing on, because it is where most of the
difficulty in applied RL lives. The $-1$ per step is what makes the agent
prefer short paths; without it, any path that eventually reaches the goal
scores the same. The $-10$ for an obstacle has to be large enough to deter and
small enough not to make the agent freeze.

## Markov decision processes

An MDP is the tuple $(S, A, P, R, \gamma)$:

- $S$ — the states,
- $A$ — the actions,
- $P(s' \mid s, a)$ — the transition probabilities, which is where the
  environment's uncertainty lives,
- $R(s, a, s')$ — the reward,
- $\gamma$ — the discount.

The **Markov property** is the assumption that makes all of this tractable:
the optimal decision depends only on the current state, not on the history
that produced it. In chess, the best move follows from the position on the
board; whether it was reached in ten moves or fifty changes nothing.

That assumption is also the first thing to check when RL fails on a real
problem. If the agent needs to remember something the state does not contain —
a velocity when the state gives only position — then the problem is not
Markov, and the fix is to change the state representation rather than the
algorithm.

```python
class MDP:
    def __init__(self, states, actions, transitions, rewards, gamma=0.9):
        self.states = states
        self.actions = actions
        self.transitions = transitions   # {(s, a): {s': p}}
        self.rewards = rewards           # {(s, a, s'): r}
        self.gamma = gamma

    def get_transitions(self, state, action):
        return self.transitions.get((state, action), {})

    def get_reward(self, state, action, next_state):
        return self.rewards.get((state, action, next_state), 0)


states = ["S0", "S1", "S2"]
actions = ["left", "right"]

transitions = {
    ("S0", "left"):  {"S0": 0.8, "S1": 0.2},
    ("S0", "right"): {"S0": 0.1, "S1": 0.9},
    ("S1", "left"):  {"S0": 0.5, "S1": 0.5},
    ("S1", "right"): {"S1": 0.3, "S2": 0.7},
    ("S2", "left"):  {"S1": 0.4, "S2": 0.6},
    ("S2", "right"): {"S2": 1.0},
}

rewards = {
    ("S0", "left", "S0"): -1,  ("S0", "left", "S1"): -1,
    ("S0", "right", "S0"): -1, ("S0", "right", "S1"): -1,
    ("S1", "left", "S0"): -1,  ("S1", "left", "S1"): -1,
    ("S1", "right", "S1"): -1, ("S1", "right", "S2"): 10,
    ("S2", "left", "S1"): -1,  ("S2", "left", "S2"): 0,
    ("S2", "right", "S2"): 0,
}

mdp = MDP(states, actions, transitions, rewards)
```

Note that `("S0", "right")` moves to `S1` with probability 0.9 and fails 10% of
the time. That is the point of $P$ — the agent must plan against an
environment that does not always do what it is told.

### The Bellman equation

Everything in RL is a rearrangement of one recursive statement: *the value of
a state is the reward you get now plus the discounted value of where you end
up.*

$$
V^\pi(s) = \sum_a \pi(a \mid s) \sum_{s'} P(s' \mid s, a)\left[R(s,a,s') + \gamma V^\pi(s')\right]
$$

and for the optimal value function, the sum over actions becomes a maximum:

$$
V^*(s) = \max_a \sum_{s'} P(s' \mid s, a)\left[R(s,a,s') + \gamma V^*(s')\right]
$$

This is what lets reward information propagate backwards through the state
space, so that a state three moves from the goal knows it is valuable.

## Dynamic programming: when you know the model

If $P$ and $R$ are known, no learning is needed — this is planning.

### Value iteration

Initialise $V$ arbitrarily, then repeatedly apply the Bellman optimality
update until nothing changes:

```python
def value_iteration(mdp, theta=0.001):
    V = {state: 0 for state in mdp.states}

    while True:
        delta = 0
        old_V = V.copy()

        for state in mdp.states:
            action_values = []

            for action in mdp.actions:
                value = 0
                for next_state, prob in mdp.get_transitions(state, action).items():
                    reward = mdp.get_reward(state, action, next_state)
                    value += prob * (reward + mdp.gamma * old_V[next_state])
                action_values.append(value)

            if action_values:
                V[state] = max(action_values)
                delta = max(delta, abs(V[state] - old_V[state]))

        if delta < theta:
            break

    policy = {}
    for state in mdp.states:
        policy[state] = max(
            mdp.actions,
            key=lambda a: sum(
                p * (mdp.get_reward(state, a, s2) + mdp.gamma * V[s2])
                for s2, p in mdp.get_transitions(state, a).items()
            ),
        )

    return V, policy
```

It converges to the optimum, and the policy falls out at the end by taking the
greedy action in each state. The limitation is fatal in practice: it needs the
complete model, and it sweeps every state on every iteration, so the cost is
$O(|S|^2|A|)$ per sweep.

### Policy iteration

The alternative alternates two steps — evaluate the current policy to
convergence, then improve it greedily with respect to those values — and
repeats until the policy stops changing:

```text
policy evaluation  →  V^π
policy improvement →  π' = greedy(V^π)
repeat until π' = π
```

Each improvement is guaranteed not to make things worse, and the policy space
is finite, so it terminates. It typically needs fewer iterations than value
iteration but each one costs more.

## Learning without a model

Real problems do not hand you $P$. Two families replace it.

### Monte Carlo

Run a complete episode, then update the value of each visited state towards
the actual return that followed it:

$$
V(s_t) \leftarrow V(s_t) + \alpha\left[G_t - V(s_t)\right]
$$

No model, no bias — $G_t$ is a real sampled return. The costs are that you
must wait for the episode to end, and that the variance is high, since $G_t$
accumulates every random outcome for the rest of the episode.

### Temporal difference

TD replaces the actual return with an estimate of it — reward plus the current
value of the next state:

$$
V(s_t) \leftarrow V(s_t) + \alpha\left[\underbrace{r_{t+1} + \gamma V(s_{t+1})}_{\text{TD target}} - V(s_t)\right]
$$

This is **bootstrapping**: updating an estimate from another estimate. It
introduces bias, cuts variance sharply, and — crucially — updates after every
step rather than every episode. Most of modern RL is TD.

### Q-learning

TD applied to state-action values:

$$
Q(s,a) \leftarrow Q(s,a) + \alpha\left[r + \gamma \max_{a'} Q(s',a') - Q(s,a)\right]
$$

```python
from collections import defaultdict


class QLearningAgent:
    def __init__(self, env, alpha=0.1, gamma=0.9, epsilon=0.3, n_actions=4):
        self.env = env
        self.alpha = alpha
        self.gamma = gamma
        self.epsilon = epsilon
        self.n_actions = n_actions
        self.Q = defaultdict(lambda: np.zeros(n_actions))

    def choose_action(self, state):
        if np.random.rand() < self.epsilon:
            return np.random.randint(self.n_actions)      # explore
        return int(np.argmax(self.Q[tuple(state)]))       # exploit

    def train(self, num_episodes=1500, max_steps=100):
        rewards_per_episode = []

        for episode in range(num_episodes):
            state = self.env.reset()
            total_reward = 0

            for _ in range(max_steps):
                action = self.choose_action(state)
                next_state, reward, done = self.env.step(action)

                key, next_key = tuple(state), tuple(next_state)
                best_next = np.max(self.Q[next_key])
                target = reward + self.gamma * best_next * (not done)
                self.Q[key][action] += self.alpha * (target - self.Q[key][action])

                state = next_state
                total_reward += reward
                if done:
                    break

            rewards_per_episode.append(total_reward)
            if episode % 100 == 0:
                self.epsilon = max(0.01, self.epsilon * 0.95)

        return rewards_per_episode
```

The $\varepsilon$-greedy rule is the exploration/exploitation compromise in its
crudest form: act greedily most of the time, act at random occasionally, and
decay the randomness as the estimates improve. Without exploration the agent
never discovers the reward; without decay it never settles.

### SARSA, and what off-policy means

SARSA differs from Q-learning in one term. Where Q-learning bootstraps from
$\max_{a'} Q(s',a')$, SARSA uses the action it actually took next:

$$
Q(s,a) \leftarrow Q(s,a) + \alpha\left[r + \gamma Q(s',a') - Q(s,a)\right]
$$

```python
target = reward + self.gamma * self.Q[next_key][next_action]   # SARSA
target = reward + self.gamma * np.max(self.Q[next_key])        # Q-learning
```

That single symbol is the on-policy/off-policy split. Q-learning learns the
value of the optimal policy while behaving with an exploratory one, so it is
**off-policy** and can learn from any data — including a replay buffer, or
another agent's trajectories. SARSA learns the value of the policy it is
actually following, exploration included, so it is **on-policy**.

The practical consequence: near a cliff, SARSA learns the cautious path,
because its estimates account for the possibility that exploration will push
it over the edge. Q-learning learns the optimal path along the cliff edge and
then falls off it during training.

## Deep RL

Tables stop working the moment the state space is large or continuous. Replace
$Q$ or $\pi$ with a network and the equations survive; the stability does not,
which is what the modern algorithms are mostly about.

### PPO

The most widely used policy-gradient method, because it is hard to make it
diverge. A shared trunk feeds two heads — a policy and a value estimate:

```python
import torch
import torch.nn as nn
from torch.distributions import Categorical


class PPOActorCritic(nn.Module):
    def __init__(self, state_dim: int, action_dim: int, hidden_dim: int = 128):
        super().__init__()
        self.shared = nn.Sequential(
            nn.Linear(state_dim, hidden_dim), nn.Tanh(),
            nn.Linear(hidden_dim, hidden_dim), nn.Tanh(),
        )
        self.actor = nn.Linear(hidden_dim, action_dim)    # policy head
        self.critic = nn.Linear(hidden_dim, 1)            # value head

    def forward(self, state):
        x = self.shared(state)
        return self.actor(x), self.critic(x)

    def get_action(self, state):
        logits, value = self(state)
        dist = Categorical(logits=logits)
        action = dist.sample()
        return action.item(), dist.log_prob(action), value
```

Advantages come from generalised advantage estimation, which interpolates
between the low-variance one-step TD error and the low-bias Monte Carlo return
with a parameter $\lambda$:

```python
def compute_advantages(rewards, values, dones, gamma=0.99, lam=0.95):
    advantages, gae = [], 0

    for t in reversed(range(len(rewards))):
        next_val = values[t + 1] if t + 1 < len(values) else 0
        delta = rewards[t] + gamma * next_val * (1 - dones[t]) - values[t]
        gae = delta + gamma * lam * (1 - dones[t]) * gae
        advantages.insert(0, gae)

    returns = [a + v for a, v in zip(advantages, values)]
    return advantages, returns
```

The idea that gives PPO its name is the clipped objective:

$$
L(\theta) = \mathbb{E}\left[\min\left(r_t(\theta) \hat{A}_t,\;
\text{clip}(r_t(\theta), 1-\epsilon, 1+\epsilon)\hat{A}_t\right)\right],
\qquad r_t(\theta) = \frac{\pi_\theta(a_t \mid s_t)}{\pi_{\theta_{\text{old}}}(a_t \mid s_t)}
$$

The clip removes any incentive to move the policy far from the one that
collected the data. That is what allows several gradient epochs on the same
rollout — the sample efficiency — without the collapse that plain policy
gradients suffer when the step is too large.

```{tip} Normalise the advantages
`adv = (adv - adv.mean()) / (adv.std() + 1e-8)` before the update. It costs one
line and it is the difference between PPO training and PPO producing `NaN`.
```

### SAC

For continuous actions, Soft Actor-Critic maximises reward *and* policy
entropy:

$$
J(\pi) = \mathbb{E}\left[\sum_t r_t + \alpha \mathcal{H}(\pi(\cdot \mid s_t))\right]
$$

The entropy term makes exploration part of the objective rather than something
bolted on, and it keeps the policy from collapsing onto a single action too
early. Being off-policy, it reuses a replay buffer, which is where its sample
efficiency comes from.

```python
class SACPolicy(nn.Module):
    """Outputs the mean and log-std of a Gaussian over actions."""

    LOG_STD_MAX = 2
    LOG_STD_MIN = -20

    def __init__(self, state_dim, action_dim, hidden=256):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(state_dim, hidden), nn.ReLU(),
            nn.Linear(hidden, hidden), nn.ReLU(),
        )
        self.mean = nn.Linear(hidden, action_dim)
        self.log_std = nn.Linear(hidden, action_dim)

    def forward(self, state):
        x = self.net(state)
        log_std = self.log_std(x).clamp(self.LOG_STD_MIN, self.LOG_STD_MAX)
        return self.mean(x), log_std

    def sample(self, state):
        mean, log_std = self(state)
        normal = torch.distributions.Normal(mean, log_std.exp())
        x_t = normal.rsample()                       # reparameterisation trick
        action = torch.tanh(x_t)                     # squash into [-1, 1]
        log_prob = normal.log_prob(x_t) - torch.log(1 - action.pow(2) + 1e-6)
        return action, log_prob.sum(dim=-1, keepdim=True)
```

Two details carry the weight. `rsample()` rather than `sample()` keeps the
sampling differentiable, so gradients flow into the mean and std. The
correction term subtracted from `log_prob` is the log-determinant of the
`tanh` squash — without it the density is wrong and the entropy term is
meaningless.

Clamping the log-std is the same class of fix: it bounds the standard
deviation into a sane range so a bad update cannot produce a degenerate
distribution.

### RLHF

The alignment loop that fine-tunes language models is PPO with a learned
reward. Human preference pairs train a reward model, then PPO optimises the
policy against it:

```python
class RewardModel(torch.nn.Module):
    def __init__(self, base_model_name: str):
        super().__init__()
        self.backbone = AutoModelForCausalLM.from_pretrained(base_model_name)
        self.head = torch.nn.Linear(self.backbone.config.hidden_size, 1)

    def forward(self, input_ids, attention_mask):
        outputs = self.backbone(
            input_ids=input_ids,
            attention_mask=attention_mask,
            output_hidden_states=True,
        )
        last_hidden = outputs.hidden_states[-1][:, -1, :]
        return self.head(last_hidden).squeeze(-1)
```

In practice you use a library rather than writing the loop:

```python
from trl import PPOTrainer, PPOConfig, AutoModelForCausalLMWithValueHead

config = PPOConfig(
    model_name="meta-llama/Meta-Llama-3-8B-Instruct",
    learning_rate=1.41e-5,
    batch_size=16,
    mini_batch_size=4,
    gradient_accumulation_steps=4,
    target_kl=0.1,          # how far the policy may drift from the reference
)

model = AutoModelForCausalLMWithValueHead.from_pretrained(config.model_name)
ref_model = AutoModelForCausalLMWithValueHead.from_pretrained(config.model_name)
trainer = PPOTrainer(config, model, ref_model, tokenizer)
```

The `ref_model` and `target_kl` are the interesting part. The objective
includes a KL penalty against the frozen reference model, because a policy
optimised freely against a learned reward will find its exploits — degenerate
text that scores highly and reads like nothing a human would write. The KL
term is a leash, and `target_kl` is its length.

## Designing the environment

More RL projects fail on environment design than on algorithm choice. The
things that matter:

- **Reward shaping.** Sparse rewards are honest but can be unlearnable; dense
  shaped rewards are learnable but get exploited. Every shaping term is a
  hypothesis about what good behaviour looks like, and the agent will test it.
- **Observation scaling.** Normalise observations to roughly unit scale. A
  network fed positions in metres and velocities in millimetres per second
  will effectively ignore one of them.
- **Episode termination.** Distinguish a genuine terminal state from a
  timeout. Bootstrapping through a timeout as if it were terminal quietly
  teaches the agent that the world ends at step 1000.
- **Seeding and determinism.** Fix the seeds, and make the environment
  reproducible before you try to compare two agents. RL results have enough
  variance across seeds that a difference between single runs means nothing.
- **The `gymnasium` interface.** Implement `reset()` and `step()` with the
  standard signatures and every off-the-shelf implementation will work with
  your environment.

## Where to start

- **PPO** for most control problems — stable, forgiving, and the default for a
  reason.
- **SAC** when samples are expensive, since off-policy replay reuses them.
- **Stable-Baselines3** rather than your own implementation. The published
  algorithms are simple; the implementations are full of details that decide
  whether they work at all.
- **TRL** for language-model alignment.
- Track the cumulative reward, the episode length and the value-function
  error together. Reward alone hides too much — an agent can improve its score
  by learning to end episodes early.
