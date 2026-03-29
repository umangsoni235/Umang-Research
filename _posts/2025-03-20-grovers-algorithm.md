---
layout: post
title: "Grover's Algorithm: Quantum Search in √N Steps"
date: 2025-03-20
category: "Algorithms"
abstract: "Grover's algorithm provides a quadratic speedup for unstructured search problems. Given a database of N items, a classical computer requires O(N) queries on average to find a marked item; Grover's algorithm needs only O(√N) queries. This post walks through the algorithm step by step, explains the geometric intuition behind amplitude amplification, and discusses what this speedup means in practice."
---

One of the clearest demonstrations that quantum computers can outperform classical ones is **Grover's algorithm**, published by Lov Grover in 1996. It solves the unstructured search problem with a provable quadratic speedup.

## The Problem

Given a function f: {0,...,N-1} → {0,1} that returns 1 for exactly one input x* (the "marked" element), find x*.

Classically, with no structure to exploit, you must query f on average N/2 times. Grover's algorithm finds x* in O(√N) queries.

## The Algorithm

**Step 1 — Initialise.** Prepare the uniform superposition over all N = 2ⁿ states:

```
|s⟩ = (1/√N) Σ|x⟩
```

**Step 2 — Grover iteration.** Repeat ~(π/4)√N times:
1. Apply the oracle O: flips the phase of the marked state |x*⟩
2. Apply the diffusion operator D: reflects all amplitudes about their average

**Step 3 — Measure.** With high probability the result is x*.

## Geometric Intuition

The state lives in a two-dimensional subspace spanned by |x*⟩ and the uniform superposition of all other states. Each Grover iteration rotates the state vector by a fixed angle θ ≈ 2/√N toward |x*⟩. After √N iterations, the vector is nearly aligned with |x*⟩, giving a measurement probability close to 1.

## Practical Significance

Grover's algorithm applies to any problem that can be framed as searching through a space of possibilities — database search, satisfiability checking, cryptographic key search. The quadratic speedup is real but not exponential, which is why Grover's algorithm is often used as a benchmark rather than a killer application. For symmetric cryptography, it effectively halves the key length — so AES-256 remains secure against quantum adversaries, while AES-128 becomes marginal.
