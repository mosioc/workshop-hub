# Reinforcement Learning Fundamentals

A complete course from the mathematical foundations of RL to modern deep reinforcement learning algorithms. Assumes proficiency in Python, calculus (partial derivatives, chain rule), probability (expectations, conditional probability, Bayes' rule), and basic linear algebra. No prior RL experience assumed.

## Table of Contents

1. [How to use this course](#how-to-use-this-course)
2. [Module 1: The RL problem and framework](#module-1-the-rl-problem-and-framework)
3. [Module 2: Tabular solution methods](#module-2-tabular-solution-methods)
4. [Module 3: Value function approximation](#module-3-value-function-approximation)
5. [Module 4: Policy gradient methods](#module-4-policy-gradient-methods)
6. [Module 5: Advanced algorithms](#module-5-advanced-algorithms)
7. [Module 6: Deep RL in practice](#module-6-deep-rl-in-practice)
8. [Module 7: Advanced topics](#module-7-advanced-topics)
9. [Capstone project](#capstone-project)
10. [Resources](#resources)

## How to use this course

Reinforcement learning is harder to learn than supervised learning. The feedback loops are longer. The math involves expectations over trajectories. The algorithms are sensitive to hyperparameters. Debugging requires reasoning about what an agent is "thinking" - which is inherently interpretive.

Work through the modules in order. Each module builds mathematical machinery that the next module depends on. Implement every algorithm yourself. Reading about TD learning will not teach you TD learning. Watching an agent you wrote finally solve a task will.

For each algorithm:

1. Read the math. Understand what the update rule is doing and why.
2. Implement it from scratch (given pseudocode, not copied from a library).
3. Test on the gridworld or CartPole. Does the learning curve look right?
4. Break it intentionally (wrong hyperparameters, buggy reward function). Observe how it fails. This teaches more than getting it right the first time.
5. Move to the next algorithm.

You need:

- Python 3.10+
- NumPy, Matplotlib
- PyTorch (for Modules 3+)
- Gymnasium (formerly OpenAI Gym)

## Module 1: The RL problem and framework

### 1.1 What reinforcement learning is

Reinforcement learning is the study of agents that learn by interacting with an environment. The agent takes actions, the environment responds with rewards and new states. The agent's goal: maximize cumulative reward over time.

This is distinct from:

- **Supervised learning**: learning from labeled examples provided by an external teacher
- **Unsupervised learning**: finding structure in unlabeled data

RL sits between them. The agent is not told what action to take. It must discover which actions yield reward through trial and error. But reward provides a training signal - just a delayed, sparse, and scalar one.

### 1.2 The agent-environment interface

At each time step t:

```
1. Agent observes state S_t
2. Agent selects action A_t
3. Environment transitions to state S_{t+1}
4. Environment emits reward R_{t+1}
```

This produces a trajectory:

```
S_0, A_0, R_1, S_1, A_1, R_2, S_2, A_2, R_3, ...
```

The agent's behavior is defined by its policy π: a mapping from states to actions (or distributions over actions).

### 1.3 Markov Decision Processes

The standard mathematical framework for RL is the Markov Decision Process (MDP).

An MDP is a tuple (S, A, P, R, γ):

- **S**: set of states
- **A**: set of actions
- **P(s' | s, a)**: transition probability - probability of reaching state s' after taking action a in state s
- **R(s, a, s')**: reward function - immediate reward for transitioning from s to s' via action a
- **γ ∈ [0, 1]**: discount factor - trades off immediate vs. future reward

**The Markov property**: the future depends only on the current state and action, not on the history that led there.

```
P(S_{t+1} | S_t, A_t) = P(S_{t+1} | S_t, A_t, S_{t-1}, A_{t-1}, ..., S_0, A_0)
```

This is a simplifying assumption that holds for many problems and is a useful approximation for others. Chess is Markovian (the board contains all relevant information). Driving a car is approximately Markovian if the state includes velocity.

### 1.4 Returns and value functions

The **return** G_t is the cumulative discounted reward from time t:

```
G_t = R_{t+1} + γ·R_{t+2} + γ²·R_{t+3} + ... = Σ_{k=0}^∞ γ^k · R_{t+k+1}
```

γ controls the time horizon:

- γ = 0: agent cares only about immediate reward (myopic)
- γ close to 0: agent is short-sighted
- γ close to 1: agent is far-sighted
- γ = 1: only valid for episodic tasks (tasks that terminate)

The discount factor also ensures the infinite sum converges for continuing tasks.

**State-value function** V^π(s): expected return starting from state s and following policy π thereafter:

```
V^π(s) = E_π[G_t | S_t = s]
```

**Action-value function** Q^π(s, a): expected return starting from state s, taking action a, and following policy π thereafter:

```
Q^π(s, a) = E_π[G_t | S_t = s, A_t = a]
```

The relationship between V and Q:

```
V^π(s) = Σ_a π(a|s) · Q^π(s, a)
```

"State value is the weighted average of action values under the policy."

### 1.5 The Bellman equations

The Bellman equations express the recursive relationship between the value of a state and the values of successor states. They are the theoretical foundation of almost all RL algorithms.

**Bellman equation for V^π:**

```
V^π(s) = Σ_a π(a|s) · Σ_{s'} P(s'|s,a) · [R(s,a,s') + γ·V^π(s')]
```

In words: the value of state s is the expected immediate reward plus the discounted value of the next state, averaged over the policy and the environment dynamics.

**Bellman equation for Q^π:**

```
Q^π(s,a) = Σ_{s'} P(s'|s,a) · [R(s,a,s') + γ · Σ_{a'} π(a'|s') · Q^π(s',a')]
```

**Bellman optimality equations:**

The optimal value functions satisfy:

```
V*(s) = max_a Σ_{s'} P(s'|s,a) · [R(s,a,s') + γ·V*(s')]

Q*(s,a) = Σ_{s'} P(s'|s,a) · [R(s,a,s') + γ·max_{a'} Q*(s',a')]
```

If you know Q*, the optimal policy is trivial:

```
π*(s) = argmax_a Q*(s,a)
```

This is why Q-learning and its descendants are so powerful: learn Q*, and the policy follows directly.

### 1.6 Why RL is hard

**Credit assignment problem**: a reward at time t+100 may be due to an action at time t. How does the agent know which of the 100 intervening actions was responsible?

**Exploration-exploitation dilemma**: to discover high-reward actions, the agent must try actions it is uncertain about. To maximize reward, it must choose actions it knows are good. These are in tension.

**Delayed reward**: the agent receives a scalar signal, possibly far in the future. There is no "correct answer" for each action.

**Non-stationarity**: as the agent's policy changes, so does the distribution of states it visits. The data the agent learns from depends on what it has already learned.

**Partial observability**: in many real problems, the agent does not observe the full state. This violates the Markov property and requires additional machinery (belief states, recurrent policies).

### 1.7 Taxonomy of RL algorithms

```
RL Algorithms
├── Model-Based
│   ├── Learn the model (P and R)
│   └── Plan using the model (DP, tree search)
└── Model-Free
    ├── Value-Based
    │   ├── Learn Q(s,a), act greedily
    │   └── Q-learning, DQN, SARSA
    └── Policy-Based
        ├── Learn π(a|s) directly
        └── REINFORCE, PPO, TRPO
        └── Actor-Critic (learn both)
            └── A2C, A3C, SAC, TD3
```

### 1.8 Building the environment interface

Before implementing any algorithms, we need a consistent environment interface:

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Any, Tuple
import numpy as np

@dataclass
class Transition:
    """A single step of agent-environment interaction."""
    state: np.ndarray
    action: int
    reward: float
    next_state: np.ndarray
    done: bool

class Environment(ABC):
    """Abstract environment interface."""

    @abstractmethod
    def reset(self) -> np.ndarray:
        """Reset the environment and return the initial state."""
        pass

    @abstractmethod
    def step(self, action: int) -> Tuple[np.ndarray, float, bool, dict]:
        """Take an action, return (next_state, reward, done, info)."""
        pass

    @property
    @abstractmethod
    def action_space(self) -> Any:
        """The set of valid actions."""
        pass

    @property
    @abstractmethod
    def observation_space(self) -> Any:
        """The space of possible observations."""
        pass
```

### 1.9 Gridworld: our test environment

Throughout the early modules, we will test algorithms on gridworlds. Here is a simple one:

```python
import numpy as np

class GridWorld(Environment):
    """
    A simple grid world.

    Actions: 0=up, 1=right, 2=down, 3=left
    Reward: +1 at goal, -0.01 per step (encourages efficiency)
    """

    def __init__(self, size: int = 5, goal_pos: Tuple[int, int] = None):
        self.size = size
        self.goal_pos = goal_pos or (size - 1, size - 1)
        self.agent_pos = (0, 0)

    def reset(self) -> np.ndarray:
        self.agent_pos = (0, 0)
        return self._get_state()

    def step(self, action: int) -> Tuple[np.ndarray, float, bool, dict]:
        row, col = self.agent_pos

        if action == 0:    # up
            row = max(0, row - 1)
        elif action == 1:  # right
            col = min(self.size - 1, col + 1)
        elif action == 2:  # down
            row = min(self.size - 1, row + 1)
        elif action == 3:  # left
            col = max(0, col - 1)

        self.agent_pos = (row, col)
        done = self.agent_pos == self.goal_pos
        reward = 1.0 if done else -0.01

        return self._get_state(), reward, done, {}

    def _get_state(self) -> np.ndarray:
        return np.array(self.agent_pos)

    @property
    def action_space(self):
        return DiscreteSpace(4)

    @property
    def observation_space(self):
        return BoxSpace(low=0, high=self.size-1, shape=(2,))
```

### Exercise 1: MDP mathematics

Do these by hand, then verify with code:

1. Consider a 2-state MDP:
   - State A: actions lead to A (reward +1) or B (reward 0)
   - State B: actions lead to B (reward 0) or A (reward +2)
   - γ = 0.9
   - Write the Bellman equations for V(A) and V(B)
   - Solve for V(A) and V(B)

2. For the gridworld above with size=3:
   - How many states? How many actions?
   - Is the state representation Markovian?
   - If γ = 0.9, what is the optimal policy from each cell? (work it out manually)
   - What happens if we set γ = 0.5? How does the policy change?

3. Prove that adding a constant c to all rewards does not change the optimal policy if γ < 1. Show why this is not true for undiscounted episodic tasks.

### Project 1: Build a suite of RL environments

Implement the environment interface for 4 problems of increasing difficulty:

1. **GridWorld** (from above)
2. **CliffWalking**: gridworld with a cliff edge (fall → large negative reward, reset)
3. **FrozenLake**: stochastic gridworld (actions succeed with 1/3 probability, slip randomly otherwise)
4. **CartPole**: continuous state (position, velocity, angle, angular velocity), discrete actions (left, right). Use Gymnasium for this one - implement a wrapper that conforms to your Environment interface.

For each environment, write:

- The state space, action space, and transition dynamics
- The reward function and termination conditions
- A random agent baseline (average return over 100 episodes)
- A visualization function

## Module 2: Tabular solution methods

Tabular methods represent value functions as lookup tables: one entry per state (or state-action pair). They are exact and provably convergent - but only practical for small state spaces.

### 2.1 Dynamic Programming

DP methods require a complete model of the environment (P and R are known). They are planning methods, not learning methods - the agent does not interact with the environment. They are important because the Bellman equations they iterate are the same ones that model-free methods approximate.

**Policy Evaluation**: given a policy π, compute V^π.

```
Algorithm: Iterative Policy Evaluation
Input: policy π, model P and R, discount γ, threshold θ
Initialize V(s) = 0 for all s

Repeat:
    Δ = 0
    For each state s:
        v = V(s)
        V(s) = Σ_a π(a|s) · Σ_{s'} P(s'|s,a) · [R(s,a,s') + γ·V(s')]
        Δ = max(Δ, |v - V(s)|)
Until Δ < θ
```

This is a contraction mapping. It converges to the true V^π from any initial values.

**Policy Improvement**: given V, produce a better (or equal) policy.

```
π'(s) = argmax_a Σ_{s'} P(s'|s,a) · [R(s,a,s') + γ·V(s')]
```

If π' = π, then π is optimal. Otherwise, V^{π'} ≥ V^π (policy improvement theorem).

**Policy Iteration**: alternate evaluation and improvement.

```
Algorithm: Policy Iteration
Initialize π arbitrarily

Repeat:
    V = PolicyEvaluation(π)
    π' = PolicyImprovement(V)
    If π' == π:
        return π* (optimal policy)
    π = π'
```

Policy iteration converges to the optimal policy in a finite number of iterations (for finite MDPs).

**Value Iteration**: combine evaluation and improvement into a single update.

```
Algorithm: Value Iteration
Initialize V(s) = 0 for all s

Repeat:
    Δ = 0
    For each state s:
        v = V(s)
        V(s) = max_a Σ_{s'} P(s'|s,a) · [R(s,a,s') + γ·V(s')]
        Δ = max(Δ, |v - V(s)|)
Until Δ < θ

Output: π(s) = argmax_a Σ_{s'} P(s'|s,a) · [R(s,a,s') + γ·V(s')]
```

Value iteration is the Bellman optimality equation turned into an update rule. It is typically more efficient than policy iteration (fewer total sweeps) but each iteration does more work.

### 2.2 Monte Carlo methods

Monte Carlo methods learn from complete episodes of experience. No model required. They wait until the episode ends, then use the observed returns to update value estimates.

**First-visit MC prediction** (estimate V^π):

```
Algorithm: First-Visit MC Prediction
Input: policy π
Initialize V(s) arbitrarily
Initialize Returns(s) as empty list for all s

For each episode generated by π:
    G = 0
    For each step t in reverse order (from T-1 down to 0):
        G = γ·G + R_{t+1}
        If S_t not in S_0, S_1, ..., S_{t-1}:  # first visit
            Append G to Returns(S_t)
            V(S_t) = mean(Returns(S_t))
```

Why first-visit? We only update each state once per episode (its first occurrence). This avoids the bias from correlated samples within an episode. Every-visit MC updates every occurrence and is also consistent but has different variance properties.

**MC control** (find the optimal policy):

```
Algorithm: GLIE Monte Carlo Control
Initialize Q(s,a) arbitrarily for all s,a
Initialize π as ε-greedy with respect to Q
Initialize Returns(s,a) as empty list for all s,a

For each episode:
    Generate episode using π
    G = 0
    For each step t in reverse:
        G = γ·G + R_{t+1}
        Append G to Returns(S_t, A_t)
        Q(S_t, A_t) = mean(Returns(S_t, A_t))
        π(S_t) = argmax_a Q(S_t, A_t) with ε-greedy
    Decay ε
```

GLIE (Greedy in the Limit with Infinite Exploration) requires:

1. All state-action pairs are visited infinitely often
2. The policy converges to greedy

This is achieved by decaying ε over time (e.g., ε = 1/t).

**MC vs DP:**

- MC does not need a model. DP does.
- MC learns from actual experience. DP bootstraps from estimates.
- MC only works for episodic tasks. DP works for continuing tasks too.
- MC has high variance (returns can vary wildly) but zero bias.
- MC is not affected by the Markov assumption. DP relies on it.

### 2.3 Temporal Difference learning

TD learning combines ideas from MC (learning from experience) and DP (bootstrapping from estimates). It is the dominant paradigm in modern RL.

**TD(0) prediction:**

```
Algorithm: TD(0)
Input: policy π
Initialize V(s) arbitrarily

For each episode:
    Initialize S
    For each step:
        Take action A ~ π(·|S)
        Observe R, S'
        V(S) = V(S) + α·[R + γ·V(S') - V(S)]  # TD update
        S = S'
    Until S is terminal
```

The term in brackets is the **TD error** δ_t:

```
δ_t = R_{t+1} + γ·V(S_{t+1}) - V(S_t)
```

It measures the difference between the current estimate V(S_t) and a better estimate R_{t+1} + γ·V(S_{t+1}) (the "TD target").

The update moves V(S_t) toward the TD target by a fraction α (the learning rate).

**Why TD works:**

- It updates at every step (online), not waiting for episode end
- It bootstraps (uses V(S') to update V(S)), reducing variance
- It converges to V^π for any fixed policy π with appropriate α schedule
- It converges faster than MC in practice (lower variance)

### 2.4 SARSA: On-policy TD control

SARSA learns Q(s,a) and uses the learned policy to select actions:

```
Algorithm: SARSA
Initialize Q(s,a) arbitrarily

For each episode:
    Initialize S
    Choose A from S using policy derived from Q (e.g., ε-greedy)

    For each step:
        Take action A, observe R, S'
        Choose A' from S' using policy derived from Q (ε-greedy)
        Q(S,A) = Q(S,A) + α·[R + γ·Q(S',A') - Q(S,A)]
        S = S'; A = A'
    Until S is terminal
```

The name comes from the quintuple used in the update: **S, A, R, S', A'**.

SARSA is **on-policy**: it learns the value of the policy it is currently following (including the exploration noise from ε-greedy). This means it learns a policy that accounts for its own exploration.

### 2.5 Q-learning: Off-policy TD control

Q-learning is arguably the most influential RL algorithm. It is **off-policy**: it learns the optimal Q* regardless of the policy used to collect data.

```
Algorithm: Q-learning
Initialize Q(s,a) arbitrarily

For each episode:
    Initialize S

    For each step:
        Choose A from S using policy derived from Q (e.g., ε-greedy)
        Take action A, observe R, S'
        Q(S,A) = Q(S,A) + α·[R + γ·max_a Q(S',a) - Q(S,A)]
        S = S'
    Until S is terminal
```

The key difference from SARSA: the TD target uses `max_a Q(S',a)` (the greedy action) rather than Q(S', A') (the actual next action).

This means Q-learning directly approximates Q*, regardless of the behavior policy. The behavior policy (ε-greedy) only needs to ensure sufficient exploration - the target it learns toward is always greedy.

**Off-policy vs on-policy:**

- Off-policy (Q-learning): can learn from any experience, including data collected by other agents or older policies. More sample-efficient. Can diverge with function approximation.
- On-policy (SARSA): learns the value of the current policy. The policy matters for safety (SARSA learns to avoid cliffs because it accounts for the random exploration that could send it over the edge). More stable with function approximation.

### 2.6 Expected SARSA

Expected SARSA uses the expected value over the next action rather than a sample:

```
Q(S,A) = Q(S,A) + α·[R + γ·Σ_{a'} π(a'|S')·Q(S',a') - Q(S,A)]
```

It has lower variance than SARSA (expectation vs. sample) and is more robust to the specific choice of A'. It can be on-policy or off-policy depending on the policy used for the expectation.

### 2.7 Double Q-learning

Q-learning's max operator introduces an upward bias. The same samples are used to both select the best action and evaluate it.

**Double Q-learning** maintains two Q-functions, Q_A and Q_B:

```
With probability 0.5:
    Q_A(S,A) = Q_A(S,A) + α·[R + γ·Q_B(S', argmax_a Q_A(S',a)) - Q_A(S,A)]
Otherwise:
    Q_B(S,A) = Q_B(S,A) + α·[R + γ·Q_A(S', argmax_a Q_B(S',a)) - Q_B(S,A)]
```

One Q-function selects the action. The other evaluates it. This decouples selection from evaluation and substantially reduces the overestimation bias. The idea generalizes to deep RL (Double DQN).

### 2.8 n-step TD methods

TD(0) updates from a single reward. MC updates from the full return. n-step methods interpolate between them:

**n-step return:**

```
G_{t:t+n} = R_{t+1} + γ·R_{t+2} + ... + γ^{n-1}·R_{t+n} + γ^n·V(S_{t+n})
```

**n-step TD update:**

```
V(S_t) = V(S_t) + α·[G_{t:t+n} - V(S_t)]
```

**n-step SARSA:**

```
Q(S_t, A_t) = Q(S_t, A_t) + α·[G_{t:t+n} - Q(S_t, A_t)]

where G_{t:t+n} = Σ_{i=1}^{n} γ^{i-1}·R_{t+i} + γ^n·Q(S_{t+n}, A_{t+n})
```

n controls the bias-variance tradeoff:

- n = 1: TD(0), low variance, high bias (from bootstrapping)
- n → ∞: MC, high variance, zero bias
- Intermediate n is often best in practice

### 2.9 TD(λ) and eligibility traces

Rather than choosing a specific n, TD(λ) averages over all n-step returns using exponential weighting:

```
G^λ_t = (1-λ) · Σ_{n=1}^∞ λ^{n-1} · G_{t:t+n}
```

λ controls the decay:

- λ = 0: TD(0)
- λ = 1: MC

The practical implementation uses **eligibility traces** - a memory mechanism that tracks which states were recently visited and how recently:

```
Algorithm: TD(λ)
For each episode:
    Initialize S
    e(s) = 0 for all s  # eligibility trace

    For each step:
        Take A ~ π(·|S), observe R, S'
        δ = R + γ·V(S') - V(S)  # TD error
        e(S) = e(S) + 1         # accumulating trace

        For all s:
            V(s) = V(s) + α·δ·e(s)
            e(s) = γ·λ·e(s)

        S = S'
```

The eligibility trace e(s) is a decaying memory of state visits. When a TD error occurs, credit is assigned to all recently visited states, weighted by how recently they were visited.

This unifies TD and MC in a single algorithm and often learns faster than either alone.

### 2.10 Full tabular implementation

```python
import numpy as np
from collections import defaultdict
from typing import Callable
import random

class TabularQLearning:
    """Q-learning for discrete state and action spaces."""

    def __init__(
        self,
        n_states: int,
        n_actions: int,
        learning_rate: float = 0.1,
        discount: float = 0.99,
        epsilon: float = 0.1,
        epsilon_decay: float = 0.999,
        min_epsilon: float = 0.01,
    ):
        self.n_actions = n_actions
        self.lr = learning_rate
        self.gamma = discount
        self.epsilon = epsilon
        self.epsilon_decay = epsilon_decay
        self.min_epsilon = min_epsilon

        # Q-table: (n_states, n_actions)
        self.Q = np.zeros((n_states, n_actions))

    def act(self, state: int, training: bool = True) -> int:
        if training and random.random() < self.epsilon:
            return random.randrange(self.n_actions)
        return np.argmax(self.Q[state])

    def update(self, state: int, action: int, reward: float, next_state: int, done: bool):
        target = reward
        if not done:
            target += self.gamma * np.max(self.Q[next_state])

        td_error = target - self.Q[state, action]
        self.Q[state, action] += self.lr * td_error

    def decay_epsilon(self):
        self.epsilon = max(self.min_epsilon, self.epsilon * self.epsilon_decay)

    def get_policy(self) -> np.ndarray:
        return np.argmax(self.Q, axis=1)


def train_tabular_agent(
    env,
    agent: TabularQLearning,
    n_episodes: int = 1000,
    max_steps: int = 200,
    verbose: bool = True,
) -> list[float]:
    """Train a tabular agent and return episode rewards."""
    episode_rewards = []

    for episode in range(n_episodes):
        state = env.reset()
        state_idx = state[0] * env.size + state[1]  # flatten to index
        total_reward = 0

        for step in range(max_steps):
            action = agent.act(state_idx)
            next_state, reward, done, _ = env.step(action)
            next_state_idx = next_state[0] * env.size + next_state[1]

            agent.update(state_idx, action, reward, next_state_idx, done)

            state_idx = next_state_idx
            total_reward += reward

            if done:
                break

        agent.decay_epsilon()
        episode_rewards.append(total_reward)

        if verbose and episode % 100 == 0:
            avg_reward = np.mean(episode_rewards[-100:])
            print(f"Episode {episode:4d} | Avg Reward: {avg_reward:.2f} | Epsilon: {agent.epsilon:.3f}")

    return episode_rewards
```

### Exercise 2: Tabular methods comparison

Implement and compare on a 5×5 gridworld with obstacles:

1. **Value Iteration** (known model) - compute V*and π*
2. **First-visit MC** - learn Q from episodes, report convergence speed
3. **SARSA** - on-policy TD control, test different ε schedules
4. **Q-learning** - off-policy, compare to SARSA
5. **n-step SARSA** - test n = 1, 3, 5, 10, episode-length

For each algorithm:

- Plot the learning curve (cumulative reward per episode, averaged over 10 runs)
- Measure: episodes to reach 90% of optimal, final policy quality
- For Q-learning: measure the overestimation bias (compare Q-values to true Q* from VI)
- Write a paragraph on when you would choose each algorithm

### Project 2: Blackjack and Taxi environments

Implement tabular RL agents for two classic Gymnasium environments:

**Blackjack (discrete state, discrete action):**

- State: player sum (12-21), dealer showing card (1-10), usable ace (yes/no)
- Actions: hit (1), stick (0)
- Implement MC control (on-policy and off-policy versions)
- Compute and visualize V(s) and π(s)
- Compare learning curves between MC, SARSA, and Q-learning

**Taxi (discrete state, discrete action):**

- 500 discrete states, 6 actions
- Passenger pickup and dropoff
- Implement Q-learning, Expected SARSA, and Double Q-learning
- Compare final performance, overestimation bias, and sample efficiency
- Tune hyperparameters using grid search

## Module 3: Value function approximation

Tabular methods do not scale. For problems with continuous states or large discrete state spaces, we need function approximation: represent V(s) or Q(s,a) with a parameterized function (neural network).

### 3.1 The problem with function approximation

Tabular updates are independent: updating Q(s,a) affects only that entry. With function approximation, updating the parameters to improve the estimate at one state may worsen estimates at other states. This is called **interference**.

RL with function approximation is not guaranteed to converge in general. The "deadly triad" of bootstrapping, off-policy learning, and function approximation can cause divergence. But with care (experience replay, target networks, careful learning rates), we can make it work reliably.

### 3.2 Linear function approximation

The simplest approach: represent V(s) as a linear combination of features:

```
V(s; w) = w^T · φ(s) = Σ_i w_i · φ_i(s)
```

where φ(s) is a feature vector and w are learned weights.

The TD(0) update with linear function approximation:

```
w = w + α·[R + γ·w^T·φ(S') - w^T·φ(S)] · φ(S)
```

This is gradient descent on the mean squared TD error. With linear function approximation and on-policy training, TD(0) converges to a near-optimal solution (the TD fixed point, which is within a bounded distance of the true value function).

**Tile coding**: a common hand-crafted feature representation. The state space is divided into overlapping tilings. A state activates one tile per tiling. The feature vector is sparse (mostly zeros, ones for active tiles). Tile coding provides generalization (nearby states share tiles) while maintaining some discrimination.

### 3.3 Neural network value functions

Modern RL uses neural networks for function approximation:

```python
import torch
import torch.nn as nn
import torch.optim as optim

class QNetwork(nn.Module):
    def __init__(self, state_dim: int, action_dim: int, hidden_dim: int = 128):
        super().__init__()
        self.network = nn.Sequential(
            nn.Linear(state_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, action_dim),
        )

    def forward(self, state: torch.Tensor) -> torch.Tensor:
        """Return Q-values for all actions."""
        return self.network(state)
```

### 3.4 Deep Q-Network (DQN)

DQN (Mnih et al., 2013/2015) made deep RL work at scale. It solved the instability problems of combining Q-learning with neural networks using two innovations:

**1. Experience replay**: store transitions (s, a, r, s', done) in a replay buffer. Sample random minibatches for training. This breaks the correlation between consecutive samples and allows reusing data.

**2. Target network**: maintain a separate network Q_target with parameters that are periodically copied from the main Q-network. The TD target uses Q_target instead of Q:

```
y = r + γ·max_a Q_target(s', a)   (if not done)
```

This makes the target more stable - it does not change at every update.

```
Algorithm: DQN
Initialize Q-network Q with random weights θ
Initialize target network Q_target with weights θ_target = θ
Initialize replay buffer D

For episode = 1 to M:
    Initialize state S

    For step = 1 to T:
        Choose action A ~ ε-greedy from Q(S, ·; θ)
        Take A, observe R, S', done
        Store (S, A, R, S', done) in D

        Sample random minibatch of transitions from D

        For each transition:
            y = R (if done)
            y = R + γ·max_a Q_target(S', a; θ_target) (if not done)

        Perform gradient descent on (y - Q(S, A; θ))^2

        Every C steps: θ_target = θ

        S = S'
        If done: break
```

**Full DQN implementation:**

```python
import torch
import torch.nn as nn
import torch.optim as optim
import numpy as np
from collections import deque
import random

class ReplayBuffer:
    def __init__(self, capacity: int = 100_000):
        self.buffer = deque(maxlen=capacity)

    def push(self, state, action, reward, next_state, done):
        self.buffer.append((state, action, reward, next_state, done))

    def sample(self, batch_size: int):
        batch = random.sample(self.buffer, batch_size)
        states, actions, rewards, next_states, dones = zip(*batch)

        return (
            torch.FloatTensor(np.array(states)),
            torch.LongTensor(actions),
            torch.FloatTensor(rewards),
            torch.FloatTensor(np.array(next_states)),
            torch.FloatTensor(dones),
        )

    def __len__(self):
        return len(self.buffer)


class DQN:
    def __init__(
        self,
        state_dim: int,
        action_dim: int,
        hidden_dim: int = 128,
        lr: float = 1e-3,
        gamma: float = 0.99,
        epsilon: float = 1.0,
        epsilon_min: float = 0.01,
        epsilon_decay: float = 0.995,
        buffer_capacity: int = 100_000,
        batch_size: int = 64,
        target_update: int = 100,
    ):
        self.action_dim = action_dim
        self.gamma = gamma
        self.epsilon = epsilon
        self.epsilon_min = epsilon_min
        self.epsilon_decay = epsilon_decay
        self.batch_size = batch_size
        self.target_update = target_update

        self.device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

        # Networks
        self.q_network = QNetwork(state_dim, action_dim, hidden_dim).to(self.device)
        self.target_network = QNetwork(state_dim, action_dim, hidden_dim).to(self.device)
        self.target_network.load_state_dict(self.q_network.state_dict())

        self.optimizer = optim.Adam(self.q_network.parameters(), lr=lr)
        self.replay_buffer = ReplayBuffer(buffer_capacity)

        self.steps = 0

    def act(self, state: np.ndarray, training: bool = True) -> int:
        if training and random.random() < self.epsilon:
            return random.randrange(self.action_dim)

        with torch.no_grad():
            state_tensor = torch.FloatTensor(state).unsqueeze(0).to(self.device)
            q_values = self.q_network(state_tensor)
            return q_values.argmax().item()

    def update(self, state, action, reward, next_state, done):
        self.replay_buffer.push(state, action, reward, next_state, done)

        if len(self.replay_buffer) < self.batch_size:
            return

        self.steps += 1

        # Sample batch
        states, actions, rewards, next_states, dones = self.replay_buffer.sample(self.batch_size)
        states = states.to(self.device)
        actions = actions.to(self.device)
        rewards = rewards.to(self.device)
        next_states = next_states.to(self.device)
        dones = dones.to(self.device)

        # Current Q-values
        q_values = self.q_network(states)
        q_value = q_values.gather(1, actions.unsqueeze(1)).squeeze(1)

        # Target Q-values (no gradient)
        with torch.no_grad():
            next_q_values = self.target_network(next_states)
            max_next_q = next_q_values.max(dim=1)[0]
            target = rewards + self.gamma * max_next_q * (1 - dones)

        # Loss and update
        loss = nn.MSELoss()(q_value, target)

        self.optimizer.zero_grad()
        loss.backward()
        # Gradient clipping (stabilizes training)
        torch.nn.utils.clip_grad_norm_(self.q_network.parameters(), 1.0)
        self.optimizer.step()

        # Update target network
        if self.steps % self.target_update == 0:
            self.target_network.load_state_dict(self.q_network.state_dict())

        # Decay epsilon
        self.epsilon = max(self.epsilon_min, self.epsilon * self.epsilon_decay)
```

### 3.5 DQN improvements

The original DQN has been improved substantially. Here are the most important enhancements, which together form what is sometimes called "Rainbow DQN":

**Double DQN**: use the online network to select the action and the target network to evaluate it. Addresses overestimation bias.

```python
with torch.no_grad():
    # Action selection by online network
    next_actions = self.q_network(next_states).argmax(dim=1, keepdim=True)
    # Action evaluation by target network
    next_q_values = self.target_network(next_states).gather(1, next_actions).squeeze(1)
    target = rewards + self.gamma * next_q_values * (1 - dones)
```

**Dueling DQN**: split the Q-network into two streams - V(s) (state value) and A(s,a) (advantage of each action). Combine them as:

```
Q(s,a) = V(s) + A(s,a) - mean_a A(s,a)
```

The subtraction of the mean advantage improves identifiability and the dueling architecture learns which states are valuable regardless of action.

```python
class DuelingQNetwork(nn.Module):
    def __init__(self, state_dim, action_dim, hidden_dim=128):
        super().__init__()
        self.features = nn.Sequential(
            nn.Linear(state_dim, hidden_dim),
            nn.ReLU(),
        )
        self.value_stream = nn.Sequential(
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, 1),
        )
        self.advantage_stream = nn.Sequential(
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, action_dim),
        )

    def forward(self, state):
        features = self.features(state)
        value = self.value_stream(features)
        advantage = self.advantage_stream(features)
        # Q = V + A - mean(A)
        return value + advantage - advantage.mean(dim=1, keepdim=True)
```

**Prioritized Experience Replay**: sample transitions with higher TD error more frequently. This focuses learning on surprising or informative transitions.

The probability of sampling transition i:

```
P(i) = p_i^α / Σ_k p_k^α

where p_i = |δ_i| + ε  (proportional prioritization)
```

Importance sampling weights correct for the non-uniform sampling:

```
w_i = (N · P(i))^{-β}
```

**Multi-step returns**: use n-step returns as in tabular methods:

```
y = Σ_{k=0}^{n-1} γ^k·R_{t+k} + γ^n·max_a Q_target(S_{t+n}, a)
```

**Noisy Networks**: replace ε-greedy exploration with parametric noise added to the network weights. The network learns how much to explore.

**Distributional RL (C51)**: instead of predicting the expected return, predict the full distribution of returns. This captures uncertainty and multimodality.

### 3.6 Training loop

```python
def train_dqn(env, agent: DQN, n_episodes: int = 1000, max_steps: int = 500):
    """Train DQN agent on an environment."""
    episode_rewards = []

    for episode in range(n_episodes):
        state, _ = env.reset()
        total_reward = 0

        for step in range(max_steps):
            action = agent.act(state)
            next_state, reward, terminated, truncated, _ = env.step(action)
            done = terminated or truncated

            agent.update(state, action, reward, next_state, done)

            state = next_state
            total_reward += reward

            if done:
                break

        episode_rewards.append(total_reward)

        if episode % 20 == 0:
            avg_reward = np.mean(episode_rewards[-20:])
            print(f"Episode {episode:4d} | Avg Reward: {avg_reward:.2f} | "
                  f"Epsilon: {agent.epsilon:.3f} | Buffer: {len(agent.replay_buffer)}")

    return episode_rewards
```

### Exercise 3: DQN on CartPole and LunarLander

Implement and train DQN on two environments:

**CartPole-v1:**

- Train vanilla DQN. Does it solve the task (average reward > 195 over 100 episodes)?
- Compare: with and without target network, with and without experience replay
- Vary replay buffer size and batch size. What patterns do you see?
- Plot: episode reward over time, Q-value estimates over time

**LunarLander-v3:**

- Train DQN with the improvements above (Double DQN, Dueling, Prioritized Replay)
- Which individual improvement helps most?
- Implement n-step returns (n=3). Does it help?
- Analyze: when does the agent crash? When does it hover? What is it learning?

### Project 3: Atari DQN

Implement a DQN that learns to play Atari games (Pong, Breakout, or Space Invaders).

Use the standard Atari preprocessing from the DQN paper:

- Grayscale conversion
- Frame stacking (4 frames)
- Frame skipping (repeat action for 4 frames)
- Reward clipping (-1, 0, +1)
- Resize to 84×84

**Architecture:** CNN + fully connected layers.

```python
class AtariQNetwork(nn.Module):
    def __init__(self, action_dim: int):
        super().__init__()
        self.conv = nn.Sequential(
            nn.Conv2d(4, 32, 8, stride=4),
            nn.ReLU(),
            nn.Conv2d(32, 64, 4, stride=2),
            nn.ReLU(),
            nn.Conv2d(64, 64, 3, stride=1),
            nn.ReLU(),
        )
        self.fc = nn.Sequential(
            nn.Linear(64 * 7 * 7, 512),
            nn.ReLU(),
            nn.Linear(512, action_dim),
        )

    def forward(self, x):
        x = self.conv(x)
        x = x.view(x.size(0), -1)
        return self.fc(x)
```

**Requirements:**

- Double DQN + Dueling architecture
- Prioritized experience replay
- n-step returns (n=3)
- Train for 10M frames on Pong
- Plot learning curve and evaluate against the built-in bot
- Record and save a video of the trained agent playing

## Module 4: Policy gradient methods

Value-based methods learn Q and act greedily. Policy gradient methods parameterize and optimize the policy directly.

### 4.1 Why policy gradients

**Advantages over value-based methods:**

- Can learn stochastic policies (necessary for games like rock-paper-scissors)
- Naturally handle continuous action spaces (output distribution parameters, not argmax)
- Often more stable (smooth policy updates vs. potentially abrupt changes in argmax)
- The policy can be simpler than the value function (e.g., a linear policy for a complex value landscape)

**Disadvantages:**

- Higher variance (need many samples for accurate gradient estimates)
- Typically less sample-efficient
- Can converge to local optima

### 4.2 The policy gradient theorem

The objective: maximize expected return from the start state (or average over states).

```
J(θ) = E_{τ ~ π_θ}[Σ_t γ^t · R_t]
```

where τ is a trajectory sampled from policy π_θ.

The policy gradient theorem (Sutton et al., 1999) gives the gradient:

```
∇_θ J(θ) = E_{τ ~ π_θ}[Σ_t ∇_θ log π_θ(A_t|S_t) · Ψ_t]
```

where Ψ_t is a measure of "how good" the action was. Different choices of Ψ_t give different algorithms:

| Ψ_t | Algorithm |
|-----|-----------|
| G_t (full return) | REINFORCE |
| G_t - b(S_t) | REINFORCE with baseline |
| Q^π(S_t, A_t) | Policy gradient (true Q) |
| Q^π(S_t, A_t) - V^π(S_t) | Advantage actor-critic (A2C) |
| Σ_{k=0}^{∞} γ^k · δ_{t+k} | TD(λ) actor-critic |

### 4.3 REINFORCE

The simplest policy gradient algorithm:

```
Algorithm: REINFORCE
Initialize policy parameters θ

For each episode:
    Generate trajectory τ = (S_0, A_0, R_1, ..., S_T) using π_θ
    For each step t in τ:
        G_t = return from step t
        θ = θ + α · γ^t · G_t · ∇_θ log π_θ(A_t | S_t)
```

The update increases the probability of actions that led to high returns and decreases the probability of actions that led to low returns.

REINFORCE is unbiased but has very high variance. In practice, we always use a baseline.

**REINFORCE with baseline:**

```
θ = θ + α · γ^t · (G_t - b(S_t)) · ∇_θ log π_θ(A_t | S_t)
```

where b(S_t) is a learned state-value function V(S_t). The baseline reduces variance without adding bias (because E[∇_θ log π · b(S)] = 0).

### 4.4 Actor-critic methods

Actor-critic methods combine policy gradient (the actor) with value function approximation (the critic).

**The actor** π_θ(a|s) is the policy. It selects actions.
**The critic** V_ω(s) or Q_ω(s,a) evaluates the actor's choices. It provides the Ψ_t signal.

**A2C (Advantage Actor-Critic):**

```
Algorithm: A2C (online version)
Initialize actor π_θ, critic V_ω

For each episode:
    For each step:
        Take action A ~ π_θ(·|S)
        Observe R, S', done

        δ = R + γ·V_ω(S')·(1-done) - V_ω(S)   # TD error
        # Advantage = TD error (unbiased estimate of A^π)

        # Critic update
        ω = ω + α_ω · δ · ∇_ω V_ω(S)

        # Actor update
        θ = θ + α_θ · δ · ∇_θ log π_θ(A|S)

        S = S'
```

The TD error δ is an unbiased estimate of the advantage function A^π(S,A). The actor uses it to determine which actions were better or worse than expected.

### 4.5 A2C with multiple workers (A3C)

A3C runs multiple agents in parallel environment copies. Each worker accumulates gradients locally, then applies them to shared global parameters asynchronously.

```
Algorithm: A3C (worker)
Initialize global actor θ, global critic ω
For each worker:
    Initialize local actor θ' = θ, local critic ω' = ω
    Repeat:
        Reset gradients: dθ = 0, dω = 0
        Sync: θ' = θ, ω' = ω
        Generate n steps of experience using π_{θ'}

        For each step:
            If terminal: R = 0, else: R = V_{ω'}(S)

        For each step in reverse:
            R = reward + γ·R
            dθ = dθ + ∇_{θ'} log π_{θ'}(A|S) · (R - V_{ω'}(S))
            dω = dω + ∂(R - V_{ω'}(S))^2 / ∂ω'

        Update global θ using dθ, ω using dω (asynchronously)
```

The key innovation: multiple workers stabilize training by decorrelating samples. No replay buffer needed.

### 4.6 Proximal Policy Optimization (PPO)

PPO is the most widely used policy gradient algorithm. It addresses the core instability of policy gradients: a step that is too large can destroy the policy.

**The problem with vanilla policy gradients:**

The policy gradient is a first-order approximation. The actual improvement is only guaranteed within a small trust region. Taking a step that is too large can cause catastrophic collapse (the "policy collapse" problem where the agent suddenly performs at chance level and never recovers).

**PPO's solution: clipped surrogate objective**

Define the probability ratio:

```
r_t(θ) = π_θ(A_t|S_t) / π_{θ_old}(A_t|S_t)
```

This measures how much the new policy differs from the old one at each action.

The PPO objective:

```
L^{CLIP}(θ) = E_t[min(r_t(θ)·A_t, clip(r_t(θ), 1-ε, 1+ε)·A_t)]
```

The clipping prevents the policy from changing too much in a single update:

- If the advantage is positive (good action), the ratio is clipped at 1+ε (don't increase probability too much)
- If the advantage is negative (bad action), the ratio is clipped at 1-ε (don't decrease probability too much)

Typical value: ε = 0.2. This means the policy cannot change by more than a factor of 1.2 per update.

**Full PPO algorithm:**

```python
class PPO:
    def __init__(
        self,
        state_dim: int,
        action_dim: int,
        hidden_dim: int = 64,
        lr: float = 3e-4,
        gamma: float = 0.99,
        gae_lambda: float = 0.95,
        clip_epsilon: float = 0.2,
        value_coef: float = 0.5,
        entropy_coef: float = 0.01,
        ppo_epochs: int = 10,
        batch_size: int = 64,
    ):
        self.gamma = gamma
        self.gae_lambda = gae_lambda
        self.clip_epsilon = clip_epsilon
        self.value_coef = value_coef
        self.entropy_coef = entropy_coef
        self.ppo_epochs = ppo_epochs
        self.batch_size = batch_size

        self.device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

        # Actor-critic network (shared body, separate heads)
        self.ac_network = ActorCritic(state_dim, action_dim, hidden_dim).to(self.device)
        self.optimizer = optim.Adam(self.ac_network.parameters(), lr=lr)

    def act(self, state: np.ndarray):
        with torch.no_grad():
            state_tensor = torch.FloatTensor(state).unsqueeze(0).to(self.device)
            action_probs, _ = self.ac_network(state_tensor)
            dist = torch.distributions.Categorical(action_probs)
            action = dist.sample()
            log_prob = dist.log_prob(action)
            return action.item(), log_prob.item()

    def compute_gae(self, rewards, values, dones):
        """Generalized Advantage Estimation."""
        advantages = []
        gae = 0
        next_value = 0

        for t in reversed(range(len(rewards))):
            if t == len(rewards) - 1:
                next_value = 0
            else:
                next_value = values[t + 1]

            delta = rewards[t] + self.gamma * next_value * (1 - dones[t]) - values[t]
            gae = delta + self.gamma * self.gae_lambda * (1 - dones[t]) * gae
            advantages.insert(0, gae)

        returns = [adv + val for adv, val in zip(advantages, values)]
        return advantages, returns

    def update(self, states, actions, log_probs_old, rewards, dones):
        states = torch.FloatTensor(np.array(states)).to(self.device)
        actions = torch.LongTensor(actions).to(self.device)
        log_probs_old = torch.FloatTensor(log_probs_old).to(self.device)

        # Compute values from current network
        with torch.no_grad():
            _, values = self.ac_network(states)
            values = values.squeeze().cpu().numpy()

        # GAE
        advantages, returns = self.compute_gae(rewards, values, dones)
        advantages = torch.FloatTensor(advantages).to(self.device)
        returns = torch.FloatTensor(returns).to(self.device)

        # Normalize advantages (stabilizes training)
        advantages = (advantages - advantages.mean()) / (advantages.std() + 1e-8)

        # PPO update epochs
        dataset_size = len(states)
        indices = np.arange(dataset_size)

        for _ in range(self.ppo_epochs):
            np.random.shuffle(indices)

            for start in range(0, dataset_size, self.batch_size):
                batch_indices = indices[start:start + self.batch_size]

                batch_states = states[batch_indices]
                batch_actions = actions[batch_indices]
                batch_log_probs_old = log_probs_old[batch_indices]
                batch_advantages = advantages[batch_indices]
                batch_returns = returns[batch_indices]

                # Current policy
                action_probs, values = self.ac_network(batch_states)
                dist = torch.distributions.Categorical(action_probs)
                log_probs = dist.log_prob(batch_actions)
                entropy = dist.entropy().mean()

                # Ratio
                ratio = (log_probs - batch_log_probs_old).exp()

                # Clipped objective
                surr1 = ratio * batch_advantages
                surr2 = torch.clamp(ratio, 1 - self.clip_epsilon, 1 + self.clip_epsilon) * batch_advantages
                policy_loss = -torch.min(surr1, surr2).mean()

                # Value loss
                value_loss = nn.MSELoss()(values.squeeze(), batch_returns)

                # Total loss
                loss = policy_loss + self.value_coef * value_loss - self.entropy_coef * entropy

                self.optimizer.zero_grad()
                loss.backward()
                torch.nn.utils.clip_grad_norm_(self.ac_network.parameters(), 0.5)
                self.optimizer.step()
```

### 4.7 Generalized Advantage Estimation (GAE)

GAE (Schulman et al., 2016) provides a way to control the bias-variance tradeoff in advantage estimation:

```
A^{GAE(γ,λ)}_t = Σ_{k=0}^{∞} (γλ)^k · δ_{t+k}
```

where δ_t = R_{t+1} + γ·V(S_{t+1}) - V(S_t) is the TD error.

λ controls the tradeoff:

- λ = 0: A_t = δ_t (TD residual, low variance, biased)
- λ = 1: A_t = Σ γ^k · δ_{t+k} = G_t - V(S_t) (MC advantage, unbiased, high variance)

In practice, λ ≈ 0.95 works well across many environments.

### 4.8 Actor-critic network architecture

```python
class ActorCritic(nn.Module):
    """Shared body, separate heads for policy and value."""

    def __init__(self, state_dim: int, action_dim: int, hidden_dim: int = 64):
        super().__init__()
        self.shared = nn.Sequential(
            nn.Linear(state_dim, hidden_dim),
            nn.Tanh(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.Tanh(),
        )
        self.actor = nn.Sequential(
            nn.Linear(hidden_dim, action_dim),
            nn.Softmax(dim=-1),
        )
        self.critic = nn.Linear(hidden_dim, 1)

    def forward(self, state):
        features = self.shared(state)
        action_probs = self.actor(features)
        value = self.critic(features)
        return action_probs, value
```

The shared body learns features useful for both acting and evaluating. The separate heads allow the policy and value function to diverge when needed.

For continuous action spaces, the actor outputs parameters of a distribution (typically mean and log-standard-deviation of a Gaussian):

```python
class ContinuousActorCritic(nn.Module):
    def __init__(self, state_dim, action_dim, hidden_dim=256):
        super().__init__()
        self.shared = nn.Sequential(
            nn.Linear(state_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
        )
        self.mean = nn.Linear(hidden_dim, action_dim)
        self.log_std = nn.Parameter(torch.zeros(action_dim))  # state-independent
        self.critic = nn.Linear(hidden_dim, 1)

    def forward(self, state):
        features = self.shared(state)
        mean = self.mean(features)
        std = self.log_std.exp().expand_as(mean)
        value = self.critic(features)
        return mean, std, value

    def get_action(self, state):
        mean, std, _ = self(state)
        dist = torch.distributions.Normal(mean, std)
        action = dist.sample()
        log_prob = dist.log_prob(action).sum(dim=-1)
        return action, log_prob
```

### Exercise 4: Policy gradient comparison

Implement and compare on LunarLander-v2 and BipedalWalker-v3 (continuous):

1. **REINFORCE with baseline**
2. **A2C** (online, n-step variant)
3. **PPO** (with GAE)

For each:

- Plot learning curves (mean + std over 5 seeds)
- Measure: sample efficiency (steps to reach threshold), wall-clock time
- Analyze: policy entropy over time (is the agent becoming more deterministic?)
- For PPO: ablate clipping - train with ε = 0 (no clipping), 0.1, 0.2, 0.5

### Project 4: Continuous control with PPO

Train PPO on MuJoCo environments via Gymnasium/MuJoCo or Brax.

**Environments:** Hopper, HalfCheetah, Walker2d, Ant

**Requirements:**

- Implement PPO from scratch (do not use an RL library)
- Continuous action space (Gaussian policy)
- GAE for advantage estimation
- Multiple parallel environments for sample collection
- Hyperparameter tuning (learning rate, clip ε, GAE λ, entropy coefficient)
- Learning curve plots for each environment
- Save and visualize trained policies

## Module 5: Advanced algorithms

### 5.1 Soft Actor-Critic (SAC)

SAC is the standard for continuous control. It maximizes both expected return and policy entropy:

```
J(θ) = Σ_t E_{(S_t, A_t) ~ ρ_{π_θ}}[R(S_t, A_t) + α·H(π_θ(·|S_t))]
```

The entropy term α·H(π(·|s)) encourages exploration. α is learned automatically (auto-tuning).

**Key features of SAC:**

- Off-policy (uses replay buffer, like DQN)
- Maximum entropy (stochastic policy, explores naturally)
- Actor-critic architecture
- Two Q-networks (reduce overestimation) + two target Q-networks
- Automatic entropy temperature tuning

**SAC pseudocode:**

```
Initialize actor π_θ, critics Q_φ1, Q_φ2, target critics Q_φ1', Q_φ2'
Initialize replay buffer D, entropy temperature α

For each step:
    Collect (s, a, r, s', done) using π_θ, store in D

    Sample batch from D

    # Critic update
    a' ~ π_θ(·|s'), with reparameterization trick
    y = r + γ·(1-done)·(min(Q_φ1'(s',a'), Q_φ2'(s',a')) - α·log π_θ(a'|s'))
    Update Q_φ1, Q_φ2 to minimize (Q(s,a) - y)^2

    # Actor update
    a ~ π_θ(·|s), with reparameterization
    Update θ to maximize min(Q_φ1(s,a), Q_φ2(s,a)) - α·log π_θ(a|s)

    # Temperature update
    Update α so entropy ≈ target entropy

    # Target networks
    Soft update: φ_i' = τ·φ_i + (1-τ)·φ_i'
```

**Reparameterization trick**: instead of sampling a directly, sample noise ξ ~ N(0,1) and compute a = f_θ(ξ, s) = μ_θ(s) + σ_θ(s)·ξ. This makes a differentiable function of θ, enabling the actor gradient to flow through the Q-network.

### 5.2 Twin Delayed DDPG (TD3)

TD3 addresses three failure modes of DDPG (an earlier continuous-control algorithm):

1. **Overestimation bias**: use two critics, take the minimum (like Double Q-learning)
2. **Policy instability**: update the policy less frequently than the critics
3. **Overfitting to Q-function errors**: add noise to the target action (target policy smoothing)

```
# Target action with noise
a' = π_θ'(s') + clip(ε, -c, c)  # ε ~ N(0, σ)

# Target value using minimum of two critics
y = r + γ·(1-done)·min(Q_φ1'(s',a'), Q_φ2'(s',a'))

# Update critics every step, actor every d steps (d=2 typical)
```

TD3 is simpler than SAC and often competitive. SAC's entropy regularization makes it more robust to different environments.

### 5.3 Model-based RL

Model-based methods learn a model of the environment (P and R) from experience, then use it for planning or generating simulated experience.

**Dyna-Q**: the classic model-based approach.

```
Algorithm: Dyna-Q
Initialize Q(s,a) = 0 for all s,a
Initialize model M(s,a) = (s', r) for all s,a

For each episode:
    S = initial state
    For each step:
        A = ε-greedy(S, Q)
        Take A, observe R, S'
        Q(S,A) = Q(S,A) + α·[R + γ·max_a Q(S',a) - Q(S,A)]

        # Learn model
        M(S,A) = (S', R)

        # Planning: n simulated updates
        For i = 1 to n:
            S_sim = random previously observed state
            A_sim = random action previously taken in S_sim
            S'_sim, R_sim = M(S_sim, A_sim)
            Q(S_sim, A_sim) = Q(S_sim, A_sim) + α·[R_sim + γ·max_a Q(S'_sim, a) - Q(S_sim, A_sim)]

        S = S'
```

The planning step applies Q-learning updates to simulated experience from the learned model. This makes learning dramatically more sample-efficient.

**Modern model-based approaches:**

- Learn a neural network dynamics model
- Use it to generate "imagined" rollouts
- Train the policy on a mix of real and simulated data
- Examples: MBPO (Model-Based Policy Optimization), Dreamer, MuZero

### 5.4 Monte Carlo Tree Search (MCTS)

MCTS is a planning algorithm used in AlphaGo, AlphaZero, and MuZero. It builds a search tree, focusing computation on promising branches.

**The four steps of MCTS:**

```
For each simulation:
    1. Selection: start from root, select actions using UCB
       UCB(s,a) = Q(s,a) + c·sqrt(log(N(s)) / N(s,a))
       where N(s) is visit count of state, N(s,a) is visit count of action

    2. Expansion: when a leaf node is reached, add its children

    3. Simulation: estimate the value of the new node
       (in AlphaZero: use neural network; in classic MCTS: random rollout)

    4. Backpropagation: update Q and N for all nodes on the path
```

After the search budget is exhausted, select the action with the most visits (or highest Q) at the root.

### 5.5 Distributional RL

Standard RL estimates the expected return E[G]. Distributional RL estimates the full distribution of returns Z(s,a).

**Why distributions matter:**

- Captures uncertainty (risk-sensitive behavior becomes possible)
- Multimodal returns are common (succeed vs. fail, different strategies)
- Richer learning signal

**C51 algorithm:**

- Discretize returns into N atoms (e.g., 51 atoms from V_min to V_max)
- Learn the probability of each atom
- The Bellman equation becomes a distributional update (projecting the target distribution onto the support)

**QR-DQN / IQN**: use quantile regression instead of fixed atoms. More flexible representation. IQN (Implicit Quantile Networks) learns a continuous mapping from quantile τ to quantile value, representing the full inverse CDF.

### Exercise 5: Advanced algorithm implementation

Implement and compare on MuJoCo continuous control tasks:

1. **PPO** (from Module 4, as baseline)
2. **TD3**
3. **SAC** (with auto-tuning α)

For each algorithm:

- Train on HalfCheetah-v4 and Walker2d-v4
- Plot learning curves (5 seeds each)
- Measure: final performance, sample efficiency, wall-clock time
- Tune hyperparameters using a systematic approach (grid search or Optuna)
- Write a comparison: when would you use each algorithm?

### Project 5: MuJoCo locomotion with model-based RL

Implement a model-based RL algorithm (MBPO or a simplified Dyna-style approach) for continuous control.

**Components:**

- Ensemble of dynamics models (probabilistic neural networks, predict Δs)
- Model predictive control or random-sampling shooting for planning
- Compare to model-free SAC on sample efficiency

**Requirements:**

- Train on Hopper, Walker2d, or HalfCheetah
- Measure: real environment steps to reach threshold performance
- Compare: model-based vs. model-free sample efficiency
- Analyze: where does the learned model make prediction errors?

## Module 6: Deep RL in practice

### 6.1 Debugging RL agents

RL is notoriously hard to debug. Common failure modes and their symptoms:

**The agent does not learn at all:**

- Reward scale is wrong (try clipping or standardizing rewards)
- Learning rate is too high or too low
- Network is too small or too large
- The agent is not exploring (ε too low, entropy coefficient too small)
- Bug in the environment or the algorithm implementation

**The agent learns then collapses:**

- Learning rate is too high (policy oscillates)
- Replay buffer is too small (overfitting to recent data)
- Catastrophic forgetting in the Q-network

**The agent learns but plateaus early:**

- Insufficient exploration
- Reward function is misaligned (agent found a local optimum)
- Network capacity is insufficient

**Debugging workflow:**

1. **Simplify**: test on a trivial version of the problem (e.g., reduce gridworld size to 2×2)
2. **Overfit**: can the agent memorize a single trajectory?
3. **Monitor**: episode reward, TD error, Q-value estimates, policy entropy, gradient norms
4. **Visualize**: state visitation heatmaps, action distributions, value function landscape
5. **Random seeds**: run with 5+ seeds. If performance varies wildly, the algorithm is unstable

### 6.2 Hyperparameter tuning

RL is sensitive to hyperparameters. The important ones, roughly in order:

1. **Learning rate** - affects everything. Start with 3e-4 for Adam.
2. **Discount factor γ** - controls planning horizon
3. **Network architecture** - width, depth, activation functions
4. **Replay buffer size** (off-policy) - bigger is usually better
5. **Batch size** - 64-256 for DQN; 64-2048 for PPO
6. **Target network update frequency** (DQN) or PPO epochs
7. **Exploration parameters** - ε schedule, entropy coefficient
8. **GAE λ** (policy gradients)

Approaches:

- **Grid search**: expensive but thorough for 2-3 parameters
- **Random search**: more efficient in high dimensions
- **Population-based training**: evolves hyperparameters during training
- **Optuna / Bayesian optimization**: sample-efficient

### 6.3 Reward engineering

The reward function is the only communication channel between you and the agent. It is the most important design choice.

**Principles:**

- Reward the outcome, not the method (unless you specifically want a particular method)
- Keep rewards dense enough to provide learning signal (but beware of unintended shortcuts)
- Avoid large sparse rewards that require many steps of random exploration to discover
- If you need to shape rewards, do it explicitly and be aware of the biases you are introducing

**Reward shaping:**

Adding a potential-based shaping function F(s, s') = γ·Φ(s') - Φ(s) does not change the optimal policy (Ng et al., 1999). This is the only form of reward shaping with this guarantee.

In practice, adding a heuristic reward that roughly captures progress often helps:

```
R(s,a,s') = R_original(s,a,s') + R_shaped(s,a,s')
```

Examples:

- Robotics: alive bonus, forward progress
- Games: score, distance to goal (with caution)
- Navigation: negative distance to goal

Be aware that reward shaping can create unintended local optima. An agent might learn to maximize the shaping reward while ignoring the true objective.

### 6.4 Domain randomization

When transferring from simulation to reality, randomize simulation parameters so the policy learns to be robust:

```python
def randomize_physics(env):
    env.gravity = np.random.uniform(8.0, 12.0)       # nominal 9.81
    env.friction = np.random.uniform(0.5, 1.5)
    env.mass_scale = np.random.uniform(0.8, 1.2)
    env.actuator_noise = np.random.uniform(0.0, 0.1)
```

The policy learns to handle variation in dynamics, which transfers better to the real world where the exact parameters are unknown.

### 6.5 Multi-agent RL

When multiple agents learn simultaneously, the environment becomes non-stationary from each agent's perspective. Standard single-agent algorithms can fail.

**Approaches:**

- **Independent learners**: each agent runs its own algorithm, treats others as part of the environment. Simple but unstable.
- **Centralized training, decentralized execution**: during training, critics can observe all agents' actions and states. During execution, each agent uses only local observations. (MADDPG, QMIX)
- **Self-play**: agents play against themselves or past versions. Used in AlphaGo, OpenAI Five.

### Exercise 6: Debugging and tuning challenge

Take a "broken" RL implementation and fix it. I provide a DQN or PPO implementation with 3-5 bugs (wrong discount application, incorrect target network update, missing gradient clipping, etc.) and poorly chosen hyperparameters.

Your task:

1. Identify the bugs (by reading code and observing training behavior)
2. Fix them
3. Tune hyperparameters to achieve specified performance on CartPole/LunarLander
4. Document each bug: symptoms, root cause, fix

### Project 6: Procgen or Minigrid

Train an RL agent on procedurally generated environments (Procgen) or grid-based tasks (Minigrid).

**Procgen**: procedurally generated 2D games. Tests generalization (the agent sees new levels at test time).

**Requirements:**

- CNN-based PPO
- Train on multiple levels simultaneously
- Evaluate on held-out levels
- Measure: training performance vs. test performance (generalization gap)
- Implement and compare data augmentation techniques for improving generalization

## Module 7: Advanced topics

### 7.1 Offline RL

Offline (batch) RL learns from a fixed dataset of experience without environment interaction. This is crucial for applications where exploration is expensive or dangerous (healthcare, robotics, recommendation).

**The challenge**: distribution shift. The policy may choose actions not represented in the dataset, leading to overconfident Q-value estimates.

**Key algorithms:**

- **CQL (Conservative Q-Learning)**: penalize Q-values for out-of-distribution actions
- **BCQ (Batch-Constrained Q-learning)**: constrain the policy to stay near the data distribution
- **IQL (Implicit Q-Learning)**: learn expectile regression of the value function, avoiding querying out-of-sample actions
- **Decision Transformer**: treat RL as sequence modeling (predict actions given desired returns, like a language model)

### 7.2 Inverse RL

Instead of learning from reward, learn from expert demonstrations. Infer the reward function that the expert is optimizing, then use it to train a policy.

**Key algorithms:**

- **Behavioral cloning**: supervised learning on (state, action) pairs. Simple but compounds errors.
- **GAIL (Generative Adversarial Imitation Learning)**: discriminator learns to distinguish expert from agent; agent learns to fool discriminator.
- **AIRL (Adversarial Inverse RL)**: recovers a reward function that is robust to dynamics changes.

### 7.3 Hierarchical RL

Decompose complex tasks into subtasks. A high-level policy selects goals or sub-policies. Low-level policies execute them.

**Key approaches:**

- **Options framework**: define temporally extended actions (options) with initiation sets, internal policies, and termination conditions
- **Goal-conditioned policies**: π(a|s, g) - the policy takes a goal as input
- **Hindsight Experience Replay (HER)**: when the agent fails to reach the intended goal, relabel the episode as if the achieved state was the goal. Dramatically improves sample efficiency for sparse-reward goal-reaching tasks.

### 7.4 Meta-RL

Learn to learn. Train an agent on a distribution of tasks so that it can adapt to new tasks with few samples.

**Key approaches:**

- **RL²**: use an RNN policy whose hidden state remembers the task from experience
- **MAML (Model-Agnostic Meta-Learning)**: find parameters that can be fine-tuned quickly on new tasks
- **PEARL**: learn a latent representation of the task from experience, condition the policy on this latent

### 7.5 Curiosity and intrinsic motivation

When external rewards are sparse, add intrinsic rewards for exploration:

- **Curiosity (ICM)**: reward the agent for reaching states where a dynamics model predicts poorly (novelty)
- **Random Network Distillation (RND)**: reward states where a predictor network disagrees with a fixed random target network (novelty)
- **Diversity**: reward the agent for visiting diverse states (entropy maximization over state distribution)

### Exercise 7: Imitation learning and offline RL

1. **Behavioral cloning**: train an expert policy using PPO on a simple task, collect demonstrations, train a BC agent. Where does it fail? Implement DAGGER (interactive expert correction) and compare.

2. **Offline RL**: use D4RL datasets. Train CQL on a dataset of mixed-quality trajectories. Compare to behavioral cloning. Under what conditions does CQL outperform BC?

### Project 7: Goal-conditioned RL with HER

Train a goal-conditioned agent for a robotic manipulation task (FetchReach, FetchPush, or FetchPickAndPlace from Gymnasium-Robotics).

**Requirements:**

- Implement DDPG or SAC with HER
- Goal-conditioned policy and Q-function
- HER relabeling strategy (future, episode, random)
- Compare: standard DDPG/SAC vs. DDPG/SAC + HER
- Analyze: does the agent learn to reach goals it never saw during training?

## Capstone project

Build and train an RL agent for a challenging continuous control or game-playing task. You choose the domain. Some options:

**Option A: Robotics (simulated)**

- Environment: Gymnasium-Robotics (FetchPickAndPlace, HandManipulate)
- Algorithm: SAC + HER or PPO
- Goal: solve the task with reasonable sample efficiency
- Stretch: domain randomization, sim-to-real considerations

**Option B: Strategy game**

- Environment: a simplified RTS or strategy game (MicroRTS, Neural MMO)
- Algorithm: PPO with self-play or population-based training
- Goal: train an agent that beats scripted opponents
- Stretch: league training (like AlphaStar)

**Option C: Custom environment**

- Build your own environment for a problem you care about
- Implement 3+ algorithms, compare thoroughly
- Document: problem formulation, algorithm design, results, lessons learned

**Requirements for all options:**

- Implement the core algorithm yourself (do not use RLlib or stable-baselines for the algorithm - gym is fine for environments)
- Systematic hyperparameter tuning
- Training curves with error bars (5+ random seeds)
- Ablation study: which components matter?
- Video of trained agent
- Written report: problem statement, algorithm description, results, analysis, failure modes

## Resources

**Textbooks:**

- Sutton & Barto, "Reinforcement Learning: An Introduction" (2nd edition) - the canonical text. Free online at incompleteideas.net.
- Bertsekas, "Reinforcement Learning and Optimal Control" - rigorous mathematical treatment
- Wiering & van Otterlo, "Reinforcement Learning: State-of-the-Art"

**Online courses:**

- David Silver's UCL Course (YouTube) - classic lecture series
- UC Berkeley CS 285 (Sergey Levine) - modern deep RL focus
- Spinning Up (OpenAI) - practical implementations and tutorials
- HuggingFace Deep RL Course - hands-on with modern libraries

**Key papers:**

- "Playing Atari with Deep Reinforcement Learning" (Mnih et al., 2013) - DQN
- "Human-level control through deep reinforcement learning" (Mnih et al., 2015) - DQN in Nature
- "Asynchronous Methods for Deep RL" (Mnih et al., 2016) - A3C
- "Proximal Policy Optimization Algorithms" (Schulman et al., 2017) - PPO
- "Soft Actor-Critic" (Haarnoja et al., 2018) - SAC
- "Addressing Function Approximation Error in Actor-Critic Methods" (Fujimoto et al., 2018) - TD3
- "Mastering Chess and Shogi by Self-Play" (Silver et al., 2017) - AlphaZero
- "Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model" (Schrittwieser et al., 2019) - MuZero

**Libraries:**

- Gymnasium - environment interface
- Brax - fast physics simulation in JAX
- CleanRL - single-file implementations of deep RL algorithms
- Stable-Baselines3 - well-tested implementations (use for comparison, not for learning)
- RLlib - distributed RL
- Minigrid / Procgen - procedurally generated environments
- D4RL - offline RL datasets
