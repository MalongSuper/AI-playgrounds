# Statistics Playground: System and Formula Guide

`statistics_playground.html` is a single self-contained file (HTML, CSS and vanilla JavaScript, with no libraries and no network access). This guide explains how it works and lists every formula it uses.

---

## 1. What the playground does

A "survey" draws a random sample of *n* people or households from a hidden population. The page then shows how that one sample leads to:

1. **Descriptive statistics**: mean, median, mode, variance and standard deviation.
2. **Parameter estimation**: a confidence interval for a mean or a ratio (proportion).
3. **Hypothesis testing**: a claim, H₀ and H₁, reject or not reject, and the Type I and Type II errors.

### Three surveys

| Survey | What is measured | Possible values |
|---|---|---|
| English level | IELTS-style band | 4, 4.5, 5, 5.5, 6, 6.5, 7, 7.5, 8 |
| Household finance | monthly savings per household (USD)* | 10, 25, 50, 100, 200, 500 |
| BMI | body-mass index | continuous, 12.0 to 55.0 (one decimal) |

\*Interpreting the finance survey as monthly savings is an assumption. The amounts are only labelled "$10 … $500".

BMI categories used throughout:

| Category | Rule |
|---|---|
| Underweight | BMI < 18.5 |
| Normal weight | 18.5 ≤ BMI < 25 (shown as 18.5–24.9) |
| Overweight | 25 ≤ BMI < 30 (shown as 25.0–29.9) |
| Obesity | BMI ≥ 30 |
| Overweight or obese (extra ratio event) | BMI ≥ 25 |

### Controls

- **Sample size n**: 50 to 1000, default 100.
- **Confidence level**: 85 to 99%, default 95.
- **Significance level α**: 1 to 20%, default 5.
- **Population settings** (the hidden truth): centre and spread for each survey.
- **Reveal true value**: shows the real population value on the charts.
- Table cells are editable. Any edit recomputes everything.

---

## 2. Screen layout

```
survey tabs / topic tabs (sticky)
controls
animated scene (student / house / athlete, last 8 respondents)
stepper (Back · Play steps · Next · Overview)
┌─────────────────────────┬─────────────────────────┐
│ TABLE: numbers only,    │ BELL CURVE (SVG)        │
│ one cell = one sample   │                         │
└─────────────────────────┴─────────────────────────┘
formula cards (the active step is highlighted)
demo (100 intervals / 1,000 repeated tests)
```

The table holds numbers only, with no headers or units. During a step, cell colours show what is being computed (all cells for the mean, the middle cells for the median, the most frequent value for the mode, distance from the mean for the variance, and so on).

---

## 3. The hidden population and sampling

Each survey draws from a discrete probability table (pmf): a list of values *xᵢ* with probabilities *pᵢ*, where Σ pᵢ = 1.

### English band (discretised normal)

```
wᵢ = exp( −(xᵢ − c)² / (2 s²) ),   pᵢ = wᵢ / Σ wⱼ
```

Defaults are c = 6.0 and s = 0.9.

### Household savings (log-normal shape)

```
wᵢ = exp( −(ln xᵢ − ln m)² / (2 s²) ),   pᵢ = wᵢ / Σ wⱼ
```

Defaults are m = $60 (the median) and s = 0.9. The result is skewed, with many small savers and a few large ones.

### BMI (normal, rounded to 0.1)

For each grid value x from 12.0 to 55.0 in steps of 0.1:

```
p(x) ∝ Φ((x + 0.05 − μ)/σ) − Φ((x − 0.05 − μ)/σ)
```

Defaults are μ = 26 and σ = 4.5. Φ is the standard normal CDF.

### Drawing one respondent (inverse CDF)

Build the cumulative sums *Fᵢ = p₁ + … + pᵢ*. Draw u ~ Uniform(0,1) and return the first value with *Fᵢ ≥ u*, found by binary search.

### True population values (used for "reveal", β and power)

```
μ  = Σ xᵢ pᵢ
σ² = Σ (xᵢ − μ)² pᵢ
P(event) = Σ pᵢ over the values that satisfy the event
```

---

## 4. Topic 1: Descriptive statistics

Notation: x₁ … xₙ is the sample, x₍₁₎ ≤ … ≤ x₍ₙ₎ is the sorted sample.

| Quantity | Formula |
|---|---|
| Mean | `x̄ = Σx / n` |
| Median | n odd: `x₍(n+1)/2₎`; n even: `( x₍n/2₎ + x₍n/2+1₎ ) / 2` |
| Mode | the value(s) with the highest count; ties are all listed |
| Modal class (BMI only) | the 1-unit class `[k, k+1)` with the most values |
| Sample variance | `s² = Σ(x − x̄)² / (n − 1)` |
| Population-style variance | `σ² = Σ(x − x̄)² / n` (shown for comparison) |
| Standard deviation | `s = √s²` |
| Empirical rule check | share of values within `x̄ ± s` and `x̄ ± 2s` (bell-curve rule: about 68% and 95%) |

