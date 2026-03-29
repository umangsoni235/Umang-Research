---
layout: post
title: "Quantum Entanglement: Spooky Action at a Distance"
date: 2025-02-14
category: "Fundamentals"
abstract: "Entanglement is perhaps the most counterintuitive feature of quantum mechanics. Two entangled particles share a quantum state that cannot be described independently — measuring one instantly determines the state of the other, regardless of the distance between them. This post unpacks what entanglement really means, how Bell states are constructed, and how entanglement is used as a resource in quantum protocols."
---

When Einstein, Podolsky, and Rosen published their famous 1935 paper, they argued that quantum mechanics must be incomplete because it predicted correlations so strange that they seemed to require faster-than-light communication. They were wrong about the incompleteness, but right that something very strange was going on.

That something is **entanglement**.

## What Is Entanglement?

Two qubits are entangled when their joint quantum state **cannot be written as a product** of individual qubit states. The simplest example is the Bell state:

```
|Φ+⟩ = (1/√2)(|00⟩ + |11⟩)
```

This is a superposition of "both qubits are 0" and "both qubits are 1". There is no assignment of individual states to qubit A and qubit B that reproduces this — the two qubits are described only jointly.

## The Measurement Consequence

If you measure qubit A and find 0, qubit B is instantly in state 0. If you find 1, qubit B is instantly in state 1. This holds no matter how far apart the qubits are.

This does not allow faster-than-light communication, because the outcome of your measurement is random. You cannot control which result you get, so you cannot send information this way. But the *correlations* are real and exceed anything possible with classical shared randomness — this is what Bell's theorem proves.

## How to Create a Bell State

Starting from two qubits in state |00⟩, apply a Hadamard gate to qubit A followed by a CNOT gate:

```
|00⟩ → H⊗I → (1/√2)(|0⟩ + |1⟩)|0⟩ → CNOT → (1/√2)(|00⟩ + |11⟩)
```

This two-gate sequence is the fundamental building block for quantum teleportation, superdense coding, and many other protocols.

## Entanglement as a Resource

Modern quantum information theory treats entanglement as a physical resource, much like energy. Quantum teleportation consumes one entangled pair to transmit one qubit of information using only classical communication. Quantum key distribution exploits entanglement to guarantee information-theoretic security.

The study of how to quantify, manipulate, and distribute entanglement is one of the most active areas of quantum information research today.
