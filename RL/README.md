# Reinforcement Learning Playground

A single-file, dependency-free HTML page (`rl_playground.html`) that shows an agent learning to cross a maze, one episode at a time. It reuses the Maze Solver's grid, obstacle editing, start/destination handling and styling, and swaps the search algorithms for four learning agents:

| Agent | Family | What it learns |
|---|---|---|
| **Q-Learning** | Value-based, off-policy control | Action values `Q(s,a)` |
| **SARSA** | Value-based, on-policy control | Action values `Q(s,a)` |
| **Policy Search (REINFORCE)** | Policy-based | The policy itself, `π(a\|s)` |
| **TD(0)** | Value-based prediction | State values `V(s)` for a fixed random policy |

Open the file in any modern browser. No build step, no network access, no libraries.

---

## 1. The environment (GridWorld)

The RL environment **is** the grid on screen. There is no hidden copy: editing an obstacle, the start or the destination changes what the agent trains on.

- **State** `s`: the agent's cell, numbered row by row (`(x, y)` = column, row, origin top-left).
- **Actions** `a`: Up `(0,−1)`, Left `(−1,0)`, Down `(0,+1)`, Right `(+1,0)`.
- **Transitions** are deterministic. A move into an obstacle or off the grid is *blocked*: the agent stays where it is.
- **Terminal states**: reaching the destination, or reaching the step limit (default 200 on 9×9, 800 on 18×18).
- **Episode reset**: at the end of an episode the agent is placed back on the start cell. This is a reset of the environment, not a move, so the agent never "walks back". Learned values persist; only the position and per-episode counters reset.

### Rewards

Defined once in the `REWARDS` constant at the top of the script, and the UI reads the same numbers.

