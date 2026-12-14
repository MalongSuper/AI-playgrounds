# SARSA vs Q-Learning

Both algorithms learn a table of action values, `Q(s,a)`, and update it after every move with almost the same formula. They differ in **one term**, and that one term explains why SARSA is *on-policy* and Q-Learning is *off-policy*, why SARSA is hurt by heavy exploration, and why Q-Learning is not.

All numbers below use the playground's defaults: learning rate **α = 0.5**, discount **γ = 0.9**, normal move reward **−1**.

---

## 1. The one difference

```
Q-Learning:  Q(s,a) ← Q(s,a) + α [ r + γ · max Q(s′, ·)  − Q(s,a) ]
SARSA:       Q(s,a) ← Q(s,a) + α [ r + γ · Q(s′, a′)     − Q(s,a) ]
```

| Term | Meaning |
|---|---|
| `Q(s,a)` | Old value of the move just made (the number being replaced) |
| `r` | Reward for that move |
| `s′` | The cell the agent landed on |
| `max Q(s′, ·)` | **Q-Learning:** the best value available in `s′` |
| `Q(s′, a′)` | **SARSA:** the value of the move `a′` the agent will **actually play** next |

SARSA is named after the five things it needs: `(s, a, r, s′, a′)`.

### Why that makes SARSA on-policy

SARSA has to know the next move before it can finish the update. In the playground it:

1. makes move `a` and lands on `s′`,
2. **picks** the next move `a′` (with the same ε-greedy rule),
3. uses `Q(s′, a′)` in the update,
4. **then plays** `a′`.

So the agent has already "seen" its next move when it learns, and only carries it out afterwards. If you watch the animation, you can predict where it goes next from the update that was just made. Because its learning depends on the moves it really takes, SARSA learns the value of **the policy it is following**, random exploration included. That is what *on-policy* means.

Q-Learning ignores what the agent plays next. It always assumes the best move would follow, so it learns the value of the **greedy** policy while behaving differently (exploring). That is *off-policy*. Think of it as more open-minded: it can wander, bump into walls and try silly things, yet it keeps learning about the best possible play rather than about its own wandering.

---

## 2. Worked example by hand

The agent is at cell **(1,5)** with these values:

| State | Up | Down | Right | Left |
|---|---:|---:|---:|---:|
| (1,5) | 1 | **3** | 4 | 2 |
| (1,6) | 2 | 5 | 4 | 1 |

The agent chooses **Down** (assume it was exploring) and lands on **(1,6)**. The reward is **−1**.

### What is being updated

Only `Q((1,5), Down)`, currently **3**. Both algorithms use the same old value (3), the same `r` (−1), the same α and γ. The other three values at (1,5) are not touched. The only thing that differs is the number taken from (1,6).

### Q-Learning: uses the best value in (1,6)

The best value at (1,6) is **5** (Down).

```
target = −1 + 0.9 × 5     = −1 + 4.5 = 3.5
error  = 3.5 − 3          = 0.5
new Q  = 3 + 0.5 × 0.5    = 3.25
```

This is the answer whatever the agent plays next.

### SARSA: uses the value of the move it actually plays next

The result depends on `a′`.

**If it exploits** it picks Down (5): the same as Q-Learning, **3.25**.

**If it explores** it picks something else:

| Next move `a′` | `Q(s′,a′)` | Target = −1 + 0.9 × Q | New Q = 3 + 0.5 × (target − 3) |
|---|---:|---:|---:|
| Down | 5 | 3.5 | **3.25** |
| Right | 4 | 2.6 | **2.80** |
| Up | 2 | 0.8 | **1.90** |
| Left | 1 | −0.1 | **1.45** |

Worked fully for Left:

```
target = −1 + 0.9 × 1      = −0.1
error  = −0.1 − 3          = −3.1
new Q  = 3 + 0.5 × (−3.1)  = 1.45
```

### Side by side

