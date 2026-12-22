# AI Playground: What Is AI? Logic & Reasoning

An interactive, single-file teaching tool (`ai-logic-reasoning-playground.html`) that shows how an AI system can **know**, **reason** and **explain** its conclusions. Open the file in any modern browser. There is no install, no server, no network access and no external library.

---

## 1. What is AI?

**Artificial intelligence** is software that does things we normally associate with thinking: deciding, recognising patterns, drawing conclusions, handling uncertainty and explaining why. There is no single technique behind it. This playground focuses on the *reasoning* side of AI, the part that can be inspected step by step:

| Family | Core idea | Where you see it here |
|---|---|---|
| **Symbolic / rule-based AI** | Knowledge is written as explicit IF-THEN rules; an engine applies them | Lab 1 |
| **Data mining / machine learning** | Patterns are discovered from many examples | Lab 2, Lab 3 (induction) |
| **Probabilistic AI** | Beliefs are numbers that update as evidence arrives | Lab 3 (abduction, Bayesian network) |
| **Causal AI** | Models *why* things happen, so it can answer "what if I change X?" | Lab 4 |

Every lab answers the same three questions:

1. **What does the system know?** The facts, data and rules it starts with.
2. **How does it reason?** The algorithm, shown as an animation and a step trace.
3. **Why this conclusion?** A plain-language justification you can trace back to the facts.

The aim is *explainable* AI: nothing is a black box, and every number on screen comes from a real algorithm running in your browser.

---

## 2. The four labs

### Lab 1: Computer Advisory (rule-based expert system)

*Concepts: knowledge base, inference engine, forward chaining, conflict resolution.*

You describe what you need (purpose, budget, mobility, battery life). Your answers become **facts**. A rule engine then recommends a computer from a catalogue of 15 machines.

- **Knowledge base:** your facts plus **24 production rules** (for example "IF budget is low AND purpose is gaming THEN relax the GPU requirement"). Rules carry a priority (salience).
- **Forward chaining:** the engine repeatedly finds every rule whose conditions are satisfied, forming the **conflict set**.
- **Conflict resolution:** when several rules could fire, one is chosen by *salience*, then *specificity* (more conditions wins), then rule order. A rule fires only once for the same facts (refraction).
- **Elimination:** incompatible machines are ruled out, each with the rule that excluded it. If nothing survives, relaxation rules loosen constraints.
- **Recommendation:** remaining machines are ranked by a weighted score.

Animation: knowledge base → inference engine → rule base → eliminated cards fade → recommendation.

### Lab 2: Supermarket Analytics (Apriori association rules)

*Concepts: frequent itemsets, support, confidence, lift, Apriori pruning.*

Customers fill carts and the system discovers which products are bought together.

- **Support** of an itemset = share of baskets containing it.
- **Candidate generation:** frequent k-itemsets are joined to build (k+1)-candidates.
- **Apriori pruning:** if any subset of a candidate is infrequent, the candidate is discarded without counting. For example `{butter, eggs}` is pruned because it cannot reach the support threshold.
- **Rules:** each frequent itemset is split into `A → B`.
  - **Confidence** = support(A∪B) ÷ support(A)
  - **Lift** = confidence ÷ support(B). Lift above 1 means the products appear together more often than chance.
- Defaults (20 % support, 60 % confidence, 20 sample baskets) give 8 frequent items, 7 pairs and 1 triple `{bread, butter, milk}`, with `{coffee} → {sugar}` as the top rule (lift 5.0).

You can select or deselect baskets, add or remove products, generate random baskets, and change both thresholds. A product network shows thicker links for stronger co-purchase.

### Lab 3: Weather Intelligence (four ways of reasoning)

*Concepts: deduction, induction, abduction, Bayesian networks.*

One set of observations (temperature, humidity, pressure, wind, cloud cover, recent trends) is given to four different reasoners, side by side:

| Method | Question it asks | How it works here |
|---|---|---|
| **Deduction** | "Which rules apply?" | 11 rules chain forward. Certain *if* the rules are right, silent if none match |
| **Induction** | "What happened on similar days?" | Searches a deterministic 420-day synthetic history for matching days, reports the rain rate with a Wilson confidence interval, and mines patterns |
| **Abduction** | "What best explains what I see?" | Scores six hypotheses (e.g. approaching storm, heat-driven thunderstorm) by likelihood. A hypothesis, not a forecast |
| **Bayesian network** | "How likely is rain or a storm, given everything?" | Six nodes (Pressure, Humidity, Wind, Cloud, Rain, Storm), exact inference by enumerating all 324 joint states |

Try ticking only *Cloud*, then also *Pressure*, to see **explaining away**: once low pressure explains the clouds, high humidity becomes a less likely explanation.

### Lab 4: Amusement Park Intelligence (causal inference)

*Concepts: correlation vs causation, DAG, confounders, do-operator, counterfactuals.*

A park manager asks what *really* makes visitors stay and spend. The lab is built on a **structural causal model**: 17 variables connected by 29 arrows (a **DAG**), one equation per variable, and 1,200 logged visits.

Three modes:

1. **Correlation vs cause.** Pick a pair (food → time at park, waiting time → total spending, food quality → satisfaction). The lab shows four estimates:
   - *Observed association* (raw data)
   - *Adjusted* for confounders (backdoor adjustment)
   - *Randomised experiment* (coin-flip groups, with a 95 % range)
   - *True effect* from the model's `do()`
   
   Example: busy days have long queues *and* high revenue, so the raw data suggests waiting makes people spend more (about +12.8). The real effect is slightly negative (about −0.12). The culprit is a **confounder**: visitors, popularity, weather, promotion and ticket price push both queues and spending up.
2. **Experiment `do(·)`.** Tick levers (food quality, price, ticket price, waiting time, popularity, visitors, promotion, stall location) or press a quick experiment. `do(X)` *sets* X and cuts the arrows into it. Effects propagate down the graph and the park animates the result. Metrics are compared (average time, satisfaction, food sales, activity participation, total spending), alongside an "observe vs do" comparison and a treatment/control test.
3. **Counterfactual.** Pick one customer and ask "what if the wait had been shorter / the food better / the stall elsewhere?" Three steps: **abduction** (infer that person's hidden noise), **action** (force the new value), **prediction** (replay the equations with the same noise).

Colour labels keep evidence honest: blue **OBSERVED** = logged data; amber **SIMULATED** = model output after an intervention; red **COUNTERFACTUAL** = one person's what-if.

---

## 3. How the workspace is organised

Every lab uses the same layout so you only learn it once.

```
┌──────────────┬────────────────────────────┬───────────────────┐
│ Scenario     │ Visual simulation          │ Reasoning         │
│ controls     │ (animated SVG)             │ inspector         │
│ inputs, Run  │                            │ facts, rules,     │
│ Reset        │                            │ step trace, calcs │
├──────────────┴────────────────────────────┴───────────────────┤
│ Results & explanation: metrics, plain language, key concepts  │
└───────────────────────────────────────────────────────────────┘
```

- **Run / Pause / Step / Reset** and a speed selector sit in the header. *Step* advances one reasoning step at a time.
- Dotted underlined terms show a glossary **tooltip** on hover.
- The **Know · Reason · Conclude** card in the bottom panel answers the three guiding questions for the run you just did.
- Some labs offer "re-run instantly when something changes" to explore how inputs affect conclusions.

---

## 4. How it is built

| Aspect | Detail |
|---|---|
| Delivery | One `.html` file: HTML, CSS, JavaScript and inline SVG only |
| Dependencies | None. Works offline |
| Structure | A small shared framework (registry, player, inspector, results panel, UI builders, tooltips) plus one self-contained module per lab |
| Algorithms | Real implementations, not scripted outcomes: forward chaining with conflict resolution, Apriori, rule/pattern/likelihood/Bayesian inference, structural causal simulation with OLS adjustment |
| Determinism | All sample data uses seeded random generators, so results are reproducible. Only decorative animation (walking customers) is random |
| Responsiveness | Three-column desktop layout that reflows for tablets and narrower screens |
| Theme | Plain white background |

---

## 5. Using it

1. Open `ai-logic-reasoning-playground.html` in a browser.
2. Choose a lab card on the landing page (or use the lab pills in the header).
3. Adjust the inputs on the left, press **Run**, and watch the centre panel.
4. Read the **Reasoning Inspector** for the exact facts, rules and calculations behind each step.
5. Use **Step** to go slowly, **Pause** to inspect, **Reset** to start over. Direct links such as `…html#/weather` open a lab immediately.

**Good experiments to try**

- Lab 1: set a tiny budget with demanding needs and watch relaxation rules appear.
- Lab 2: lower minimum support to 15 % and see rare products join the network.
- Lab 3: choose *No rule applies* to see deduction go silent while the other three still answer.
- Lab 4: run "Waiting time → Total spending", then switch to Experiment mode and apply *Halve waiting time*.

---

## 6. Limitations and honest notes

- All datasets are **synthetic**. They illustrate the method and are not real supermarket, weather or park data.
- Lab 3's probabilities and Lab 4's equations are hand-designed for teaching, so conclusions should not be used to forecast real weather or run a real park.
- Lab 4's randomised estimate for waiting time is statistically noisy (its range spans zero). That is the correct reading: the true effect is small.
- Causal conclusions are only as good as the causal graph. If an arrow or a hidden confounder is missing, the answer changes. That is the central lesson of Lab 4.

---

## 7. Glossary

| Term | Meaning |
|---|---|
| Knowledge base | Stored facts and rules the system can reason with |
| Inference engine | Component that applies rules to facts to derive new conclusions |
| Forward chaining | Start from known facts and fire rules until nothing new follows |
| Conflict resolution | Choosing which rule fires when several are applicable |
| Support / Confidence / Lift | How common, how reliable, and how surprising an association is |
| Deduction / Induction / Abduction | From rules to certain conclusions; from examples to patterns; from observations to best explanation |
| Bayesian network | Graph of variables with conditional probabilities, used to update beliefs |
| DAG | Directed acyclic graph: arrows from cause to effect, with no loops |
| Confounder | A variable that causes both X and Y, creating a misleading correlation |
| do-operator | Setting a variable by intervention rather than merely observing it |
| Counterfactual | A what-if about a specific individual in a world that did not happen |
| ATE | Average treatment effect: the average change caused by an intervention |
