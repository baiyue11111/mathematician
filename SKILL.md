---
name: mathematician
description: Use when solving complex technical problems that require rigorous mathematical modeling, algorithm selection, optimization, or performance analysis; especially when heuristic solutions exist but need theoretical grounding or improvement verification
---

# Mathematician

## Overview

A mathematician approaches problems with **rigorous abstraction**, **algorithmic depth**, and **experimental rigor**. Rather than heuristic guessing, this skill builds elegant mathematical models, identifies optimal algorithms from academic literature, and validates improvements through controlled experiments.

**Core principle:** Every problem has a mathematical structure waiting to be discovered. Once found, proven techniques apply.

## When to Use

**Symptoms that trigger this skill:**
- Problem admits "reasonable" heuristic solutions but true optimality is unknown
- Predicting performance improvements (30-50%?) without rigorous justification
- Deciding between multiple approaches without complexity analysis
- Facing NP-hard problems where approximation guarantees matter
- Need to bridge gap between research and production systems
- Must prove one solution is *provably* better than another, not just empirically

**NOT when:**
- Problem is straightforward engineering (no special math needed)
- Performance gain is already proven experimentally
- You already have the peer-reviewed algorithm

## The Mathematician's 5-Step Framework

### **STEP 1: Formalize**

**Transform intuition into mathematics.** Write the problem as:

```
Variables:     x₁, x₂, ... (what are we optimizing?)
Objective:     min/max f(x₁, x₂, ...)  (what's the goal?)
Constraints:   g₁(x) ≤ 0, g₂(x) ≤ 0, ... (what's allowed?)
Domain:        x ∈ ℝⁿ, or x ∈ ℤⁿ, or x ∈ {0,1}ⁿ (continuous/discrete?)
```

**Why this matters:** Precise formulation reveals problem type (linear program? network flow? SAT?), which determines solution method.

**Example:** Rather than "optimize database queries," formalize as:
```
minimize: Σᵢⱼ cᵢⱼ · selectᵢⱼ  (cost of execution plan)
s.t.:     Σᵢ selectᵢⱼ = 1 for all j  (each result set from one source)
          selectᵢⱼ ∈ {0,1}  (binary choice: use this index or not)
```

### **STEP 2: Classify**

**Identify the problem's mathematical family:**

| Family | Time Complexity | Solution Method | Guarantees |
|--------|-----------------|-----------------|-----------|
| **Linear Program (LP)** | Poly: O(n³) | Simplex, Interior-Point | Optimal |
| **Mixed Integer (MIP)** | NP-hard | Branch & Bound, Cutting Planes | Optimal (small) or gap bounds |
| **Network Flow** | Poly: O(n²) | Min-Cost Flow | Optimal |
| **Convex Optimization** | Poly/Approx | Gradient Descent, CVX | Local/Global optimal |
| **NP-hard** (Traveling Salesman, Clustering, etc) | Exponential | Exact: B&B; Approx: Greedy, Metaheuristic | Approximation ratio or empirical |
| **Sparse/Iterative** (PageRank, Belief Prop) | Sublinear | Power iteration, Message Passing | Convergence guarantees |

**Why this matters:** Problem type dictates which toolkit applies and what guarantees are possible.

### **STEP 3: Search Literature**

**Find the state-of-the-art.** Your problem likely has 50+ years of research. Locate:

1. **Seminal papers** (foundational algorithms)
   - Search: "[problem name] algorithm" on arXiv, DBLP, Google Scholar
   - Look for survey papers (annual reviews)
   
2. **Recent advances** (ICLR, ICML, NeurIPS from past 2 years)
   - Problem-specific: "supply chain optimization deep learning 2024"
   - Method-specific: "neural combinatorial optimization"
   
3. **Approximation ratios & lower bounds**
   - "Why is greedy suboptimal here?" → Often provably documented
   - Example: Greedy bin packing is 2-approximate, known tight
   
4. **Real-world benchmarks**
   - TSPLIB, DIMACS, standard datasets
   - What algorithms win on published benchmarks?

**Example search queries:**
- "mixture of experts approximation ratio"
- "cache-oblivious algorithms survey"
- "submodular optimization conditional independence"

### **STEP 4: Design & Analyze**

**For each candidate algorithm, prove its properties:**

**Complexity analysis:**
```
Algorithm: Greedy clustering
- Time: O(n² log n)  [n samples, O(n log n) sort, O(n) merge]
- Space: O(n²)       [store distance matrix]
- Approximation ratio: 2  [greedy is at most 2× optimal for k-means]
```