| | Value used from (1,6) | New `Q((1,5), Down)` |
|---|---|---:|
| Q-Learning | max = 5, always | **3.25** |
| SARSA, exploits (Down) | 5 | 3.25 |
| SARSA, explores (Right / Up / Left) | 4 / 2 / 1 | 2.80 / 1.90 / 1.45 |

### At ε = 1 (every next move random)

Each of the four `a′` is equally likely, so SARSA's average target uses the mean of the four values, (2 + 5 + 4 + 1) / 4 = 3:

```
average target = −1 + 0.9 × 3  = 1.7
average new Q  = 3 + 0.5 × (1.7 − 3) = 2.35
```

Q-Learning still gives **3.25**. Repeated over thousands of updates, SARSA's values are pulled toward what a *random walker* earns, while Q-Learning's are pulled toward what *the best play* earns.

### Seeing it in the app

The **Current decision** panel prints the update with the actual numbers. For Q-Learning it ends with `max Q at (s′)`. For SARSA it ends with `Q(s′, ↑), the next move`, naming the move that is about to be played.

---

## 3. The catch: SARSA with ε = 1 on a big maze

A wall bump gives **−5** and leaves the agent in the same cell. When the agent is exploring heavily (ε starts at 1 in the playground and decays slowly):

- In **SARSA**, if the random next move `a′` is a bump, its low value goes into the target. Every cell therefore absorbs the expected cost of the bumps that follow it. The bumps do not just lower the value of the bad move; they leak backwards into the values of good moves and cells.
- In **Q-Learning**, a bump only lowers `Q(s, bump)`. The `max` in the next cell ignores bad moves, so nothing leaks.

An illustration with made-up numbers: if the next cell's four values are −10 (good), −15 (bump), −15 (bump) and −12, Q-Learning always sees **−10**, while SARSA, playing at random, sees on average **−13**.

### Why it is worse on 18×18

- **The goal signal is faint.** The shortest route is about 36 steps, and 0.9³⁵ ≈ 0.03. The +100 is worth only about 3 points at the start, while the random-walk costs differ between neighbouring cells by more than that.
- **There is more to bump into.** 80 obstacles instead of 20, so a random walk wastes far more moves on −5.
- **ε falls slowly.** With `ε ← max(0.01, ε × 0.995)` it is still about 0.28 at episode 250, so a 36-step route almost never completes without a random move.

### What was measured

SARSA on 18×18, 500 episodes unless stated, on a set of 20 random mazes (other sets gave similar results: with the defaults, 3 to 7 mazes out of 20, or 5 out of 30, ended with a usable route):

| Change | Mazes where it found a route |
|---|---:|
| Defaults: ε starts at 1, bumps allowed | 7 / 20 |
| 1,500 episodes instead of 500 | 7 / 20 |
| Starting ε = 0.5 | 17 / 20 |
| Starting ε = 0.3 | 20 / 20 |
| Wall bumps switched off | 20 / 20 |
| γ = 0.99 | 15 / 20 |

Running longer does not fix it, so it is not just slow decay. Removing the bumps fixes it completely, which points to the bump costs leaking into the values as the main cause. Raising γ helps because the goal's value then fades much less over a long route. Q-Learning with the same defaults found a route in 20 of 20 of these mazes. This explanation is an inference from these experiments; the experiments do not prove each step of the mechanism.

---

## 4. Summary

| | Q-Learning | SARSA |
|---|---|---|
| Type | Off-policy | On-policy |
| Future term | `max Q(s′, ·)`: best next move | `Q(s′, a′)`: the move it will really play |
| Learns the value of | The greedy (best) policy | The policy it is actually following, exploration included |
| Effect of exploring | Behaviour wanders, values stay about the best play | Exploration cost is written into the values |
| Effect of bumps / risky moves | Only the bumped action is penalised | The penalty leaks into neighbouring values; it plays safer |
| With ε = 1 on 18×18 | Unaffected | Often fails to form a route |
| Fixes for SARSA | | Lower starting ε (about 0.3), switch off wall bumps, or raise γ to 0.99 |

**In one line:** SARSA judges a move by what it is really going to do next, mistakes included. Q-Learning judges it by what it could do next if it played perfectly.
