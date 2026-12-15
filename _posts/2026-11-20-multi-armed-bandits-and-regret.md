---
title: "Understanding Reinforcement Learning Through Multi-Armed Bandits"
date: 2026-11-20 18:00:00 +0200
categories: [MachineLearning, ReinforcementLearning]
tags: [ReinforcementLearning, MultiArmedBandits, Exploration, Exploitation, Regret, UCB, EpsilonGreedy, ContextualBandits]
toc: true
math: true
---
# Reinforcement Learning and Multi-Armed Bandits

## Objectives

- Understand the trade-off between exploration and exploitation in sequential decision making.
- Formalize a decision strategy as an algorithm.
- Implement and compare bandit algorithms.
- Design experiments that separate the effect of decisions from the effect of chance.
- Combine supervised learning with exploration in a contextual bandit.

## Fishing game

Fishing Season is what we would call a “multi-armed bandit”. Five fishing spots act like random machines, and the player chooses one each day. Each spot has a hidden mean μk, drawn uniformly between 2 and 10 kg. A day’s catch follows a normal distribution centered on this mean, with a standard deviation of 2.5 kg.

The bay features five distinct fishing spots: Old Pier, Rocky Point, Seagrass Bed, Deep Channel, and Lighthouse Reef. Because you only observe the catch of the specific spot you choose each day, never knowing what alternative spots would have yielded, you must constantly balance the exploitation vs. exploration trade-off: testing different spots to find the best performer while capitalizing on high yields once identified. 

Exploring means fishing several times at a spot to estimate its mean: by the law of large numbers, the estimate gets better with more attempts, but each attempt at a bad spot costs fish. Exploiting means fishing only at the spot that looks best, with the risk that its first results were just lucky. A good strategy explores just enough to make its exploitation pay.

| Season | Duration | Means |
| --- | --- | --- |
| 1 | 30 days | Fixed |
| 2 | 10 days | Fixed |
| 3 | 30 days | Redrawn on day 16 |

### Analysis of my session

Spanning three distinct rounds (seasons) with varying lengths and conditions. Here is how my strategy panned out across the bay: 

#### **Season 1: Standard Round (30 Days)**

Total catch: 246.1kg

I began by exploring the spots one by one without repeating any single location too frequently to map out the baseline yields. Around the 20th day, after identifying the most profitable locations, I concentrated my efforts by alternating between the top two performing spots.

Looking back at the data, the true means for Season 1 were Old Pier (4.7 kg), Rocky Point (7.2 kg), Seagrass Bed (8.9 kg), Deep Channel (7.7 kg), and Lighthouse Reef (6.1 kg). My late-game focus heavily favored the Seagrass Bed (the best spot), successfully capitalizing on its 8.9 kg true average.

#### **Season 2: Short Round (10 Days)**

Total catch: 59.2kg

Given the shorter 10-day window, I tested just three different spots twice each before committing. Once I spotted a strong performer, I spent the remaining days spamming that single best spot.  

The true averages for this round were Old Pier (7.8 kg), Rocky Point (2.3 kg), Seagrass Bed (4.4 kg), Deep Channel (8.4 kg), and Lighthouse Reef (6.9 kg). My pivot to Deep Channel matched the highest true mean (8.4 kg) and maximized my yield despite the limited timeframe.

#### **Season 3: Changing Round (30 Days with Shift)**

Total Catch: 219.5 kg

This round introduced a dynamic shift on day 16. True to my approach, I initially sampled the different spots to evaluate their average output, then locked onto the highest-yielding spot and spammed it until the end of the season. 
Prior to the shift, Lighthouse Reef was tied for the lead (7.6 kg true mean), which guided my heavy commitment. When the environment shifted on day 16, the true means adjusted across the board (with Deep Channel and Lighthouse Reef both reaching 9.9 kg), keeping my continuous exploitation of Lighthouse Reef a sound choice. 

