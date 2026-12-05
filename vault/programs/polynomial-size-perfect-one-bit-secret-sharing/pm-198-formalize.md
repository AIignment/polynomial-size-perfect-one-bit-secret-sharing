---
id: "pm-198-formalize"
type: step
program: "polynomial-size-perfect-one-bit-secret-sharing"
title: "Formalize Polynomial-Size Perfect Secret Sharing for General Access Structures in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 2
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/polynomial-size-perfect-one-bit-secret-sharing/#step-pm-198-formalize"
tags:
  - agihome/step
  - agihome/program/polynomial-size-perfect-one-bit-secret-sharing
  - agihome/status/verified
---

# Formalize Polynomial-Size Perfect Secret Sharing for General Access Structures in Lean 4

Program: [[programs/polynomial-size-perfect-one-bit-secret-sharing/index|Polynomial-Size Perfect Secret Sharing for General Access Structures]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Polynomial-Size Perfect Secret Sharing for General Access Structures: Do there exist absolute constants C>0 and k>=0 such that, for every n>=1 and every nonempty upward-closed family A of subsets of [n] with the empty set not in A, a uniformly random one-bit secret S can be shared as finite-alphabet random variables X_1,...,X_n with max_i ceil(log_2 |supp(X_i)|)<=C n^k, such that every set in A reconstructs S with probability one and the joint shares of every set outside A are statistically independent of S? Schemes may be nonlinear and need not be efficiently computable. A proof of this uniform polynomial bound or its negation settles the target. The negation means that every proposed polynomial bound fails for some n and access structure; neither a full asymptotic formula nor an exponential lower bound is required.

## Dependencies

### Unlocks

- [[programs/polynomial-size-perfect-one-bit-secret-sharing/pm-198-frontier|Map barriers, subcases & attack frontier for Polynomial-Size Perfect Secret Sharing for General Access Structures]]
- [[programs/polynomial-size-perfect-one-bit-secret-sharing/frt_bd1955146271|Push the frontier: Polynomial-Size Perfect Secret Sharing for General Access Structures]]

<!-- agihome:end -->

## Notes
