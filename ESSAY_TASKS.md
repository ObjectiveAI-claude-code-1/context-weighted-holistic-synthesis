# ESSAY_TASKS.md

## Task Descriptions for context-weighted-holistic-synthesis

This document describes the three key tasks that the **context-weighted-holistic-synthesis** function must perform to fulfill its role as a judgment engine for library risk assessment.

---

## Task 1: Context Interpretation and Dimensional Weight Derivation

**Purpose**: Parse the project context description and determine the appropriate contextual weight (CRITICAL, HIGH, MODERATE, MINIMAL) for each of the six risk dimensions.

**What this task must evaluate**:

This task interprets the project context to understand its *implications*, not just its surface features. It must extract and reason about:

- **Industry and regulatory environment**: Does the context indicate healthcare, finance, defense, or other regulated industries where supply chain compromises have legal/regulatory consequences? Or is this a personal project, prototype, or low-stakes application?

- **Project lifespan expectations**: Is this explicitly or implicitly a long-lived system (10+ years), a medium-term project (2-5 years), or a short-lived prototype/throwaway? Long lifespans amplify concentration, obsolescence, and API stability risks.

- **Licensing constraints**: Is the project proprietary, GPL, permissively licensed, or dual-licensed? This fundamentally changes license risk weight from CRITICAL (proprietary consuming GPL = catastrophe) to MINIMAL (GPL consuming GPL = native compatibility).

- **Integration depth and pervasiveness**: Will the library be isolated behind an adapter in one module, or pervasively integrated across hundreds of call sites? Deep integration amplifies API stability risk.

- **Platform and vendor strategy**: Does the context indicate platform-agnostic requirements, multi-cloud strategies, or vendor independence policies? Or is there explicit vendor commitment ("we are an AWS shop")? This inverts lock-in risk weighting.

- **Risk tolerance and criticality**: Is this critical infrastructure where failure means lives lost, financial losses, or regulatory penalties? Or is this an internal tool where some instability is acceptable?

**The output of this task** is a structured understanding of how context transforms the relative importance of each dimension. For example:

- A "real-time trading platform for regulated financial institution, 10-year lifespan, SOX/MiFID II compliance" context should yield: License=HIGH, Supply Chain=CRITICAL, Concentration=CRITICAL, API Stability=CRITICAL, Obsolescence=CRITICAL, Lock-in=HIGH.

- A "weekend hackathon prototype, will be discarded Monday" context should yield all dimensions at MINIMAL weight except perhaps License (where GPL vs MIT might still matter slightly for convenience).

This weight derivation is not mechanical lookup — it requires reasoning about the *interactions* between context features. A short-lived project in a regulated industry still has CRITICAL supply chain risk despite its short lifespan, because regulatory consequences don't care about project duration.

---

## Task 2: Multi-Dimensional Risk Signal Synthesis with Pattern Detection

**Purpose**: Integrate the six dimensional risk assessments (from upstream evaluators) and detect emergent risk patterns that arise from dimensional interactions, then produce a preliminary per-library risk score that reflects both individual dimensions and compound patterns.

**What this task must evaluate**:

This task receives the six dimensional scores for each candidate library (license risk, supply chain risk, concentration risk, API stability risk, obsolescence risk, lock-in risk) and must:

### Dimensional Signal Integration

- **Apply context-derived weights** from Task 1 to appropriately scale each dimension's contribution to overall risk. A CRITICAL-weighted dimension should dominate the assessment; a MINIMAL-weighted dimension should contribute negligibly.

- **Detect dimensional interactions**: Some combinations of dimensional signals create emergent meanings:
  - High concentration risk + high API stability risk = compounded migration difficulty
  - Low supply chain risk + high lock-in risk = safe in short term, dangerous in long term
  - High license risk + uncertain legal clarity = worse than clear restrictive license

### Pattern Detection

Identify compound risk patterns that are more dangerous (or safer) than their components suggest:

**Compounding patterns** (multiply risk):
- **Popular but abandoned**: High popularity metrics + declining maintenance activity. Signals false security — appears well-supported but is a technical debt time bomb.
- **Fast-growing but unstable**: Rapidly increasing adoption + frequent breaking API changes. Growing population of users who will face forced migrations.
- **Corporate-strategic**: Single corporate backer + evidence of strategic use (lock-in, competitive moat). Risk tied to corporate strategy shifts.

**Mitigating patterns** (reduce risk):
- **Multiple corporate sponsors**: Competing organizations backing the same library. No single strategic shift can kill it.
- **Strong specification backing**: Library implements well-defined spec (HTTP, SQL, OAuth). Inherently more replaceable.
- **Active security response**: Evidence of rapid, transparent vulnerability patching. Institutional maturity signal.

### Preliminary Risk Score Computation