I must find `fishing.py` to analyse it. 

Evaluating performance by total kg caught is flawed. Human decision making has to handle two layers of luck: environmental luck because some randomly generated bays have naturally higher fish populations accross all spots, making a high score regardless of strategy and observational luck because for any given day, noise can cause a poor spot to have a lucky day or a top spot to experience a bad day. 

### Tools used for analysis

To separate decisions from luck, I evaluate the latent true means rather than the noisy realized caches. The latent true mean $\mu_{s}$ needs an oracle. 

$Y^* = \sum_{t=1}^T \max_k \mu_{k}(t)$

We call oracle an imaginary player who knows the true means and always fishes at the best spot. Its expected total is given by `best_possible()` in the simulator. The oracle yield which is the maximum possible catch if a player fished the absolute best spot every single day. Where T is the number of days and μ_k(t) the true mean of spot k on day t (it changes on day 16 in Season 3).

$Y_{act} = \sum_{t=1}^T \mu_{a(t), t}$

The actual expected yield $Y_{act}$ is the sum of the true means of the spot actually chosen by the player, at the time they choose them, with $a(t)$ the spot chosen on day t. 

$R = Y^* - Y_{act}$ : the cumulative regret

$E = \frac{Y_{act}}{Y^*}$ : the efficiency ratio

$R_{rel} = R/Y^*$

Regret $R$, Efficiency Ratio $E$ and $R_{rel}$ measure pure decision quality how effectively the strategy identified and exploited the optimal spot while completely filtering out daily observation noise and baseline bay richness. The daily regret is what a choice costs on average compared with the best spot that day. The total regret sums it over the season, and the relative regret divides it by the oracle. The lower the relative regret is, the better the decisions. 

$L = Y_{end} - Y_{act}$ with $Y_{end}$ being the total of fish caught by the player.

As the daily noise does not affect the value of R, I introduce Luck, L, a measure of how much fortune favored the player. Luck can mislead a player’s decisions, but it cancels out on average over many bays (law of large numbers).

The rules I can extract from it are the following:

- **Rotate then commit** (Season 1): visit the spots in turn for a fixed number of days, then fish at the best average.
- **Partial explore-then-commit** (Season 2): try n spots m times each, then fish at the best of them (n = 3 and m = 2 in his case).
- **Explore-then-commit** (Season 3): try every spot m times, then fish at the best average until the end (m = 1).

I must implement now a way to compute this efficiency ratio. I will test 1000 times with a random algorithm that pick up every spots randomly and I will compute this metrics to compare my current total catch and my efficiency. 

```python
def get_true_mean_at(bay, day_idx, spot):
    """Returns the latent true mean for a specific spot on a given 0-indexed day."""
    rev = bay.reveal()
    if "means_after_change" in rev and rev["means_after_change"] is not None:
        if day_idx >= rev["change_day"] - 1:
            return rev["means_after_change"][spot]
    return rev["means"][spot]

def evaluate_choices(bay, spots_chosen):
    """Computes actual expected yield (Y_act), oracle yield (Y_star), regret (R), and efficiency (E)."""
    y_act = sum(get_true_mean_at(bay, i, spot) for i, spot in enumerate(spots_chosen))
    y_star = bay.best_possible()
    regret = y_star - y_act
    efficiency = y_act / y_star if y_star > 0 else 0.0
    return y_act, y_star, regret, efficiency
```

**Output**

Season 1 RandomAgent Mean Efficiency: 69.4% (± 10.1%)
Season 2 RandomAgent Mean Efficiency: 69.6% (± 11.8%)
Season 3 RandomAgent Mean Efficiency: 70.0% (± 7.3%)

I will compare with my current catch: 

