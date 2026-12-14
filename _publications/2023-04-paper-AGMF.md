---
title: "Asymmetric Group Message Franking: Definitions and Constructions"
collection: publications
category: conferences
permalink: /publication/2023-04-paper-AGMF
excerpt: 'This paper is about the message franking in group communication scenarios.'
date: 2023-04-16
venue: 'EUROCRYPT 2023'

paperurl: 'https://eprint.iacr.org/2023/332'
slidesurl: 'https://iacr.org/submit/files/slides/2023/eurocrypt/eurocrypt2023/27/slides.pdf'
citation: 'J Lai, G Zeng, Z Huang, SM Yiu, X Mu, J Weng. Asymmetric group message franking: definitions and constructions. EUROCRYPT 2023'
selected: true
selected_order: 5
selected_citation: "J Lai, __G Zeng__*, Z Huang, SM Yiu, X Mu, J Weng. Asymmetric group message franking: Definitions and constructions. EUROCRYPT 2023"
---
As online group communication scenarios become more and more common these years,  malicious or unpleasant messages are much easier to spread on the internet. Message franking is a crucial cryptographic mechanism designed for content moderation in online end-to-end messaging systems, allowing the receiver of a malicious message to report the message to the moderator. Unfortunately, the existing message franking schemes  only consider  1-1 communication scenarios. 
	
In this paper, we systematically explore message franking in group communication scenarios. We introduce the notion of asymmetric group message franking (AGMF), and formalize its security requirements. Then, we provide a framework for constructing AGMF from a new primitive, called HPSKEM. We also give a construction of HPSKEM based on the DDH assumption. Plugging the concrete HPSKEM scheme into our AGMF framework, we obtain a DDH-based AGMF scheme, which supports message franking in group communication scenarios.
