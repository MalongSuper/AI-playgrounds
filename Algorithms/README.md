# Interactive Algorithm Playground

An educational web app that shows classic algorithms running step by step. It is a single file, `algorithm_playground.html`, with no installation and no external dependencies. Open it in a web browser.

## Using the system

Each problem has its own tab.

| Control | Action |
|---|---|
| Play / Pause | Run or stop the animation (`Space`) |
| Previous / Next | Move one step (`←` / `→`) |
| Reset | Return to the first step |
| Jump to result | Go to the last step |
| Speed and slider | Change the speed or move to any step |

Every tab shows the **current step** (decision and calculation), the **pseudocode**, and the **final result**, which appears only after the last step.

---

## 1. Knapsack Problem

**Problem.** A grocery bag holds at most `W` units of weight. There are `n` vegetables, each with a weight `wᵢ` and a profit `pᵢ`. Choose what to put in the bag to get the most profit.

```
maximize    Σ pᵢ · xᵢ
subject to  Σ wᵢ · xᵢ ≤ W
```

| Variant | Meaning of `xᵢ` | Method |
|---|---|---|
| Fractional (default) | `0 ≤ xᵢ ≤ 1`, items can be cut | Greedy |
| 0/1 | `xᵢ = 0` or `1`, whole items only | Dynamic programming |

**Greedy.** Compute each ratio `pᵢ / wᵢ`, sort from highest to lowest, and take items in that order. Cut the first item that does not fit to fill the bag exactly. This is optimal for the fractional problem. Time: `O(n log n)`.

**Dynamic programming.** `dp[i][c]` is the best profit using the first `i` items with capacity `c`.

```
dp[0][c] = 0
dp[i][c] = dp[i-1][c]                                   if wᵢ > c
dp[i][c] = max(dp[i-1][c], pᵢ + dp[i-1][c - wᵢ])        otherwise
```

The chosen items are found by tracing back from `dp[n][W]`. Time and space: `O(nW)`.

**Inputs.** 5–20 items. Weights, profits and capacity are integers from 10 to 99.

**Default example.** Fractional: 198. 0/1 with dynamic programming: 165. Greedy with whole items: 159, so greedy is not always optimal for 0/1.

---

## 2. Closest Pair of Points

**Problem.** Given airplanes at points `(x, y)`, find the two with the smallest distance between them.

```
distance(a, b) = √((aₓ - bₓ)² + (a_y - b_y)²)
```

**Method: divide and conquer.**

1. Sort the points by `x`.
2. If there are 3 points or fewer, compare every pair.
3. Otherwise, split them into a left half and a right half, and solve each.
4. Let `d` be the smaller of the two answers.
5. Check the points within `d` of the dividing line, in `y` order, for a closer pair that crosses it.

Time: `O(n log² n)` as implemented, compared with `O(n²)` for checking every pair.

**Inputs.** 2–30 airplanes with integer coordinates from 10 to 99.

---

## 3. 8-Queens Problem

**Problem.** Place 8 queens on an 8×8 chessboard so that no two attack each other: no shared row, column or diagonal.

**Method: backtracking.** Place one queen per row, trying columns from left to right. If a square is attacked, try the next one. If a row has no safe square, go back and move the previous queen. Worst-case time: `O(N!)`.

Queens at `(r₁, c₁)` and `(r₂, c₂)` conflict if `c₁ = c₂` or `|r₁ - r₂| = |c₁ - c₂|`.

**Inputs.** Board size 4–10, first solution or all solutions (up to 8×8), and the first queen's column.

**Default example.** The first solution is `a1 e2 h3 f4 c5 g6 b7 d8`. The 8×8 board has 92 solutions.

---

## 4. Job Assignment and Scheduling

**Method: branch and bound.** The search is a tree of partial solutions. Each node has a **lower bound**, the least cost any solution below it could have. If that bound is not better than the best solution found so far, the whole branch is **pruned**. The next node can be chosen best-first, depth-first or breadth-first. Worst-case time is factorial, but pruning usually removes much of the tree.

### Job assignment

**Problem.** Assign `n` jobs to `n` workers, one job each, with the smallest total cost.

**Bound.** Cost so far, plus the cheapest unused job for each remaining worker.

**Default example.** Optimal cost 150.

### Job scheduling

**Problem.** One machine runs `n` jobs one at a time. Each job has a duration, a deadline and a penalty paid if it finishes late. Find the order with the smallest total penalty.

**Bound.** Penalty so far, plus the penalties of waiting jobs that would be late even if started next.

**Default example.** Order `J2 → J4 → J3 → J1`, total penalty 60.

**Inputs.** 3–6 jobs. Costs, durations, deadlines and penalties are integers from 10 to 99.