```python
from fishing import load_log, choices

log = load_log("fishing_log_lapointe.json")

for season_num in [1, 2, 3]:
    bay = FishingBay.from_log(log, season=season_num)
    spots_chosen, _ = choices(log, season=season_num)
    
    y_act, y_star, regret, efficiency = evaluate_choices(bay, spots_chosen)
    actual_total = log["rounds"][season_num - 1]["total_kg"]
    
    print(f"=== Season {season_num} ({log['rounds'][season_num - 1]['key']}) ===")
    print(f"Realized Total Catch: {actual_total} kg")
    print(f"Oracle Yield (Y*):    {y_star} kg")
    print(f"Efficiency Ratio (E):  {efficiency * 100:.1f}%")
    print(f"Strategy Note:        {log['rounds'][season_num - 1]['strategy_note']}\n")
#output
--- Season 1 (standard) ---
  Realized Total Catch: 246.1 kg
  Oracle Yield (Y*):     267.0 kg
  Actual Expected (Y_act): 217.2 kg
  Cumulative Regret (R):  49.8 kg
  Efficiency Ratio (E):   81.3%

--- Season 2 (short) ---
  Realized Total Catch: 59.2 kg
  Oracle Yield (Y*):     84.0 kg
  Actual Expected (Y_act): 70.6 kg
  Cumulative Regret (R):  13.4 kg
  Efficiency Ratio (E):   84.0%

--- Season 3 (changing) ---
  Realized Total Catch: 219.5 kg
  Oracle Yield (Y*):     262.5 kg
  Actual Expected (Y_act): 238.2 kg
  Cumulative Regret (R):  24.3 kg
  Efficiency Ratio (E):   90.7%
```

### **Results**

| Player | Season | Real total (kg) | Yact (kg) | Y* (kg) | R (kg) | Rrel | Luck (kg) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Gabriel | 1 | 246.1 | 217.2 | 267.0 | 49.8 | 18.7% | +28.9 |
| Gabriel | 2 | 59.2 | 70.6 | 84.0 | 13.4 | 16.0% | −11.4 |
| Gabriel | 3 | 219.5 | 238.2 | 262.5 | 24.3 | 9.3% | −18.7 |

Season 1 is the best total but worst season in decisions: 28.9 kg came from luck. In Season 3, decisions were the best, but bad luck cost 18.7 kg.

#### Checking the measure with the simulator

```python
import numpy as np
from agents import RandomAgent, play
from fishing import FishingBay

def run_monte_carlo_random(season, n_trials=10000):
    efficiencies = []
    for seed in range(n_trials):
        bay = FishingBay(season=season, seed=seed)
        agent = RandomAgent(seed=seed)
        
        bay.reset()
        agent.reset()
        spots_chosen = []
        while not bay.done:
            spot = int(agent.choose())
            catch = bay.fish(spot)
            spots_chosen.append(spot)
            agent.update(spot, catch)
            
        _, _, _, efficiency = evaluate_choices(bay, spots_chosen)
        efficiencies.append(efficiency)
    return np.array(efficiencies)

# Evaluate Random Agent across all three seasons
for s in [1, 2, 3]:
    effs = run_monte_carlo_random(season=s, n_trials=1000)
    print(f"Season {s} RandomAgent Mean Efficiency: {effs.mean()*100:.1f}% (± {effs.std()*100:.1f}%)")
```

A random agent, on 10,000 random bays per season, has a relative regret of about 30% (mean ± standard deviation):

| Season | Rrel of the random agent |
| --- | --- |
| 1 | 30.5% ± 10.0 |
| 2 | 30.6% ± 11.7 |
| 3 | 30.6% ± 7.7 |

This matches the exact expectation computed from the true means, 30.5%. Two tests show that Regret removes luck:

- Over 2,000 bays, the total in kg of the random agent is correlated with the richness of the bay (correlation 0.56 with Y* in Season 1), while its Regret is almost not (0.15).
- Against an explore-then-commit strategy, each on its own bay, the random agent wins in kg in 16% of the pairs, but in regret in only 4%.