| Event | Reward |
|---|---:|
| Move that reaches the destination | **+100** |
| Normal move | **−1** |
| Move into an obstacle or off the grid (agent stays put) | **−5** |
| Step limit reached (added to that last move's reward) | **−10** |

Because the step cost is −1, the best possible return is `100 − (shortest path length − 1)`. A 16-step shortest route gives +85, which is the number you will see on a fully trained 9×9 run.

**Wall bumps.** By default the agent is allowed to *try* blocked moves so the −5 penalty actually happens and can be learned. Untick "Agent may bump into walls" to offer only valid moves in each cell; blocked arrows are then shown as crossed out.

---

## 2. Notation

| Symbol | Meaning |
|---|---|
| `s`, `s′` | Current and next state (cell) |
| `a`, `a′` | Current and next action |
| `r` | Reward received for the move |
| `α` | Learning rate (step size) |
| `γ` | Discount factor: how much future rewards count (0 = only now, 1 = fully) |
| `ε` | Probability of taking a random action |
| `Gₜ` | Return from step `t`: the discounted sum of rewards from `t` to the end of the episode |

On a terminal transition (destination reached or step limit hit) the "future value" term is **dropped**, so the target is just `r`.

---

## 3. The learning methods

### 3.1 Q-Learning (off-policy)

Learns the value of each action, `Q(s,a)`, after **every move**:

```
Q(s,a) ← Q(s,a) + α · [ r + γ · maxₐ′ Q(s′,a′) − Q(s,a) ]
                         └────────── target ──────────┘
```

The target uses the **best** next action, whatever the agent actually does next. That is why it is *off-policy*: it learns the greedy policy's values while behaving ε-greedily. It is the quickest and most robust of the agents here.

*Worked example from a real run* (α = 0.5, γ = 0.9, first visit): the agent moves Down from `(1,5)` to `(1,6)`, reward −1, and `max Q` at `(1,6)` is still 0:

```
Q((1,5),↓) = 0.00 + 0.5 × [ (−1) + 0.9 × 0.00 − 0.00 ] = −0.50
```

Values near the destination turn positive first (the +100 arrives there) and the positive values then spread backwards along the route, one step per visit.

### 3.2 SARSA (on-policy)

Same table, same per-move update, but the target uses the **action the agent really takes next**:

```
Q(s,a) ← Q(s,a) + α · [ r + γ · Q(s′,a′) − Q(s,a) ]      a′ chosen by the same ε-greedy policy
```

The name is the tuple it needs: `(s, a, r, s′, a′)`. Because `a′` may be an exploratory move, SARSA's values include the cost of its own exploration. It learns the value of the policy it is *following*, which makes it more cautious around risks (here: wall bumps) but also more sensitive to how much it explores (see §5.4).

The playground picks `a′` right after the move, uses it in the update, and then actually plays it, so the update and the behaviour always agree.

### 3.3 TD(0) (prediction, not control)

TD(0) estimates **state values** `V(s)` under a *fixed* behaviour policy:

```
V(s) ← V(s) + α · [ r + γ · V(s′) − V(s) ]
```

It learns how good each cell is *for a uniformly random walker*. It never improves how the agent moves, so it is a prediction method, not a control method. The behaviour policy here is "pick one of the allowed actions uniformly at random", and ε is not used.

Consequences you will see in the app:

- The diamond in each cell shows one number, `V(s)`, instead of four arrows.
- The "greedy route" is **derived**, not learned: in each cell it picks the neighbour that maximises `r + γ·V(s′)` using the maze's transition rules. Cells whose neighbours have not been visited yet give no answer.
- A random walker's values are almost flat far from the destination, so routes often do not form. That is a property of TD(0), not a bug. The best chance of a route is a 9×9 maze with γ = 1 and α ≈ 0.1.

### 3.4 Policy Search (REINFORCE, policy-based)

Value-based agents learn numbers and *derive* a policy from them. Policy Search learns the policy **directly**. Each cell has four parameters `θ(s,·)`, turned into probabilities with a softmax:

```
π(a|s) = exp θ(s,a) / Σₖ exp θ(s,k)          (sum over the allowed actions)
```

The agent **samples** its moves from `π`. There is no ε: exploration comes from the policy being spread out. Nothing is learned during the episode. When it ends, REINFORCE replays the episode and, for every step `t`:

```
Gₜ  = rₜ + γ · Gₜ₊₁                                  (return actually collected)
θ(sₜ,k) ← θ(sₜ,k) + α · [ (Gₜ − b(sₜ)) · (1[k = aₜ] − π(k|sₜ))   ← policy gradient
                         + η · ∂H/∂θ(sₜ,k)       ]               ← entropy bonus
```

- `1[k = aₜ] − π(k|sₜ)` is the gradient of `log π(aₜ|sₜ)` with respect to `θ(sₜ,k)`. Actions that led to above-average returns become more probable; below-average ones less.
- **Baseline `b(s)`** (optional): a running average of the return from `s`, updated as `b(s) ← b(s) + 0.5·(G − b(s))`. Subtracting it does not bias the gradient but removes a lot of noise.
- **Entropy bonus `η`**: `H(π) = −Σ π log π`. Its gradient pushes the policy to stay spread out, which stops it committing to a bad route too early. Default `η = 1`.
- The gradient is summed over the whole episode with `θ` held fixed, then applied once. As in most implementations, the extra `γᵗ` factor of the textbook episodic form is left out.
- The greedy route takes the **most probable** action in each cell.

**Step size.** Policy Search needs a far smaller `α` than the value-based agents. The slider switches to a 0.001–0.05 range (default 0.005) when you select it. At α = 0.5 it never learns.

### 3.5 Value-based vs policy-based

| | Q-Learning / SARSA | Policy Search |
|---|---|---|
| Learns | `Q(s,a)`; policy is `argmax` of it | `π(a\|s)` directly |
| Update timing | After every move (bootstrapped from its own estimates) | After each episode (from the real return) |
| Exploration | ε-greedy | Sampling from `π`, shaped by the entropy bonus |
| Variance | Low, but biased by its own estimates | Unbiased, but noisy |
| Speed in this maze | Fast | Slower, needs more steps and a small `α` |
| Diamond shows | Q-values | Probabilities in % |

The **Compare agents** panel makes this visible: train one agent, press Reset, pick another, train again on the same maze, and the learning curves and metrics are lined up.

---

## 4. Exploration vs exploitation

An agent faces a dilemma at every move:

- **Exploit**: take the action that currently looks best. It earns reward now, but "best" is only as good as what has been tried.
- **Explore**: try something else. It costs reward now, but may reveal a better route.

Too little exploration and the agent locks onto the first route it finds, even a long one. Too much and it keeps wandering after it already knows the answer.

### ε-greedy (Q-Learning and SARSA)

```
with probability ε      → explore: pick a random allowed action
with probability 1 − ε  → exploit: pick the action with the highest Q(s,a)
```

If several actions tie for the highest value (always the case at the start, when every `Q` is 0), one of the tied actions is picked at random, so there is no built-in bias toward Up or Left.

Every move is labelled in the **Current decision** panel as **Exploration** or **Exploitation**, the chosen arrow gets a purple outline, and the running totals appear in the statistics. Exploration moves are counted even when the random pick happens to coincide with the best action: the label describes *how* the move was chosen.

### Other agents

- **Policy Search** has no ε. Each move is labelled *Sampled top action* (the most probable one was drawn), *Sampled other action*, or *No preference yet* (all probabilities equal). These feed the same two counters.
- **TD(0)** walks randomly by design, so every move is labelled *Random policy*.

---

## 5. Epsilon decay

### 5.1 The schedule

ε starts at **1.0** (every move random) and shrinks after **every finished episode**:

```
ε ← max(0.01, ε × 0.995)
```

The agent therefore begins by exploring almost exclusively and gradually shifts to exploiting what it has learned, never dropping below 1 % exploration. The constants are `EPS_DECAY = 0.995` and `EPS_MIN = 0.01` near the top of the script.

| Episode | ε used during that episode |
|---:|---:|
| 1 | 1.000 |
| 50 | 0.782 |
| 100 | 0.609 |
| 200 | 0.369 |
| 300 | 0.223 |
| 400 | 0.135 |
| 500 | 0.082 |
| ≈ 920 | 0.010 (floor reached) |

With the default 500 episodes ε ends near 0.08 and never reaches the floor. Run more than about 920 episodes to see it.

You can watch it live: the header shows `Episode n / max · ε 0.744`, and the reward chart draws ε as a dashed line on its own 0–1 axis at the right. Over a long run the share of random moves tracks ε closely (measured: about 85 % in episodes 1–100, 48 % in 101–200, 11 % in 401–500).

### 5.2 Controls

- **Epsilon ε (start)**: the starting value, default 1.00.
- **Decay ε after every episode**: on by default. Untick it for a constant ε (e.g. the old 0.1).
- If you choose a starting ε below 0.01, the floor does not raise it (otherwise ε = 0 would become 0.01 after the first episode).
- Both controls are hidden for Policy Search and TD(0), which do not use ε.

### 5.3 What to expect

- **Early episodes** look chaotic: long random walks, many wall bumps, often hitting the step limit. This is intended. It is how the agent finds the destination at all.
- **Middle episodes** show the route sharpening: the best-action outlines (black) line up from start to destination while a growing share of moves still wanders.
- **Late episodes** are almost all exploitation and succeed nearly every time.

Compared with a fixed ε = 0.1, the decaying schedule costs more steps (Q-Learning needed roughly 20 k total steps instead of 11 k on 9×9) because the first ~100 episodes are mostly random, in exchange for a broader early look at the maze.

### 5.4 A known catch: SARSA with ε = 1 on 18×18

SARSA learns the value of the policy it follows. During the long, almost-random opening phase that policy bumps into walls constantly (−5 each), and those costs get written into the values and take a long time to wash out. Measured over 30 random mazes with the default settings and 500 episodes:

| Agent | 9×9: found a route (ε 1 with decay) | 18×18: found a route (old fixed ε 0.1 → ε 1 with decay) |
|---|---:|---:|
| Q-Learning | 30 / 30 | 30 / 30 → 30 / 30 |
| SARSA | 28 / 30 | 26 / 30 → **5 / 30** |

Q-Learning is unaffected because its target ignores the exploratory move. For SARSA on 18×18 any one of these fixes it: untick "Agent may bump into walls", lower the starting ε to about 0.3, or raise γ to 0.99. The app suggests this when a SARSA run ends without a route.

---

## 6. Reading the visualisation

### Diamond cells ("Reveal Q-Values")

With **Reveal Q-Values** ticked, every traversable cell shows four arrows arranged as a diamond around a centre dot:

```
        ↑
     ←  ·  →
        ↓
```

| Visual | Meaning |
|---|---|
| Arrow colour | Value of that action: red = negative, green = positive, grey = 0 / not yet learned |
| Number on the arrow | The value (the **Numbers** toggle shows or hides them; hidden automatically on tiny cells) |
| **Thick black outline** | Best-known action in that cell right now |
| **Purple outline** | Action the agent just took |
| Dashed grey arrow | Blocked move (wall or edge); with wall bumps off it is crossed out instead |
| Hover a cell | Tooltip with every action's exact value and how many times it was tried |

The panel adapts to the selected agent:

- **Policy Search**: arrows show `π(a|s)` in %, shaded blue; the hover tooltip adds `θ` and the baseline `b(s)`.
- **TD(0)**: a single diamond per cell showing `V(s)`.

### During training

- The purple agent moves cell to cell; the cells it has crossed this episode turn light blue (the *explored route*). The route resets every episode.
- A pop-up shows each move's reward (at speeds 1–5); the **Current decision** panel shows the move, its label, the reward, and the live update, for example `Q((1,5),↓) = 0.00 + 0.5 × [(−1.00) + 0.9 × 0.00 − 0.00] = −0.50`.
- When an episode ends, a banner shows its outcome, steps and total reward, then the agent jumps back to the start and the next episode begins. At speeds 7–10 the banner is skipped, but every episode is still drawn.

### After training

- **Greedy policy & route** turns on automatically. The best action per cell is shown as a dark arrow and the route from start to destination is painted **yellow**, clearly different from the light-blue per-episode paths.
- **Replay learned route** walks that route with no exploration and no learning, and reports its steps and total reward next to the shortest possible.
- Values, probabilities and visit counts stay available for inspection (hover, or right-click a cell for the full table). **Shade cells by visit count** adds a purple heat map of where the agent has been.
- **Replay Training** reruns the same experiment from episode 1 with the same random seed, so you get exactly the same run again.

### Statistics

| Stat | Definition |
|---|---|
| Episode / maximum | Current episode and the configured total |
| Current step | Steps taken this episode, out of the step limit |
| Current episode reward | Running sum of rewards this episode |
| Best episode reward | Highest total reward of any finished episode |
| Average reward | Mean total reward over finished episodes |
| Success rate / Successful episodes | Finished episodes that reached the destination |
| Exploration / Exploitation actions | Move counts by label (see §4) |

The chart plots each episode's reward (green = reached destination, red = hit the step limit) with a 20-episode moving average. All numbers come from the actual run; nothing is precomputed.

### Compare agents

Each finished Q-Learning, SARSA or Policy Search run is stored. The panel overlays their 20-episode moving average rewards (different colours *and* dash patterns) and tabulates:

- **Reliable from**: the first episode after which at least 18 of the last 20 episodes succeeded.
- **Success**: share of all episodes that reached the destination.
- **Late reward**: average reward over the last 50 episodes.
- **Total steps**: a rough measure of sample cost.
- **Route**: length of the final greedy route.

The comparison is cleared when the maze or the wall-bump setting changes, since runs on different mazes cannot be compared. TD(0) is left out because it only predicts.

---

## 7. Controls and defaults

| Control | Default | Notes |
|---|---|---|
| Agent type | Q-Learning | Grouped as value-based, policy-based, prediction only |
| Max episodes | 500 | 1–20 000 |
| Step limit | 200 (9×9) / 800 (18×18) | Episode ends as a failure at this many steps |
| Learning rate α | 0.5 | Policy Search uses its own slider: 0.005 (0.001–0.05) |
| Epsilon ε (start) | 1.00 | Q-Learning and SARSA only |
| Decay ε | on | ε ← max(0.01, ε × 0.995) per episode |
| Discount γ | 0.90 | |
| Entropy bonus η | 1.0 | Policy Search only |
| Learned baseline | on | Policy Search only |
| Agent may bump into walls | on | Off = only valid moves are offered |
| Speed | 5 | 1 = one decision per 1.1 s; 9–10 draw many steps (up to a whole episode) per frame |

Parameters are editable only while idle; **Reset** returns to idle (learned values are discarded, the maze is kept). Changing the agent type resets automatically, so an experiment never mixes algorithms. Maze controls (9×9 / 18×18, obstacle count, randomise, clear, click-to-edit start/target/obstacles, inspect) are unchanged from the Maze Solver.

### Suggested settings

| Goal | Settings |
|---|---|
| Watch individual decisions | 9×9, any agent, speed 1–3 |
| Standard comparison | 9×9, defaults for Q-Learning and SARSA, Policy Search defaults, same maze |
| 18×18 | Q-Learning: defaults. SARSA: untick wall bumps (or start ε at 0.3). Policy Search: γ = 0.99, α = 0.002, η = 3 |
| See a TD(0) route emerge | 9×9, γ = 1, α ≈ 0.1 |
| See ε reach its floor | Max episodes ≥ 1000 |

---

## 8. Code layout

Everything is in one file, in separate sections of the script:

| Section | Responsibility |
|---|---|
| Configuration | `REWARDS`, `EPS_DECAY`, `EPS_MIN`, `BASELINE_RATE`, per-agent `ALPHA` ranges, `SPEEDS`, algorithm descriptions |
| Maze model | The shared grid state `S`, transitions, BFS shortest path (also gives the solvable badge) |
| Environment | `Env.step(s, a)` returns next state, reward, and whether it was blocked or terminal |
| Learning (`Trainer`) | All RL maths, **no DOM access**: action selection, the four update rules, ε decay, greedy policy and route extraction, statistics, seeded random numbers (mulberry32) |
| Rendering | Board, diamond overlay (inline SVG per cell), agent, pop-ups, charts, comparison panel |
| Controller | Timer-driven animation (`setTimeout`, never a blocking loop), pause/resume, replay, reset |
| Maze editing | Randomise, click editing, size switch (from the Maze Solver) |

A `window.__rl` object exposes the internals (`Trainer`, `Env`, state) for testing from the browser console, e.g. to run a headless training loop and read the Q-table.

---

## 9. How it was verified

- Each update rule was recomputed independently, step by step, over full runs of Q-Learning, SARSA and TD(0) and matched exactly; every reward and every restart-at-start was checked.
- The REINFORCE update was compared against a numerical (finite-difference) gradient of the objective, for baseline on/off, entropy on/off and wall bumps on/off. The largest relative error was about 3·10⁻⁸. Policy parameters never change mid-episode.
- The ε schedule was checked episode by episode against `max(0.01, 0.995ᵏ)`, and the measured share of exploratory moves was compared with the mean ε.
- With decay switched off, Q-Learning, SARSA, Policy Search and TD(0) reproduce the previous version's results exactly for the same maze and seed.
- Route-quality figures in this README come from runs on 20–30 random mazes per setting and will vary from maze to maze.