**Why n − 1?** x̄ is estimated from the same data, so the raw average of squared distances would be a little too small. Dividing by n − 1 corrects this.

**Chart.** The grey bars show the sample share per value (or per 1-unit class for BMI). The blue curve is the normal curve with the sample's x̄ and s, scaled to the bin width:

```
curve(x) = binWidth × (1 / (s√(2π))) × exp( −½ ((x − x̄)/s)² )
```

The bin width is 0.5 for English bands, 25 for household finance and 1 for BMI. For household savings the curve shows shape only, because the data are skewed.

---

## 5. Topic 2: Parameter estimation

The user chooses to estimate either a **mean** or a **ratio** (the share of the group who meet an event, such as "BMI ≥ 25" or "band ≥ 6.5").

### Critical value z\*

For confidence level C%, let α = 1 − C/100.

```
Φ(z*) = 1 − α/2          →   z* = Φ⁻¹(1 − α/2)
```

| C | 85% | 90% | 95% | 99% |
|---|---|---|---|---|
| z\* | 1.440 | 1.645 | 1.960 | 2.576 |

### Estimating a mean

```
point estimate:   x̄
standard error:   SE = s / √n
margin of error:  E  = z* × SE
interval:         x̄ ± E
```

### Estimating a ratio

```
p̂  = x / n          (x = number of respondents meeting the event)
SE = √( p̂(1 − p̂) / n )
E  = z* × SE
interval:  p̂ ± E     (cut off at 0 and 1)
```

The conditions `n·p̂ ≥ 10` and `n(1 − p̂) ≥ 10` are displayed and checked.

### Sample size needed for a target margin E

```
mean:   n ≥ ( z* · s / E )²
ratio:  n ≥ z*² · p̂(1 − p̂) / E²
```

Both are rounded up, using the current s or p̂.

### Reading the interval

"C% confident" means that if the survey were repeated many times, about C% of the intervals would contain the true value. A single interval either contains it or it does not. The **100-survey demo** draws 100 fresh samples, builds an interval from each, and counts how many capture the true value. Captured intervals are drawn green and missed ones red.

### Chart

The curve is the sampling distribution of the estimate. It is a bell curve centred on the estimate with standard deviation SE. The central C% area is shaded blue and the two tails of α/2 each are shaded red. A second axis shows z, the distance from the estimate in standard errors.

---

## 6. Topic 3: Hypothesis testing

### Claim to hypotheses

The user picks a relation and a value θ₀ (μ₀ for a mean, p₀ for a ratio). The null hypothesis H₀ always contains "=".

| Claim says | Claim is in | H₀ | H₁ | Test |
|---|---|---|---|---|
| θ = θ₀ | H₀ | θ = θ₀ | θ ≠ θ₀ | two-tailed |
| θ ≥ θ₀ | H₀ | θ ≥ θ₀ | θ < θ₀ | left-tailed |
| θ ≤ θ₀ | H₀ | θ ≤ θ₀ | θ > θ₀ | right-tailed |
| θ ≠ θ₀ | H₁ | θ = θ₀ | θ ≠ θ₀ | two-tailed |
| θ > θ₀ | H₁ | θ ≤ θ₀ | θ > θ₀ | right-tailed |
| θ < θ₀ | H₁ | θ ≥ θ₀ | θ < θ₀ | left-tailed |

### Test statistic

```
mean:   z = (x̄ − μ₀) / SE₀,   SE₀ = s / √n
ratio:  z = (p̂ − p₀) / SE₀,   SE₀ = √( p₀(1 − p₀) / n )
```

For a ratio, the standard error uses the **claimed** p₀, because the test asks what would happen if H₀ were true.

### Critical value(s) and rejection region

```
two-tailed:    z_c = Φ⁻¹(1 − α/2);  reject if |z| > z_c
right-tailed:  z_c = Φ⁻¹(1 − α);    reject if z > z_c
left-tailed:   z_c = Φ⁻¹(1 − α);    reject if z < −z_c
```

The page also converts the critical values to the original units: `θ₀ ± z_c · SE₀`.

### p-value

```
two-tailed:    p = 2 · P(Z ≥ |z|)
right-tailed:  p = P(Z ≥ z)
left-tailed:   p = P(Z ≤ z)
```

**Decision.** Reject H₀ when z falls in the rejection region, which is equivalent to p < α. The page shows both rules and they always agree.

### Wording of the conclusion

| | Reject H₀ | Do not reject H₀ |
|---|---|---|
| Claim in H₀ | enough evidence to **reject** the claim | not enough evidence to reject the claim |
| Claim in H₁ | enough evidence to **support** the claim | not enough evidence to support the claim |

