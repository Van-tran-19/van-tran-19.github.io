---
title: "Reinforcement Learning: Markov Decision Processes, Dynamic Programming, and Q-Learning"
date: 2026-12-15 18:00:00 +0100
categories: [MachineLearning, ReinforcementLearning]
tags: [ReinforcementLearning, MDP, MarkovProperty, BellmanEquation, DynamicProgramming, QLearning, SARSA, TemporalDifference]
toc: true
math: true
---
# Reinforcement Learning and Decision Processes

During this new project, we continue studying RL using the fishing game. As a reminder, the fishing game is just a game where every day at sea started, the total catch depended only on the choice of the fishing spot. In this project, a choice also changes the situation that follows: where the boat is, and how much of the day is left. We will study how to plan the rules of the game are known and how to learn when they are not. 

## Objectives

By executing this project, I will be able to describe a sequential decision problem with states, actions and rewards, compute the best plan when the model of environment is known, learn a policy from interaction alone, with Q-learning. Explain the effect of exploration and of the rules of the game on what an agent learns. 

### The new game setup

In this new version, the rules and the overall setup change. The bay is now a 5 × 5 grid with a harbor and five fishing spots. The boat no longer jumps to a given chosen spot. Instead, it has to sail there. Starting at the harbor at 6:00, a day at sea lasts 12 hours. Every hour, the boat either moves one cell (north, south, east, or west) or fishes where it is. Fishing only catches fish at a spot, and how much depends on the spot and on the hour. As the boat cannot leave the bay, an action that points past the edge leaves the boat in the same cell, and the hour is lost. At nightfall, a boat not at the harbor is towed back, costing 5 kg of fish per cell of distance. The Figure below illustrates a bay.

<img width="110" height="109" alt="image" src="https://github.com/user-attachments/assets/bd079634-1a9a-492f-9748-de7fce9d5c4d" />

## The game as a decision process

### States, Actions, Rewards and the markov property

<img width="190" height="61" alt="image 1" src="https://github.com/user-attachments/assets/87d5bc7c-4da3-47b6-aa3c-1c85a8cf6466" />

The interaction loop explains that at each step $t$, the agent observes the current state $S_t$, selects an action $A_t$ and the environment responds with an immediate reward $R_{t+1}$ and transitions into a new state $S_{t+1}$. 

