# context-weighted-holistic-synthesis

A vector.function that synthesizes multi-dimensional library risk assessments and context-dependent weighting into a final context-weighted probability distribution ranking candidate libraries from least risky to most risky.

## Purpose

This function is the capstone of a multi-layered risk evaluation pipeline. It takes dimensional risk assessments (license, supply chain, concentration, API stability, obsolescence, lock-in) and synthesizes them into a final probability distribution that accounts for:

- Context-dependent weighting of each dimension
- Emergent risk patterns (e.g., "popular but abandoned")
- Disqualifying factors (GPL in proprietary projects, lock-in in platform-agnostic contexts, abandoned maintenance in critical systems)
- Evaluative principles (prefer optionality, skepticism of popularity, honesty over precision)

## Inputs

- **items**: Array of candidate library descriptions (minimum 2 required)
- **context**: Project context description (industry, lifespan, licensing constraints, integration depth, platform strategy, risk tolerance)

## Output

A probability distribution (array of floats summing to ~1.0) where:
- Higher scores = lower risk / greater acceptability
- Scores reflect both dimensional analysis and pattern detection
- Genuinely similar libraries receive similar scores (honesty over false precision)
- Meaningfully different libraries show clear score differentiation

## Tasks

### Task 1: Context Interpretation and Dimensional Weight Derivation
Non-mapped vector.completion task that analyzes the project context to determine appropriate weights (CRITICAL/HIGH/MODERATE/MINIMAL) for each of the six risk dimensions.

### Task 2: Multi-Dimensional Risk Signal Synthesis with Pattern Detection
Mapped vector.completion task that evaluates each candidate library for:
- Dimensional risk signals across all six dimensions
- Compound risk patterns (popular-but-abandoned, fast-growing-but-unstable)
- Mitigating patterns (multiple corporate backing, specification compliance)

### Task 3: Disqualification Logic and Final Distribution Synthesis
Non-mapped vector.completion task that:
- Applies hard disqualification rules for categorical incompatibilities
- Normalizes preliminary scores into final probability distribution
- Produces honest uncertainty for similar libraries
- Produces clear differentiation for libraries with meaningful risk differences

## Philosophy

The function embodies five evaluative values:
1. **Prefer optionality over optimization** - Better to have migration paths than perfect performance
2. **Be skeptical of popularity** - Popular libraries can be dangerously abandoned
3. **Respect the unknown** - Absence of evidence is not evidence of absence
4. **Prioritize long-term thinking** - Integration costs are paid once; living with bad dependencies costs continuously
5. **Value honesty over precision** - Never manufacture false confidence

## Example Use Cases

- Engineering teams evaluating multiple candidate libraries for a new feature
- Architecture review boards assessing existing dependencies for risk
- Due diligence for acquisitions, investments, or partnerships
- Automated compliance checking against organizational dependency policies
