# Evaluating Competitive Losses:

## A Time-Weighted Scoring Model for Chess Simul Performance

---

## Abstract

In chess simul events, participants compete against significantly stronger opponents, often resulting in predictable losses. Traditional evaluation metrics—win, loss, or draw—fail to capture meaningful differences in participant performance under these conditions.

This work presents a scoring system designed to evaluate **how a participant loses**, rather than whether they win. The model combines engine-based positional evaluation, response quality, and time-weighted progression through the game to produce a scalar measure of competitive performance.

The resulting system emphasizes:

* sustained positional play
* resilience against stronger opposition
* progression into later phases of the game

This document preserves the original implementation and design philosophy of the system without modification.

---

## 1. Introduction

Chess simul events present a fundamentally asymmetric competitive environment. A master-level player engages multiple weaker opponents simultaneously, and outcomes are overwhelmingly skewed toward the master.

In such settings:

* winning is rare
* losing is expected
* performance must be measured differently

The goal of this system is to quantify:

> **the quality, duration, and competitiveness of a participant’s loss**

rather than simply the outcome.

---

## 2. Model Overview

The scoring system evaluates a game using three components:

1. **Positional strength** — quality of the resulting board state
2. **Response quality** — how well moves align with engine recommendations
3. **Game progression** — weighting based on move number

The total score is:

[
S = \sum_{i=1}^{N} \frac{i}{10}(P_i + 10)
;+;
\sum_{i \in M} \frac{i}{40}(V_i + 40)
]

Where:

* (P_i): positional evaluation after move (i)
* (V_i): response-quality metric at move (i)
* (i): move index

Each move contributes:

[
S(i) = \frac{i}{10}(P_i + 10) + \frac{i}{40}(V_i + 40)
]

---

## 3. Design Principles

### 3.1 Pareto Weighting (80/20)

The system applies an approximate 80/20 split:

* positional play ≈ 80%
* response quality ≈ 20%

From the factored form:

[
S(i) \sim 4P_i + V_i
]

This reflects the belief that:

* positional understanding dominates overall play quality
* tactics refine but do not define performance

---

### 3.2 Time-Weighted Progression

Each term is scaled by move index:

[
S(i) \propto i
]

This produces a continuous phase model:

| Phase       | Weight   |
| ----------- | -------- |
| Opening     | Low      |
| Middle Game | Moderate |
| Endgame     | High     |

Later moves contribute more strongly, emphasizing sustained play.

---

### 3.3 Game Length Calibration

The system was designed around an approximate reference length of:

[
N \approx 80 \text{ moves}
]

This value serves as a **calibration anchor**, not a strict limit.

It ensures:

* scores grow gradually
* full weighting is only reached in long games
* early termination yields lower scores

---

### 3.4 Blunder Resistance

Offsets are applied:

* positional: (+10)
* response: (+40)

These:

* stabilize scoring
* prevent collapse from single mistakes
* reward recovery and continued play

---

### 3.5 Competitive Longevity

Because:

[
\sum_{i=1}^{N} i \sim O(N^2)
]

the score grows quadratically with game length.

This encodes the principle:

> **Surviving longer against a stronger opponent is itself a measure of performance**

---

## 4. Engine Integration

The system uses the Crafty chess engine in two modes:

### Positional Evaluation

* FEN input
* static evaluation (`score`)
* produces (P_i)

### Annotated Analysis

* PGN input
* search-based annotation (`annotate`)
* produces (V_i) via post-processing

The response metric (V_i) is derived from annotated evaluations and should be treated as an **engine-derived scalar**, not a strict centipawn-loss measure.

---

## 5. Empirical Examples

### 5.1 Short Game (Table 1)

* Length: 5 moves
* Result: Loss
* Score: ~23.65

Characteristics:

* limited contribution from early moves
* no access to high-weight phases
* minimal accumulation

---

### 5.2 Long Game (Table 5)

* Length: 20 moves
* Result: Loss
* Score: ~316.71

Characteristics:

* strong accumulation over time
* increasing weight toward endgame
* gradual degradation reflected but not dominating

---

### 5.3 Key Comparison

| Metric | Table 1 | Table 5 |
| ------ | ------: | ------: |
| Moves  |       5 |      20 |
| Result |    Loss |    Loss |
| Score  |   23.65 |  316.71 |

This demonstrates:

> A long, competitive loss scores significantly higher than a short loss.

---

## 6. Interpretation

The scoring system evaluates:

* **resilience** — ability to avoid early collapse
* **consistency** — maintaining playable positions
* **longevity** — reaching later game phases

It does **not** directly evaluate:

* victory
* material advantage
* checkmate outcome

Instead, it measures:

> **competitive performance under disadvantage**

---

## 7. Implications

This model is particularly suited for:

* simul events
* training environments
* asymmetric competitions
* performance benchmarking against stronger opponents

It provides a richer signal than win/loss alone.

---

## 8. Limitations (v1)

The preserved system:

* does not normalize by game length
* does not explicitly compute centipawn loss
* relies on heuristic parsing of engine annotations
* may over-reward long but losing games

These limitations are acknowledged but intentionally preserved.

---

## 9. Conclusion

This scoring system can be understood as:

> **A time-weighted, Pareto-balanced evaluation of competitive loss quality in chess**

It shifts the focus from outcome to process, rewarding:

* sustained engagement
* positional understanding
* resistance against stronger play

---

## 10. Future Directions

Potential improvements include:

* normalization by game length
* explicit centipawn-loss modeling
* configurable weighting
* modern engine integration (e.g., Stockfish)

---

## Summary

The system reframes chess evaluation in asymmetric settings:

> Not *“Did you win?”*
> but
> **“How well did you hold on?”**

