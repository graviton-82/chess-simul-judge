# Chess Simul Judging — Scoring Specification (v1, Preserved)

## Overview

This document defines the original scoring system used to evaluate a participant’s performance in a chess simul against a master.

The score is based on a weighted combination of:

* positional strength
* response quality to master moves
* length and progression of play

This specification reflects the **original implemented behavior** and its **design intent**, without modification or modernization.

---

## Notation

Let:

* $N \in \mathbb{Z}_{\ge 0}$: number of participant moves
* $i \in {1,2,\dots,N} $: index of participant move
* $P_i \in \mathbb{R}$: positional evaluation after move $i$
* $V_i \in \mathbb{R}$: response-quality metric at move $i$

---

## Scoring Function

The total score is:

$$
f(P, V) =
\sum_{i=1}^{N}
\left[
\frac{i}{10}(P_i + 10)
+
\frac{i}{40}(V_i + 40)
\right]
$$

---

## Per-Move Contribution

Each move contributes:

$$
S(i) = \frac{i}{10}(P_i + 10) + \frac{i}{40}(V_i + 40)
$$

Factored form:

$$
S(i) = \frac{i}{40} \left[ 4(P_i + 10) + (V_i + 40) \right]
$$

---

## Domain of Inputs (Implementation-Faithful)

$$
P_i \in \mathbb{R}, \quad V_i \in \mathbb{R}
$$

### Source of Values

* $P_i$:

  * derived from engine evaluation of positions (via FEN analysis)
* $V_i$:

  * derived from engine-annotated move evaluations (via PGN annotation)

No clipping, normalization, or bounds are enforced in the original system.

---

## Relative Weighting (Pareto Structure)

From the factored form:

$$
S(i) \propto 4(P_i + 10) + (V_i + 40)
$$

Ignoring constants:

$$
S(i) \sim 4P_i + V_i
$$

Thus:

* positional contribution ≈ 80%
* response contribution ≈ 20%

This implements an approximate **4:1 weighting ratio**.

---

## Move-Based Weighting

Each term is scaled by move index:

$$
S(i) \propto i
$$

This creates a **continuous phase weighting** across the game:

| Phase   | Move index | Weight   |
| ------- | ---------- | -------- |
| Opening | small (i)  | low      |
| Middle  | medium (i) | moderate |
| Endgame | large (i)  | high     |

---

## Game Length Calibration

The system was designed around a reference game length of:

$$
N \approx 80 \text{ moves}
$$

This value serves as a **calibration anchor**, not a strict limit.

### Interpretation

* full weighting is approached near move 80
* shorter games do not reach full scale
* longer games exceed intended scale

### Historical Note

The value 80 was chosen as a practical starting point:

* informed by exposure to master-level games
* not intended as a precise empirical constant
* selected to avoid premature saturation of scoring
* used to support initial Pareto-based weighting

---

## Offsets

Each component includes a constant shift:

| Component  | Offset |
| ---------- | ------ |
| Positional | +10    |
| Response   | +40    |

### Purpose

* stabilize scoring
* prevent large negative values
* reduce sensitivity to individual errors

---

## Implicit Length-of-Game Effect

The total score grows as:

$$
\sum_{i=1}^{N} i \sim O(N^2)
$$

Thus:

* longer games produce significantly higher scores
* survival against the master is rewarded

---

## Design Philosophy

### 1. Continuous Game Phases

The game is treated as a continuous progression rather than discrete opening/middle/endgame divisions.

$$
w(i) = i
$$

This avoids arbitrary phase boundaries while still emphasizing later play.

---

### 2. Pareto Weighting (80/20)

The model prioritizes:

* positional play as the primary signal
* tactical accuracy as a secondary refinement

$$
S(i) \sim 4P_i + V_i
$$

---

### 3. Endgame Emphasis

Later moves carry greater importance:

$$
S(i) \propto i
$$

Reflecting:

* increased precision required in endgames
* higher impact of late-game decisions

---

### 4. Blunder Resistance

The system is intentionally resistant to single errors:

* early mistakes have reduced impact
* recovery is rewarded
* consistent play is valued over perfection

---

### 5. Game Quality as Sustained Performance

The system encodes the idea that a “good game” is:

* one where the participant remains competitive
* one that progresses into later phases
* one with sustained positional strength

---

## Functional Form

$$
f : \mathbb{R}^N \times \mathbb{R}^N \to \mathbb{R}
$$

$$
f(P, V) =
\sum_{i=1}^{N}
\left[
\frac{i}{10}(P_i + 10)
+
\frac{i}{40}(V_i + 40)
\right]
$$

---

## Preservation Status

This specification preserves:

* original weights
* original offsets
* original scaling behavior
* original assumptions
* original interpretation of engine-derived inputs

No normalization, clipping, or reinterpretation has been applied.

---

## Future Directions (Not Applied)

Possible future revisions may include:

* normalization by game length
* explicit centipawn loss modeling
* configurable weighting ratios
* bounded or clipped engine values
* improved interpretability for users

---

## Summary

The scoring system can be understood as:

> A time-weighted, Pareto-balanced evaluation of chess performance, emphasizing positional strength, resilience, and sustained play over isolated tactical perfection.

---

