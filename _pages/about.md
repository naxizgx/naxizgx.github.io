---
permalink: /
title: "Gongxian Zeng"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% include base_path %}

I received a BEng in Information Security from Huazhong University of Science and Technology in 2015, and a PhD in Computer Science from The University of Hong Kong in 2020. Before I joined the School of Cyber Science and Technology at Sun Yat-sen University as an Associate Professor, I worked as an Assistant Researcher at Pengcheng Laboratory. [中文主页](https://scst.sysu.edu.cn/teacher/ZengGongxian)


## Research Interests

Zero knowledge, communication security and authentication, content moderation

* Looking for Postdoc, PhD/Postgraduate students to work with me at SYSU, Shenzhen Campus.

## Selected Publications

<ol class="selected-publications">
  {% assign selected_pubs = site.publications | where: "selected", true | sort: "selected_order" %}
  {% for pub in selected_pubs %}
    <li>{{ pub.selected_citation | markdownify }}</li>
  {% endfor %}
</ol>

[All Publications]({{ base_path }}/publications/)
