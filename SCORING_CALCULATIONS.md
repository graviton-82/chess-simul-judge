# Initial Chess Simul Judging Scoring Specification 
### (Github basilw7)

## Overview

This document defines the **original scoring function** used in the Chess Simul Judging system.

The score evaluates a participant’s game against a master using a weighted combination of:

* Positional strength
* Response quality to master moves
* Implicit reward for length of play

This specification reflects the **implemented behavior of the original system**, not a corrected or modernized interpretation.

---

## Notation

Let:

* $N \in \mathbb{Z}_{\ge 0}$: number of participant moves in the game
* $i \in {1, 2, \dots, N}$: index of the participant move
* $P_i \in \mathbb{R}$: positional evaluation after move (i)
* $V_i \in \mathbb{R}$: response-quality metric for move (i)

---

## Scoring Function

The total score is defined as:

$$
f(P, V) =
\sum_{i=1}^{N}
\left[
\frac{i}{10}(P_i + 10)
+
\frac{i}{40}(V_i + 40)
\right]
$$

or more simply:

$$
f = \sum_{i=1}^{N} S(i)
$$

where $S(i) = S_{\text{pos}}(i) + S_{\text{resp}}(i)$   
and $S_{\text{pos}}(i) = \frac{i}{10}(P_i + 10)$ ; $S_{\text{resp}}(i) = \frac{i}{40}(V_i + 40)$

---

## Component Definitions

### 1. Positional Component

$$
S_{\text{pos}}(i) = \frac{i}{10}(P_i + 10)
$$

* $P_i$: engine-derived positional evaluation after the participant’s move
* The constant offset (+10):

  * prevents strongly negative collapse
  * shifts all scores upward

**Behavior:**

* Later moves contribute more heavily
* Positive positions are rewarded increasingly over time
* Early mistakes are dampened relative to late mistakes

---

### 2. Response Quality Component

$$
S_{\text{resp}}(i) = \frac{i}{40}(V_i + 40)
$$

* $V_i$: numeric annotation derived from engine analysis of the participant’s move
* The constant offset (+40):

  * stabilizes the score
  * reduces the penalty impact of poor moves

**Behavior:**

* Measures quality of the participant’s response relative to engine expectations
* Later moves are weighted more heavily
* Penalization is softened due to offset

---

### 3. Total Per-Move Contribution

$$
S(i) = S_{\text{pos}}(i) + S_{\text{resp}}(i)
$$

---

### 4. Total Game Score

$$
f = \sum_{i=1}^{N} S(i)
$$

---

### Source of Values

* $P_i$:

  * extracted from engine evaluation output (Crafty)
  * derived from FEN positions after each move

* $V_i$:

  * extracted from annotated PGN (`.pgn.can`)
  * grouped and averaged per move number

---

## Important Implementation Notes

### 1. Implicit Length-of-Play Reward

The function inherently rewards longer games:

$$
\sum_{i=1}^{N} i \sim O(N^2)
$$

Thus:

* surviving longer increases score significantly
* this is intentional in the original design

---

### 2. Relative Weighting

From the formula:

* positional weight: $\frac{1}{10}$
* response weight: $\frac{1}{40}$

So:

$$
\text{Positional contribution} \approx 4 \times \text{Response contribution}
$$

---

### 3. Offsets

| Component  | Offset |
| ---------- | ------ |
| Positional | +10    |
| Response   | +40    |

These:

* reduce negative score volatility
* bias toward positive accumulation

---

## Intended Interpretation (Non-Strict)

While the implementation treats values as arbitrary real numbers:

* $P_i$ is intended to represent:

  * engine evaluation of the position after the participant’s move

* $V_i$ is intended to approximate:

  * quality of the participant’s move relative to engine recommendations

**Note:**
The system does not explicitly compute:

$$
\Delta_i = E_{\text{best}} - E_{\text{played}}
$$

Instead, it consumes precomputed annotation values from the engine pipeline.


## Design Philosophy (Original Intent)

The scoring system was designed to reflect practical chess understanding rather than strict engine optimality.

### 1. Continuous Game Phases

The game is treated as a continuous progression rather than discrete opening, middle, and endgame phases.

A linear weighting function is used:

$$
w(i) = i
$$

This causes:
- early moves (opening) to have minimal impact
- middle game moves to have moderate impact
- endgame moves to dominate the score

---

### 2. Pareto Weighting (80/20)

The system applies an approximate 80/20 weighting:

- 80% positional play
- 20% tactical accuracy

This is implemented via:

$$
S(i) \sim 4P_i + V_i
$$

This reflects the belief that:
- strong positional play is the foundation of good chess
- tactics refine but do not dominate overall performance

---

### 3. Endgame Emphasis

Later moves are weighted more heavily:

$$
S(i) \propto i
$$

This reflects that:
- endgames require precise calculation
- mistakes late in the game are more decisive

---

### 4. Blunder Resistance

The scoring system intentionally reduces the impact of isolated mistakes:

- early errors are discounted
- recovery is rewarded
- consistent play is valued over perfection

---

### 5. Game Length as Quality Signal

Longer games naturally produce higher scores due to cumulative weighting.

This encodes the idea that:
- surviving longer against a stronger opponent is evidence of stronger play

## Game Length Assumption

The scoring system is designed around an expected game length of:

$$
N \approx 80 \text{ moves}
$$

This value determines the scaling of move-based weighting.

---

### Weight Scaling

Each move is weighted linearly:

$$
S(i) \propto i
$$

Given the coefficients:

- positional: \( \frac{i}{10} \)
- response: \( \frac{i}{40} \)

At move 80:

$$
\frac{80}{10} = 8, \quad \frac{80}{40} = 2
$$

Thus, late-game contributions are scaled approximately as:

$$
S(80) \sim 8(P_{80}+10) + 2(V_{80}+40)
$$

---

### Interpretation

This design implies:

- full scoring weight is reached near move 80
- shorter games do not reach full weighting
- longer games exceed the intended scale

---

### Effect on Scoring

- games shorter than 80 moves:
  - underweight late-game contributions
- games around 80 moves:
  - match intended design
- games longer than 80 moves:
  - amplify endgame importance beyond original expectations
  
  ## Game Length Calibration

The scoring system was calibrated around an expected reference length of 80 moves.

This value was chosen as a practical starting point for the scoring model rather than as a formally derived constant. The intent was to:

- provide a reasonable upper-scale reference for a strong, sustained game
- avoid choosing a value that ordinary games would reach too easily
- create room to tune the weighting later if needed
- support a first-pass Pareto-style weighting model

Accordingly, the move-based weighting should be understood as being calibrated to an 80-move reference game, not as asserting that all games should approach 80 moves.

## Weighting Rationale

The original model was intentionally built using a Pareto-style priority:

- positional play: 80%
- tactical / response quality: 20%

This was used as a starting design assumption, with the expectation that the weights could later be adjusted if experience suggested a better balance.

In implementation, this appears as a 4:1 ratio between the positional and response components.

> Historical note:
> The constants in this model were chosen as initial calibration values. In particular,
> the 80-move reference length and 80/20 positional-response split were intentional
> starting assumptions rather than empirically finalized parameters.