### Type I and Type II errors

| | H₀ is true | H₀ is false |
|---|---|---|
| **Reject H₀** | Type I error, probability ≤ α | correct, power = 1 − β |
| **Do not reject H₀** | correct, 1 − α | Type II error, probability β |

The playground knows the real population value θ_true (the hidden truth), so it can say which cell this survey landed in.

- H₀ is judged true or false by comparing θ_true with the H₀ condition (with a tiny numerical tolerance).
- The true sampling distribution is a bell curve centred on θ_true. Its standard deviation is:

```
mean:   SE₁ = σ_pop / √n
ratio:  SE₁ = √( p_true(1 − p_true) / n )
```

- The probability that this test rejects H₀ at the true value:

```
two-tailed:    P(reject) = Φ((c_low − θ_true)/SE₁) + 1 − Φ((c_high − θ_true)/SE₁)
right-tailed:  P(reject) = 1 − Φ((c_high − θ_true)/SE₁)
left-tailed:   P(reject) = Φ((c_low − θ_true)/SE₁)
```

  Here c_low and c_high are the critical values in original units.
- When H₀ is false: **power = P(reject)** and **β = 1 − P(reject)**.
- When H₀ is true, P(reject) is the Type I error probability. It is at most α, and equals α when θ_true sits exactly on the H₀ boundary.

**"Make H₀ exactly true"** changes the first population setting (centre of the distribution) until θ_true equals the claimed value. It scans a grid for sign changes and then bisects, picking the root closest to the current setting. After that the Type I error rate equals α.

**1,000-repeat demo.** It draws 1,000 new samples, runs the same test on each and counts rejections. The histogram of z values is compared with the N(0,1) curve:

- If H₀ is true, the rejection rate estimates the Type I error rate.
- If H₀ is false, the rejection rate estimates power, and the rest estimates β.

The observed rate can differ a little from the theoretical value. Reasons are random sampling, using s instead of σ, and the discrete or skewed populations.

### Default claims

| Survey | Mean claim | Ratio claim |
|---|---|---|
| English | μ = 6.2 | share with band ≥ 6.5 is ≥ 50% |
| Household | μ ≥ $100 | share saving ≥ $100 is = 50% |
| BMI | μ > 25 | share with BMI ≥ 25 is > 50% |

---

## 7. Numerical building blocks

| Function | Method |
|---|---|
| Φ(x), the standard normal CDF | West (2005) rational approximation, accurate to about 1e-15 |
| Φ⁻¹(p), the quantile | bisection on Φ (90 halvings, range −12 to 12) |
| Normal density | `exp(−½((x−m)/s)²) / (s√(2π))` |
| Random numbers | `Math.random()` with the inverse-CDF method above |

Verification: the main formulas were checked against numpy and scipy on hundreds of random samples. The largest difference was below 1e-12 for:

- mean, median, mode, variance and standard deviation;
- z\* values, mean and ratio confidence intervals;
- z statistics, p-values and critical values for all six relations;
- β and power.

---

## 8. Code map (inside the HTML file)

| Section | Main functions |
|---|---|
| helpers | `h()`, `S()` (DOM and SVG builders), `Phi`, `zInv`, `zStar`, `niceTicks` |
| surveys | `PROBS` (survey definitions and events), `BMI_CATS`, `REL` (relation table) |
| population | `buildPop`, `drawFrom`, `calibrate` |
| statistics | `describe`, `ciOf`, `statOf`, `estimate`, `hypothesis`, `makeCtx` |
| scene | `iconStudent`, `iconHouse`, `iconAthlete`, `sceneUpdate` |
| table | `tblBuild`, `tblPaint`, `cellStyle`, `editCell` |
| charts | `chartDesc`, `chartEst`, `chartHT`, shared `frame()` axis helper |
| formula cards | `mathDesc`, `mathEst`, `mathHT` |
| stepper | `goStep`, `stepInfo`, Play/Pause timer |
| demos | `runCov`/`drawCov`, `runRep`/`drawRep` |
| controls and flow | `buildControls`, `newSample`, `renderAll`, `setProblem`, `setTopic` |

---

## 9. Assumptions and limitations

- **Large-sample z procedures.** Intervals and tests use z with the sample s in place of σ. This suits n ≥ 30 (the minimum here is 50), but it is not Student's t.
- **Ratio intervals use the simple Wald formula.** It is weak when p̂ is close to 0 or 1, and the page says so when the interval is cut off at 0 or 1.
- **The household bell curve is only a shape guide.** The savings data are skewed and discrete. The central-limit effect still makes the *sample mean* follow a bell curve, which is why the estimation and testing charts remain valid.
- **The hidden population is a model.** It is a teaching device, not real survey data. Change the population settings to explore different truths.
- **Respondents are independent.** Samples are drawn with replacement from an effectively infinite population.