**Limit.** The regret still contains the luck of what the player observed, and one unlucky catch can make a good spot look bad. So strategies must be compared on many bays, in order to reduce the noise.

#### Comparing the seasons

- **Season 2.** For 10 days, exploring is expensive. I tested fewer spots and committed after 6 days. Trying each spot twice, which works in Season 1, with 12.7% of Relative Regret, is no better than random here, with 30.7%.
- **Season 3.** The best spot did not change in bay, so I will study adaptation with other agents later on.

## Multi-armed Bandits

At each time step $t$, an agent chooses one action $A_t$ from $k$ possible options and receives a numerical reward $R_t$ drawn from a stationary probability distribution specific to that action. Let’s define the true action value: 

$$
q_*(a) = \mathbb{E}[R_t \mid A_t = a]
$$

It’s defined as the expected reward given that action a is selected. $q_*(a)$ is unknown, the agent maintains an estimate $Q_t(a)$. Selecting the action with the highest current estimate is exploitation, while selecting a non-greedy action is exploration. 

### Action-value methods

Estimates $Q_t(a)$ by averaging the rewards actually received when action a was chosen prior to step $t$. 

$$
Q_t(a) = \frac{\sum_{i=1}^{t-1} R_i \cdot \mathbb{I}_{A_i = a}}{\sum_{i=1}^{t-1} \mathbb{I}_{A_i = a}}
$$

To decide which spot is best, the estimate keeps a running average of the rewards we’ve received from each one. The greedy strategy consists of always picking the spot with the highest current average on the scorecard. They have also the $\epsilon$-greedy strategy which consists of most of the time, picking the best known spot. However, a small percentage of the time, closing eyes and picking a completely random spot.

### **A smarter way to compute averages**

It’s better known as the memory problem. Calculating an average by saving every single payout from the last 10.000 turns wastes memory and slows down the computer. In fact, we only need to remember two numbers: its current average and how many times we’ve pulled it. 

$$
\text{New Estimate} = \text{Old Estimate} + \text{Step Size} \times (\text{New Reward} - \text{Old Estimate})
$$

The parentheses is the prediction error. If the machine pays out more than expected, its estimate goes u. Almost all of reinforcement learning uses this exact update pattern. 

### When payouts change over time

In real life, a slot machine changes over time. A machine that was great an hour ago might stop paying out now. Normal averages treat turn 1 and turn 1000 as equally important. Instead, if we use a fixed step size, old payouts naturally fade way, allowing the agent to adapt to recent changes. 

### Optimistic initial values

Suppose the machines normally pay out $1 and we want to use a purely greedy strategy without random guessing. We can trick the agent by writing $5 on the scorecard for every single machine before we even start. ON turn 1, the agent pulls Machine A, wins $1, and feels disappointed because $1 is way worse than $5. On turn 2, machine B, C and D still say $5 on the scorecard, so the greedy agent naturally tries them next. Every machine gets tested early on before the scores settle the reality. This only encourages exploration at the very begining: once all the fake high scores drop down, the agent stops exploring. 

### Smart exploration (Upper-confidence-bound /UCB)

When $\epsilon$-greedy explores, it picks a random machine blindy, meaning it is just as likely to test a terribe machine we’ve aleardy tried 50 times as a mysterious machine we’ve only tried once. UCB gives each machine an uncertanty bonus based on how long it has been ignored. 

$$
\text{Priority Score} = \text{Current Average} + \text{Uncertainty Bonus}
$$

Every time we pull a machine spot, its uncertainty bonus shrinks because we know more about it. Meanwhile, the machines we haven’t touched in a while slowly build up a bigger bonus until their priority score becomes high enough to justify checking them again. This makes exploration targeted and efficient rather than blind. 

## Sources

[fishing_log_lapointe (1).json](fishing_log_lapointe_(1).json)

[http://incompleteideas.net/book/RLbook2020.pdf](http://incompleteideas.net/book/RLbook2020.pdf)
