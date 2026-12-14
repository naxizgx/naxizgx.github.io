---
title: "Threshold Signatures with Pre-Constrained Private Accountability and Non-Frameability: Definitions and Constructions"
collection: publications
category: conferences
permalink: /publication/2027-01-paper-PC-TAPS
excerpt: 'This paper introduces pre-constrained threshold accountable and private signatures with private accountability and non-frameability.'
date: 2027-01-01
venue: 'PKC 2027'
status: 'To appear'
paperurl: 'https://eprint.iacr.org/2026/3326.pdf'
citation: 'W Kong, Z Huang, G Zeng, N Hu, X Wang. Threshold signatures with pre-constrained private accountability and non-frameability: Definitions and constructions. PKC 2027.'
selected: true
selected_order: 2
selected_citation: "W Kong, Z Huang, __G Zeng__*, N Hu, X Wang. Threshold Signatures with Pre-Constrained Private Accountability and Non-Frameability: Definitions and Constructions. PKC 2027."
---

Prior threshold signature schemes can be mainly divided into two types: fully private and accountable. Boneh and Komlo (CRYPTO 2022) present the first scheme that achieves accountability and privacy simultaneously. Their solution introduces a special entity, the tracer, to ensure private accountability. However, the reliance on such a powerful and highly trusted tracer raises new security concerns, as its tracing capabilities could be misused or compromised.

To mitigate these concerns, we propose a new primitive called the pre-constrained, threshold, accountable, and private signature (PC-TAPS). PC-TAPS not only reconciles accountability and privacy but also restricts the tracer's power, allowing it to trace only signatures corresponding to pre-constrained messages. Moreover, even if the tracer acts maliciously, it cannot frame honest signers. We formalize a general framework for constructing PC-TAPS using pre-constrained encryption and multisignature schemes. In addition, we present an efficient instantiation of PC-TAPS for a particular constraint family (namely, the set constraint family) based on a novel set pre-constrained encryption scheme, which may be of independent interest.
