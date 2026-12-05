---
id: "prog:polynomial-size-perfect-one-bit-secret-sharing"
type: program
slug: "polynomial-size-perfect-one-bit-secret-sharing"
title: "Polynomial-Size Perfect Secret Sharing for General Access Structures"
category: "Cryptography, coding, information & optimization"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/polynomial-size-perfect-one-bit-secret-sharing/"
repo: "https://github.com/AIignment/polynomial-size-perfect-one-bit-secret-sharing"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# Polynomial-Size Perfect Secret Sharing for General Access Structures

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/polynomial-size-perfect-one-bit-secret-sharing/)

Do there exist absolute constants C>0 and k>=0 such that, for every n>=1 and every nonempty upward-closed family A of subsets of [n] with the empty set not in A, a uniformly random one-bit secret S can be shared as finite-alphabet random variables X_1,...,X_n with max_i ceil(log_2 |supp(X_i)|)<=C n^k, such that every set in A reconstructs S with probability one and the joint shares of every set outside A are statistically independent of S? Schemes may be nonlinear and need not be efficiently computable. A proof of this uniform polynomial bound or its negation settles the target. The negation means that every proposed polynomial bound fails for some n and access structure; neither a full asymptotic formula nor an exponential lower bound is required.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/polynomial-size-perfect-one-bit-secret-sharing/pm-198-formalize|Formalize Polynomial-Size Perfect Secret Sharing for General Access Structures in Lean 4]] `verified` · w20
- [[programs/polynomial-size-perfect-one-bit-secret-sharing/pm-198-frontier|Map barriers, subcases & attack frontier for Polynomial-Size Perfect Secret Sharing for General Access Structures]] `verified` · w30
- [[programs/polynomial-size-perfect-one-bit-secret-sharing/frt_bd1955146271|Push the frontier: Polynomial-Size Perfect Secret Sharing for General Access Structures]] `verified` · w60

<!-- agihome:end -->

## Notes
