---
title: "DAG-Based Proofs for CNF Relations Revisited: Generalization and More"
collection: publications
category: conferences
permalink: /publication/2027-01-paper-DAG-CNF
excerpt: 'This paper generalizes DAG-based Sigma protocol composition for CNF relations to all Sigma-compatible languages and multi-round protocols.'
math: true
date: 2027-01-01
venue: 'PKC 2027'
status: 'To appear'
paperurl: 'https://eprint.iacr.org/2026/3325.pdf'
citation: 'G Zeng, S Xu, X Chen, Z Huang, Y Liu, X Liu, SM Yiu, J Lai. DAG-based proofs for CNF relations revisited: Generalization and more. PKC 2027.'
selected: true
selected_order: 1
selected_citation: "__G Zeng__, S Xu, X Chen, Z Huang, Y Liu, X Liu, SM Yiu, J Lai. DAG-Based Proofs for CNF Relations Revisited: Generalization and More. PKC 2027."
---

Conjunctive normal form (CNF) is a fundamental class of logical expressions and plays an important role in many applications. Prior works have therefore studied relations in CNF, a specific form of partial knowledge relations. However, existing efficient composition methods for Sigma protocols in the CNF setting are typically restricted to specific languages, i.e., those by Zeng et al. (ASIACRYPT 2022) and Avitabile et al. (J. Cryptology 2025), limiting their general applicability.

In this work, we revisit the directed acyclic graph (DAG) based composition framework for $k$-CNF relations introduced by Zeng et al. (ASIACRYPT 2022). First, we propose a general framework for constructing DAG-$\Sigma$ protocol for all $k$-CNF relations in all $\Sigma$-compatible languages. Our framework employs a new variant of instance-dependent trapdoor commitment (IDTC), termed ReIDTC (IDTC with commitment re-computation), together with a tree-based transformation algorithm. This yields a theoretically tighter upper bound on the communication cost. We further explore the extension of the DAG-based paradigm to multi-round protocols, thereby broadening its applicability.