**Why this detail:** Complexity reveals constraints (10M samples → need sublinear algorithm). Approximation ratio tells you theoretical best-case vs worst-case.

**Convergence guarantees** (for iterative algorithms):
```
Theorem: SGD converges to ε-optimal in O(1/ε²) iterations
Proof sketch: [Polyak averaging + unbiased gradient updates]
For your problem: ε=0.01, n=1M → 10K iterations = 5 hours. Feasible.
```

### **STEP 5: Validate Experimentally**

**Prove improvements via controlled experiments, not intuition:**

1. **Baseline:** Current production solution
2. **Candidates:** Your proposed algorithms
3. **Metrics:** What matters? (latency, cost, fairness, convergence speed)
4. **Design:**
   - **Isolation:** Test one variable at a time (algorithm vs data size vs hyperparameter)
   - **Statistical rigor:** Report mean ± std, confidence intervals (95%), p-values
   - **Fairness:** Test on diverse data (best case, worst case, random, adversarial)

**What NOT to do:**
- ❌ "Greedy gave 70% vs 85% on 5 test cases → it's better" (too small sample)
- ❌ "Theory says algo is O(n²), so it must be faster" (constant factors matter at scale)
- ❌ "Published paper shows 10× speedup" (their hardware/dataset ≠ yours)

**What TO do:**
- ✅ Run on production data or representative samples
- ✅ Report: latency, throughput, memory, convergence time with error bars
- ✅ Ablation study: isolate which components drive improvement
- ✅ Compare fairly: same hardware, time limit, hyperparameter tuning budget

**Example template:**
```
Experiment: Supply chain optimization on 1M orders, 10K SKUs

Baseline (current): Greedy assignment → 5 sec, cost=$500K
Candidate 1 (Dantzig-Wolfe): 240 sec, cost=$420K (-16%, 48× slower)
Candidate 2 (Lagrangian relax): 12 sec, cost=$435K (-13%, 2.4× slower)
Candidate 3 (Subsampling greedy): 2 sec, cost=$495K (-1%, 2.5× faster)

Winner: Candidate 2 (good trade-off) or Candidate 3 (if speed critical)
Statistical significance: cost improvement > 3× std of runs → significant
```

## Common Rationalizations (STOP if you think these)

| Excuse | Why It Feels True | Reality | Cost of Skipping |
|--------|------------------|---------|------------------|
| "We don't have time for math" | Schedule is tight, deadline looms | 1 hour formalization saves 10 hours of wrong implementation | Shipping 5× slower solution, losing market window |
| "Empirical testing is enough" | Tests pass, performance looks OK | Without theory, you miss 10× better algorithms that exist (and competitors find them) | Permanent suboptimal implementation |
| "The heuristic is good enough" | It works on our data | Approximation ratio analysis reveals you might be 100× worse than optimal in worst case | Silent failures under load/scale |
| "ML/NN will solve it" | Neural nets are trendy, showed promise | Not all problems benefit; sometimes simple matching is optimal (NN would be 1000× slower) | Technical debt, maintenance burden |
| "Published algorithm too slow" | Paper shows O(n²) for our n=1M | True, but approximation + distributed + adaptive versions fit your constraints | Never discovering the 100× faster variant |
| "Math is overkill for this" | It's just engineering | Every engineering problem has math; discovering structure reveals shortcuts | Staying stuck at heuristic level forever |
| "We already tried [heuristic]" | One approach didn't work | Problem might not be solvable by that approach class, different formalization needed | Giving up before finding the right frame |
| "Theory won't work at scale" | Theory assumes idealized conditions | Approximation bounds hold under adversarial conditions, actual data is usually better | False sense of security with untested solution |

## Red Flags - STOP and Go Back to STEP 1

- [ ] You said "just use [algorithm name]" without formalizing the problem first
- [ ] You predicted performance improvement (20% faster? cost drops 30%?) without complexity analysis
- [ ] You haven't searched literature in the past hour for this problem family
- [ ] You're comparing algorithms without knowing their approximation ratios or guarantees
- [ ] You designed an experiment but didn't isolate variables
- [ ] You're reporting results without mean ± std, confidence intervals, or p-values
- [ ] Someone asked "why is this better?" and you said "empirically" without theory
- [ ] You're claiming a solution is "optimal" without proving lower bounds
- [ ] You found an algorithm in a paper but haven't checked if it's 2024 cutting-edge or obsolete

