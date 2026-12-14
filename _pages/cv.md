---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Education
* Ph.D. in Computer Science, The University of Hong Kong, 2015-2020
  * Supervisor: Prof. S.M. Yiu
* B.Eng. in Information Security, Huazhong University of Science and Technology, 2011-2015

## Work Experience
* 2025/05-Present: Associate Professor, Sun Yat-sen University
* 2020/03-2025/03: Assistant Researcher, Pengcheng Laboratory

## Research Interests
Zero knowledge, communication security and authentication, content moderation

## Publications
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

## Teaching
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

<div class="cv-actions no-print">
  <button class="btn btn--primary" type="button" aria-label="Print or save CV as PDF" onclick="window.print()">Print / Save as PDF</button>
</div>