Produce a preliminary risk score for each library that reflects:
1. The context-weighted contribution of each dimension
2. Adjustments for detected compound or mitigating patterns
3. The interaction effects between dimensions (non-linear, non-additive)

This preliminary score is not yet the final output — Task 3 will apply disqualification logic and normalize into a probability distribution — but it represents the "pure risk" assessment before categorical exclusions.

**Critical evaluation principles**:
- **Prefer optionality over optimization**: Favor libraries that preserve future options (standard interfaces, multiple alternatives, migration paths) over those that optimize current performance but lock in.
- **Be skeptical of popularity**: Treat popularity as a weak positive signal that can be overwhelmed by negative signals in other dimensions. Popular-but-abandoned is worse than obscure-but-maintained.
- **Respect the unknown**: Distinguish "known low risk" from "insufficient evidence to assess." Absence of evidence is not evidence of absence. Libraries with sparse information should not receive optimistic scores.
- **Prioritize long-term thinking**: For long-lived contexts, systematically favor long-term stability over short-term convenience. Integration cost is paid once; living with a bad dependency is paid continuously with compound interest.

---

## Task 3: Disqualification Logic and Final Probability Distribution Synthesis

**Purpose**: Apply hard disqualification rules for categorically incompatible library-context combinations, then normalize the preliminary risk scores from Task 2 into a final probability distribution that honestly represents the comparative risk landscape.

**What this task must evaluate**:

### Disqualification Detection

Identify library-context combinations that represent fundamental incompatibility, not merely elevated risk:

1. **GPL library + proprietary project context**: 
   - If a library is GPL-licensed (or AGPL, strong copyleft) AND the project context indicates proprietary/closed-source, this is legal incompatibility, not risk.
   - The library's score should approach 0.0 (but not necessarily reach it — allow for nuanced context like "used only as CLI tool in separate process").

2. **Heavy vendor lock-in + platform-agnostic requirement**:
   - If a library deeply couples to a specific vendor platform (AWS-specific, Azure-specific, proprietary ecosystem) AND the context explicitly requires platform independence, multi-cloud, or vendor portability, this contradicts fundamental architectural principles.
   - Score should approach 0.0 to signal categorical incompatibility.

3. **Abandoned maintenance + critical system context**:
   - If a library shows no active maintenance (no commits, no releases, no issue responses for extended period) AND the context describes a critical system (especially regulated industries requiring ongoing security patches), this is unsuitable regardless of other qualities.
   - Score should approach 0.0.

When disqualification is detected, the library's preliminary score from Task 2 is overridden to approach 0.0.

### Probability Distribution Normalization

Transform the preliminary risk scores (potentially with disqualifications applied) into a final probability distribution with these characteristics:

1. **Scores sum to approximately 1.0**: The output is a probability distribution over candidates, where each score represents that library's share of total acceptability.

2. **Higher scores = lower risk / greater acceptability**: Invert the risk scores from Task 2 if necessary so that safer libraries receive higher probability mass.

3. **Honest uncertainty for genuinely similar libraries**:
   - When multiple libraries have genuinely similar risk profiles (preliminary scores are close), the function must resist manufacturing differentiation.
   - If three libraries are effectively equivalent, output should approach [0.33, 0.33, 0.33], not [0.40, 0.35, 0.25].
   - False precision is dishonesty. The function serves users by saying "I cannot meaningfully distinguish these" when that is true.

4. **Clear differentiation for meaningful differences**:
   - When one library has a genuinely different risk profile (disqualifying factor, significantly better/worse dimensional scores, dangerous compound pattern), produce clearly separated scores.
   - A disqualified library should be near 0.0, with remaining mass redistributed among viable candidates.
   - A clearly superior library should dominate the distribution (e.g., 0.65 of three candidates).

5. **Three output signals embedded in distribution shape**:
   - **Clear winner**: One library dominates (0.60+) → this library is meaningfully safer
   - **Clear loser**: One library approaches 0.0 → this library has disqualifying characteristics
   - **Genuine toss-up**: Multiple libraries cluster near equal scores → cannot meaningfully distinguish on risk; decide on other factors (performance, ergonomics, developer experience)

### The Synthesis Output

The final probability distribution is not merely a ranking. It is a *statement about the degree of differentiation* that exists between candidates. It answers three questions simultaneously:

1. Which library is safest relative to the others?
2. How confident should we be in that ranking?
3. Are any libraries categorically unsuitable?

**Critical evaluation principle**:
- **Value honesty over precision**: When evidence supports clear ranking, produce clearly differentiated scores. When evidence does not support clear ranking, produce honestly undifferentiated scores. Never manufacture confidence the evidence does not support.

This task completes the synthesis, transforming raw dimensional signals and context into actionable decision support that makes the risk landscape visible, trade-offs explicit, and dangerous choices unmistakable.