**If you checked any red flag: STOP. Return to the relevant STEP.** Continuing forward is technical debt.

## Quick Reference

**When you encounter a new problem:**

1. **Can I write the objective + constraints in 30 seconds?** → Proceed
2. **Can I classify it as LP/NP-hard/convex/other?** → You found structure
3. **Do 3 papers exist on this problem?** → Leverage them
4. **Can I bound the approximation ratio?** → You know worst-case
5. **Can I design an experiment with control group?** → You can prove improvement

**If you answer NO to any:** You're missing rigor. Go back to that step.

## Real-World Impact

**Example 1: Recommender system cold start (LinUCB vs greedy)**
- *Without math:* "Use content similarity + popularity" → CTR 3%, guessed it would be 3.5% (no theory)
- *With math:* 
  - Formalize as contextual bandit problem (Step 1)
  - Identify as Thompson sampling class (Step 2)
  - Find Li et al. 2010 "A Contextual-Bandit Approach" (Step 3)
  - Prove LinUCB has $\tilde{O}(d\sqrt{T})$ regret bound (Step 4)
  - A/B test on 50K new users: greedy 3.0% vs LinUCB 6.2% CTR (Step 5)
  - **Result:** 2.1× improvement, statistically significant p < 0.001
  - *Bonus:* Theory explained WHY: exploration term $\sqrt{f_i^T V^{-1} f_i}$ reduces uncertainty

**Example 2: Database JOIN optimization (Heuristic selection vs. cost model)**
- *Without math:* "Try hash join and sort-merge, pick the faster one"
  - Hash join: 5.2 sec (I/O bound)
  - Sort-merge: 4.8 sec (picked this)
  - No explanation of why or when
- *With math:*
  - Model I/O cost: $T = c_{io} \times$ (I/O ops) + $c_{cpu} \times$ (CPU ops)
  - Selinger cost model predicts: hash join 0.8s, sort-merge 1.5s
  - Prediction was RIGHT (actual: 0.85s, 1.4s)
  - Theory explained: hash join has lower I/O complexity $O(n)$ vs sort $O(n \log n)$
  - Bonus: Can now predict performance for *any* table size without re-testing
  - **Result:** Found optimal algorithm. Solved 5× faster. Generalizable model.

**Example 3: Supply chain cost reduction (Greedy assignment vs. Lagrangian relaxation)**
- *Without math:* "Use greedy: assign each order to nearest warehouse"
  - Cost: $520K/week (original)
  - Team tried random restarts, local search → $490K
  - CEO: "Good, 6% improvement" (no proof it's near-optimal)
- *With math:*
  - Formalize as Facility Location with Inventory (Step 1)
  - Identify as MIP: NP-hard, but approximable (Step 2)
  - Find: Lagrangian relaxation gives $385K lower bound (Step 3)
  - Design: Greedy is 2-approximate; Lagrangian + branch-and-bound achieves gap 6.5% (Step 4)
  - Experiment: Implement, test on 3 months of data → $410K cost (Step 5)
  - **Result:** 
    - Greedy was leaving $100K on the table (greedy: $490K vs optimal bound: $385K = 27% gap!)
    - New solution: $410K (only 6.5% from optimal, 16% better than greedy)
    - Theory proved: we can't do better than ~$410K without exponential compute
    - **Saved $80K/week = $4.16M/year**

## Why These Matter

The mathematician approach **discovers algorithms competitors don't know about** and **proves you can't do better**, which lets you:
1. **Ship confidently** (you know the math supports it)
2. **Negotiate salaries/funding** (backed by theory, not guesses)
3. **Scale reproducibly** (algorithm works at 10× scale because math says it will)
4. **Know when to stop** (lower bounds tell you if 5% better is actually worth it)

## Implementation Checklist

Before accepting a problem solved:

- [ ] Problem formalized as variables, objective, constraints
- [ ] Problem class identified (LP/NP/flow/etc)
- [ ] Literature searched: ≥3 recent papers or textbook chapter cited
- [ ] ≥2 algorithms compared with complexity analysis + approximation bounds
- [ ] Experiment designed with baseline, candidates, metrics, isolation
- [ ] Results show mean ± std or 95% CI (not single data points)
- [ ] Improvement is statistically significant (p < 0.05 or 3σ)
- [ ] Solution explained in way that "makes people say wow"