Unlike the first project where an action only gave a reward, here an action governs a joint probability: $p(s', r \mid s, a)$ over both the reward earn and the next state land in. 

**What is the Markov Property?**

The state representation $S_t$ must capture everything needed to predict what happens next. If $S_t$ is properly designed, the transition to $S_{t+1}$ and $R_{t+1}$ depends *only* on the current $(S_t, A_t)$ pair, it doesn’t need to store the history of past steps to make an optimal decision.

**Expressing the goal as a reward**

The reward hypothesis says that every objective must be translated into maximizing the expected sum of a single numerical reward signal $R_t$. 

Design the reward function around the true end objective rather than micromanaging intermediate steps. If you give artificial bonus points for intermediate subgoals, an RL agent will often exploit those bonuses (for instance, looping between two states to farm intermediate points) instead of completing the actual mission. 

**Adding up rewards over an episode**

Because your sequence of actions leads toward an end condition, the task naturally divides into **episodes** ending in a terminal state. So the agent optimizes the cumulative reward from step $t$ to the end of the episode, weighted by a discount factor $\gamma \in [0,1]$. 

$$
G_t = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \dots + \gamma^{T-t-1} R_T
$$

When $\gamma = 1$, every step in the episode counts equally toward the final score and when $\gamma < 1$, immediate rewards carry more wieght that distant ones, encouraging the agent to reach positive rewards sooner rather than stalling. 

### **Playing the game**

<img width="275" height="272" alt="image 2" src="https://github.com/user-attachments/assets/bf6c8420-f845-4931-902b-1847d2ac1dae" />

| **Day** | **Strategy & Route** | **Net Result** | **Key Takeaway** |
| --- | --- | --- | --- |
| **1** | Exploit Spot 3 `(0, 2)` all day; dock at 17:00 | **32.6 kg** | Strong early catch (7:00–8:00), then sharp afternoon drop-off. |
| **2** | Explore Spots 3, 2, and 0; dock at 17:00 | **14.2 kg** | Excessive sailing cuts into fishing hours. |
| **3** | Explore distant Spots 4 and 2; dock at 17:00 | **12.3 kg** | Travel time to outer spots outweighs yields. |
| **4** | Fish Spot 4 `(4, 3)` until 17:00 (towed 4 cells) | **-3.5 kg** | 20 kg towing penalty wipes out the 16.5 kg catch. |
| **5–6** | Sail to Spot 0 `(2, 2)` (9:00–13:00), Spot 3 (16:00) | **31.7 / 27.5 kg** | Spot 0 produces consistently high midday yields. |
| **7** | Spot 3 (7:00–8:00) $\rightarrow$ Spot 0 (11:00–12:00) $\rightarrow$ Spot 3 | **38.7 kg** | Combining morning Spot 3 + midday Spot 0 boosts total catch. |
| **8** | Fish Spot 3 all day including 17:00 (towed 1 cell) | **19.9 kg** | Late fishing (0.4 kg) loses to the 5 kg towing fee. |
| **9–10** | Spot 3 (7:00) $\rightarrow$ Spot 0 (10:00–13:00) $\rightarrow$ Spot 3 (16:00–17:00) | **31.9 / 40.7 kg** | Highest yield (45.7 kg gross on Day 10); docking at 17:00 would save 5 kg. |

**The fishing game as a markov decision process (MDP)**

| **MDP Element** | **Bay Formulation** | **Justification** |
| --- | --- | --- |
| **State (**$S_t$**)** | `(x, y, hour)` | Position and time satisfy the Markov property by determining movement options, catch distributions, and towing risk. Cumulative catch is excluded since it does not influence future transitions. |
| **Action (**$A_t$**)** | `{North, South, East, West, Fish}` | Each action advances time by 1 hour. |
| **Reward (**$R_{t+1}$**)** | `+kg` when fishing; `0` when sailing; `-5 × distance` at 18:00 | Directly encodes the net-catch objective without intermediate subgoal bonuses. |
| **Return (**$G_0$**)** | Undiscounted sum ($\gamma = 1$) over $T = 12$ steps | Every kilogram caught has equal value regardless of the hour. |

**Which notes belong in the state and why?**

| Information from Notes | In State $S_t$? | Justification (Markov Property) |
| --- | --- | --- |
| boat position $(x, y)$ | yes | Determines which moves stay inside the grid, whether `Fish` is available, the catch distribution at that tile, and the distance (and potential towing cost) back to harbor `(0, 3)`. |
| Current time / hour $t$ | yes | Required for two reasons: (1) it tracks how many steps remain before the 18:00 episode cutoff, and (2) fish catch distributions depend heavily on time of day. Without $t$, the same tile at different hours would have different reward probabilities, violating the Markov property. |
| Fish caught so far | no | Assuming no boat capacity limit, the fish already onboard has zero effect on future sailing transitions, future catch probabilities, or the fixed distance-based towing fee at 18:00. Because total return is additive, past catches do not influence optimal future choices. |
| Prior spot knowledge (past catch history) | no | In the underlying MDP, each spot's hourly reward distribution is a fixed property of the environment rather than the boat's physical state. While a *learning agent* tracks average catches in memory across episodes to balance exploration and exploitation, the true transition probabilities depend only on the current $(x, y, t)$. |

**How Many Different States Can the Boat Be In?**

We count the state by taking the cartesian product of the state variables: 

- grid positions give 25 cells
- there are 12 decision hours
- so it gives 300 + 1 (including nightfall) non-terminal states

If losing all fish caught if not back at harbor by nightfall, $S_t$ is no longer enough. According to the markov property, the current state $S_t$ must summarize all past information needed to predict the probability distribution of the next state and reward. Under the original towing rule, the penalty at 18:00 depended *only* on the boat's final location $(x, y)$. Under the new rule, failing to return to `(0, 3)` by 18:00 causes the boat to forfeit **all fish caught earlier that day,** meaning the nightfall reward becomes $-M_t$, where $M_t$ is the accumulated catch from steps 1 through $t$.

- If the boat already caught **40 kg** earlier in the day, staying to fish at 17:00 risks losing 40 kg for ~1 kg of expected catch, so returning south is essential.
- If the boat caught **0 kg** earlier in the day, staying to fish at 17:00 risks losing nothing, so fishing is strictly better than sailing back empty-handed.

With $S_t = (x, y, t)$ alone, both situations map to the exact same state, even though their terminal reward distributions at 18:00 differ completely depending on the history of earlier catches. Therefore, $S_t = (x, y, t)$ violates the Markov property.

**What to add to the state?** 

**To restore the markov property, I must include** $M_t$, the cumulative amount of fish caught so far during the current day 

$$
S_t = (x, y, t, M_t)
$$

$M_t$ updates deterministically at each step ($M_{t+1} = M_t + R_{t+1}$ when fishing, and $M_{t+1} = M_t$ when sailing).

## Planning with a known model

The bellman optimality equation defines the optimal value $v_*(s)$ of a state as the maximum expected return achievable over all available actions: 

$$
v_*(s) = \max_{a \in \mathcal{A}(s)} \sum_{s', r} p(s', r \mid s, a)\big[r + \gamma v_*(s')\big]
$$

For the fishing game, a state is $s = (x, y, t)$ for hour $t \in \{0, 1, \dots, 11\}$ (6:00 to 17:00), transitions to the next cell and hour $t + 1$ are deterministic, and the discount factor is $\gamma = 1$. Writing out the two action types **sailing** to an adjacent cell $(x', y')$ or **fishing** on the current spot gives:

$$
v_*(x, y, t) = \max \left(\max_{(x', y') \in \mathcal{N}(x, y)} v_*(x',y', t + 1), \;\mathbb{I}_{\text{spot}}(x,y)\Big[\bar{r}(x, y, t) + v_*(x,y, t + 1)\Big] \right)
$$

where:

- $\mathcal{N}(x, y)$ is the set of valid orthogonally adjacent cells (`North`, `South`, `East`, `West`) inside the $5 \times 5$ grid.
- $\mathbb{I}_{\text{spot}}(x, y)$ indicates whether $(x, y)$ is one of the five fishing spots (if not, the `Fish` option is omitted).
- $\bar{r}(x, y, t) = \mathbb{E}[R_{t+1} \mid (x, y, t), \text{Fish}]$ is the expected catch (in kg) at spot $(x, y)$ during hour $t$.
- At nightfall ($t = 12$, 18:00), the episode ends with the terminal towing penalty based on Manhattan distance $d(x, y) = \vert{}x - 0\vert{} + \vert{}y - 3\vert{}$ from harbor `(0, 3)`:

$v_*(x, y, 12) = -5\,d(x, y)$

### **Best expected catch at 17:00 (t = 11)**

At 17:00, any action transitions directly into nightfall at 18:00, where $v*(x’, y’, 12) = -5d(x’, y’)$

On any non-fishing cell, only sailing actions exist, giving: 

$v_*(x, y, 11) = -5(d(x, y) - 1)$

On a fishing spot, comparing sailing one step toward harbor against staying to fish while keeping the full $-5d(x, y)$ towing penalty. 

$$
v_*(x, y, 11) = \max\Big( -5\big(d(x, y) - 1\big), \; \bar{r}(x, y, 11) - 5\,d(x, y) \Big) = -5\,d(x, y) + \max\big(5, \; \bar{r}(x, y, 11)\big)
$$

**Why standard value iteration repeats updates?** 

In general MDPs, state transitions can contain cycles, a state s can eventually lead back to s, meaning $v_*(s)$ depends on $v_*(s’)$, which in turn depends on $v_*(s)$. 

**Why the fishing game needs only one pass?** 

Every action in the fishing game strictly advances time by $+1$ hour ($t \to t + 1$). A state at hour $t$ depends only on states at hour $t + 1$, never on states at hour $t$ or earlier. Thus, the transition graph has no cycles, it is a finite-horizon Directed Acyclic Graph (DAG) layered strictly by hour. 

### Best plan on our bay

Let’s maximize the total catch of the day, draw the best route on the map and explain it: which spots at which hours, when the boat heads home or why it does not. We have two python functions: `trip` and `agents` . 

Let’s implement `BestPlan.solve()` in `agents.py`: 

```python
#agents.py
"""Agents for Fishing Trip (MALIS, Project 2).

The class LearningAgent and the function sail() define how
every learning agent interacts with the simulator, and they are used to run
your agents during grading.

Planning (Part II)
------------------
A planner reads the model of the bay (bay.states(), bay.model(), see trip.py)
and computes the best action for every state. It does not sail.

    planner = BestPlan()
    planner.solve(bay)
    value, cells = bay.evaluate(planner.act)
    bay.show(cells)

Learning (Parts III and IV)
---------------------------
A learning agent only sails. For every day, sail(agent, bay) calls:

    action = agent.choose(state)                      at the first hour
    agent.update(state, action, reward, next_state, next_action, done)
                                                      after every hour

next_action is the action the agent has already chosen for the next hour, with
choose(next_state). It is None at the end of the day.

When done is True, the day is over: next_state is the end of the day (hour 12,
or the wreck in the stormy bay). It has no future, so it has no value: do not
look it up in your tables (they only have hours 0 to 11). An agent only learns
through update(). It must not use bay.model() or bay.average_catch.

Example
-------
    from trip import FishingTrip
    from agents import RandomAgent, sail

    bay = FishingTrip(team=TEAM)
    agent = RandomAgent(seed=0)
    totals = sail(agent, bay, days=100)               # catch of each day
"""
import numpy as np

from trip import HOURS, N_ACTIONS, SIZE

class LearningAgent:
    """Base class for the agents of Parts III and IV.

    Parameters
    ----------
    gamma : float
        Discount factor (1.0: no discount).
    seed : int or None
        Seed of the agent's own random generator, self.rng. Use self.rng for
        any random decision, so that results can be reproduced.

    self.day counts the days already sailed (sail() increases it). Use it, for
    instance, to make the exploration change over the days.
    """

    def __init__(self, gamma=1.0, seed=None):
        self.gamma = gamma
        self.rng = np.random.default_rng(seed)
        self.day = 0

    def choose(self, state):
        """Return the action for state (hour, x, y), an int between 0 and 4."""
        raise NotImplementedError

    def update(self, state, action, reward, next_state, next_action, done):
        """Called after every hour with what happened."""

    def greedy(self, state):
        """Best action for state according to what the agent learned, without
        exploration. Used to draw the learned route with bay.evaluate(agent.greedy)."""
        raise NotImplementedError

def sail(agent, bay, days):
    """Sail days days of bay with agent, which keeps learning from one day to the next.

    Returns a numpy array with the catch of each day (kg).
    """
    totals = np.zeros(days)
    for d in range(days):
        state = bay.reset()
        action = int(agent.choose(state))
        done = False
        while not done:
            next_state, reward, done = bay.step(action)
            next_action = None if done else int(agent.choose(next_state))
            agent.update(state, action, reward, next_state, next_action, done)
            state, action = next_state, next_action
        totals[d] = bay.total
        agent.day += 1
    return totals

# ---------------------------------------------------------------------------
# Provided example agent (baseline)
# ---------------------------------------------------------------------------

class RandomAgent(LearningAgent):
    """Chooses an action uniformly at random every hour. Learns nothing."""

    def choose(self, state):
        return int(self.rng.integers(N_ACTIONS))

    def greedy(self, state):
        return 4

# ---------------------------------------------------------------------------
# Your planner (Part II)
# ---------------------------------------------------------------------------

class BestPlan:
    """Task 5: the best plan, computed backwards from the last hour of the day.

    solve(bay) fills self.value and self.policy, two numpy arrays of shape
    (HOURS, SIZE, SIZE): for every state (hour, x, y), the best expected catch
    from that state to the end of the day, and the action that achieves it.

    bay.model(state, action) returns (next_state, reward, done). When done is
    True, the day is over after this action: nothing more can be caught, and
    next_state (hour 12) is not in the arrays.
    """

    def __init__(self):
        self.value = np.zeros((HOURS, SIZE, SIZE))
        self.policy = np.zeros((HOURS, SIZE, SIZE), dtype=int)

    def solve(self, bay):
        states_by_hour = [[] for _ in range(HOURS)]
        for state in bay.states():
            states_by_hour[state[0]].append(state)

        for t in range(HOURS - 1, -1, -1):
            for state in states_by_hour[t]:
                _, x, y = state
                best_value = -np.inf
                best_action = 0

                for action in range(N_ACTIONS):
                    next_state, reward, done = bay.model(state, action)
                    q_value = reward if done else reward + self.value[next_state]
                    if q_value > best_value:
                        best_value = q_value
                        best_action = action

                self.value[t, x, y] = best_value
                self.policy[t, x, y] = best_action

    def act(self, state):
        """Best action for state (hour, x, y)."""
        t, x, y = state
        return int(self.policy[t, x, y])
```

The best plan of our bay is: 

<img width="284" height="286" alt="image 3" src="https://github.com/user-attachments/assets/2ecd71ea-c239-4797-90f8-bb2d38ef6f38" />

Spots 1 and 4 are skipped because they are too far away from harbor. Moreover, we can notice that the boat doesn’t head home, because sailing back takes 4 hours and yields 0kg, whereas staying at spot 2 earns 37.4 by average and pays 20kg in towing which gives a positive net. 

### Changing the towing cost

We computed the best plan for towing costs between 0 and 20 kg per cell (Table 6). Up to about 5.1 kg per cell, the plan does not change: only its expected catch goes down, by 4 kg for each extra kilogram per cell, since the boat is always towed from 4 cells. Above this value, moving one cell closer at 17:00 saves more than the 5.1 kg of the last hour at spot 2, so the boat sails south at 17:00 and is towed from 3 cells. Above about 8.9 kg per cell, the towing costs more than the afternoon at spot 2 brings: the boat stays at spot 0 until 14:00, then sails back to the harbor and pays no towing.

| **Towing cost (kg per cell)** | **Best plan** | **Expected catch (kg)** |
| --- | --- | --- |
| 0 to 5 | Spot 3 at 7:00, spot 0 from 10:00 to 12:00, spot 2 from 14:00 to 17:00, towed from 4 cells | 70.0 to 50.0 |
| About 5.1 to 8.9 | Same, but at 17:00 the boat sails one cell south and is towed from 3 cells | 49.6 to 38.2 |
| About 8.9 to 20 | Spot 3 at 7:00, spot 0 from 10:00 to 14:00, back at the harbor | 38.2 |

## Learning without the model

Now, the agent has no access to the model but it can only sail the bay day after day and observe where it ends up and how much it catches. 

Our previous strategy to code `BestPlan()` is peeked at the exact average catches for the whole bay, here a learning agent starts knowing nothing. 

**TD learning**

The goal is now to learn every hour instead of waiting for nightfall. Instead of waiting until 18:00 to judge the whole day which is the Monte Carlo learning, Temporal difference (TD) learning updates the guess after every single hour. It compares what just happened plus the current guess for the future against the old guess. This trick is called bootstrapping. 

**SARSA**

Scoring actions, judging what it actually does next. SARSA updates the cheat-sheet using the next action $A’$ that the agent actually chooses. Because it learns about the exact same policy it is following, it’s called on-policy. 

**Q-Learning**

Scoring actions, imagining the play perfectly next. Q-learning ignores what the player actually does next and instead looks at the highest-scoring move available next. Because it follows a slightly random strategy while learning about the optimal strategy, it’s called off-policy. 

**What the agent learns from one hour at sea?** 

$$
Q(S, A) \leftarrow Q(S, A) + \alpha \Big[ R + \gamma \max_a Q(S', a) - Q(S, A) \Big]
$$

Where: 

- $Q(S, A)$ is the old guess.
- $R$ is the immediate reward
- $max_aQ(S’, a)$ is the best guess from where it landed.
- $\alpha$ is the learning rate which is a number between 0 and 1 that controls how much we can trust the reward (luck or not)

It’s can be read as: 

$$
\text{New Score} = \text{Old Score} + \text{Step Size} \times (\text{New Target} - \text{Old Score})
$$

#### How the agent chooses actions while learning?

While sailing, the agent usually uses $\epsilon$-greedy selection. Most of the time, it looks at the 5 scores for the current state $S$ and picks the action with the highest score. A small fraction of the time, it explores by ignoring the cheat-sheet and picks one of the 5 actions completely at random. 

**Why it must sometimes choose an action that does not look best?** 

While learning, our agent is ε-greedy: with probability ε it takes a random action, otherwise the action with the largest Q (ties broken at random). It must sometimes take an action that does not look best because its values only come from what it has tried. An action never tried, such as sailing to spot 2 in the afternoon, keeps its initial value, so the agent cannot know that it is better than the spot it already knows. 

#### Route learned by Q-learning

<img width="707" height="231" alt="image 4" src="https://github.com/user-attachments/assets/cb937bc7-b28f-4772-8f85-8c33d4d7b278" />

```python
class QLearningAgent(LearningAgent):
    """Task 8: tabular Q-learning agent.

    Memory:
        self.q is a numpy array of shape (HOURS, SIZE, SIZE, N_ACTIONS).
        With gamma = 1.0, self.q[t, x, y, a] estimates the expected total catch
        (minus any towing penalty at 18:00) from state (t, x, y) until nightfall
        after taking action a and acting greedily afterwards.

    Action selection:
        choose(state) is epsilon-greedy: with probability self.epsilon it picks
        one of the 5 actions uniformly at random; otherwise it picks among the
        actions tied for the highest Q-value at random (avoiding np.argmax's
        bias toward action 0 on ties).
        greedy(state) returns the highest-valued action deterministically so
        bay.evaluate(agent.greedy) and bay.describe(agent.greedy) are repeatable.

    Parameters:
        alpha : float
            Learning rate in (0, 1] controlling how strongly each hour's new
            experience updates the old Q-value.
        epsilon : float
            Exploration probability in [0, 1] for epsilon-greedy selection.
        q_init : float
            Initial value for every (state, action) entry in self.q. A positive
            value (optimistic initialization) encourages early exploration.
        gamma : float
            Discount factor (1.0 = no discount).
        seed : int or None
            Seed passed to LearningAgent for reproducible random choices.
    """

    def __init__(self, alpha=0.1, epsilon=0.3, q_init=30.0, gamma=1.0, seed=None):
        super().__init__(gamma=gamma, seed=seed)
        self.alpha = alpha
        self.epsilon = epsilon
        self.q_init = q_init
        self.q = np.full((HOURS, SIZE, SIZE, N_ACTIONS), float(q_init))

    def choose(self, state):
        if self.rng.random() < self.epsilon:
            return int(self.rng.integers(N_ACTIONS))
        t, x, y = state
        values = self.q[t, x, y]
        best_actions = np.flatnonzero(values == np.max(values))
        return int(self.rng.choice(best_actions))

    def update(self, state, action, reward, next_state, next_action, done):
        t, x, y = state
        if done:
            target = reward
        else:
            nt, nx, ny = next_state
            target = reward + self.gamma * np.max(self.q[nt, nx, ny])
        self.q[t, x, y, action] += self.alpha * (target - self.q[t, x, y, action])

    def greedy(self, state):
        t, x, y = state
        return int(np.argmax(self.q[t, x, y]))
```

Running `QLearningAgent(alpha=0.1, epsilon=0.3, q_init=30.0, seed=0)` for **5,000 days** on Team 35's bay (`harbor = (0, 3)`) produces a route worth **49.6 kg/day**, just **0.4 kg** behind Task 5's exact optimum (**50.0 kg/day**). 

## Days of practice, exploration and initial values

**How the number of days of practise, the exploration and the initial values affect what the agent learns?** 

**Days of practice**

With initial values of 50, the routes learned after 1,000 to 5,000 days are bad (5.0 to −1.8 kg): many values are still too optimistic, so the greedy route follows actions not tried enough yet. Between 5,000 and 10,000 days the values drop to the real catches and the route becomes almost the best one. More days (20,000) do not change it.

**Initial values**

0 kg gives 40.0 kg on average, with large differences between runs, for the reason of Task 8. 20 kg is better (47.7 kg), and 50 kg, just above the best catch of a day, gives 49.8 kg in every run. 100 kg is too optimistic for 10,000 days (10.7 kg): the agent spends all this time bringing the values down, and needs about 50,000 days to reach 49.9 kg.

**Exploration**

With optimistic initial values, ε changes the learned route very little (49.7 to 50.0 kg), but it changes the catch while learning: over the last 1,000 days, 47.2 kg with ε = 0.01 and 16.5 kg with ε = 0.3, because each random action can lose a fishing hour or leave the boat far from the harbor at night. Here most of the exploration comes from the initial values, so a small ε is enough.

**Towing cost of 10 kg per cell**

The agent learns the plan of Task 6: spot 3 in the morning, spot 0 around noon, then back to the harbor with no towing (38.1 kg against 38.2 kg).
