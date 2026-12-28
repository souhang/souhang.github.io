---
layout: default
title: Hang Su
---

## About Me

My name is Hang Su. I was born in Hunan, China, in July 1998 and grew up
in Guangdong. I received my Ph.D. in Physics from Shanghai Jiao Tong
University in June 2026, under the supervision of Prof. Yuan Yao.

My research focuses on quantum many-body physics and condensed matter theory, particularly quantum magnetism and topological phases. I combine analytical approaches with many-body numerical methods to investigate emergent quantum phenomena, with broader interests in quantum dynamics, spin transport, and open quantum systems.

---

## Research Interests

<ul style="padding-left: 1.0em;">
  <li>Quantum Magnetism, Many-Body Physics, and Quantum Monte Carlo</li>
  <li>Spin Dynamics, Quantum Transport, and Chirality</li>
  <li>Quantum Information and Open Quantum Systems</li>
  <li>Lieb–Schultz–Mattis Theorems and Topological Phases</li>
</ul>

---

## Academic Appointments

**Postdoctoral Fellow** (Sep. 2026 – Present)<br>
Physics Department & Quantum Center, King Fahd University of Petroleum and Minerals (KFUPM)<br>
Advisors: Prof. Daniel Loss and Prof. Ji Zou

---

## Education

**Ph.D. in Physics** (Sep. 2020 – Jun. 2026)<br>
School of Physics and Astronomy, Shanghai Jiao Tong University (SJTU)<br>
Advisor: Prof. Yuan Yao<br>
Dissertation: *Many-Body Gap and Twisting-Operator Method in One-Dimensional Quantum Spin Chains*

**B.S. in Physics** (Sep. 2015 – Jun. 2020)<br>
Zhiyuan Honor College, Shanghai Jiao Tong University (SJTU)<br>
Advisor: Prof. Canhua Liu<br>
Thesis: *Study on the Quantum Levitation Force of Superconducting Materials*

---

<div style="display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 6px;">
  <h2 id="publications" style="margin-bottom: 0;">Publications</h2>
  <small style="color: #777; font-weight: normal;">
    &#42; Equal contribution &nbsp; † Corresponding author
  </small>
</div>

<div class="publications" markdown="0">
{% assign manual_number_count = site.data.publications | where_exp: "paper", "paper.number != nil" | size %}
{% assign auto_number = site.data.publications.size | minus: manual_number_count %}
{% assign year_groups = site.data.publications | group_by: "year" | sort: "name" | reverse %}

{% for group in year_groups %}

<h3 style="margin-top: 22px; margin-bottom: 12px; padding-bottom: 5px; border-bottom: 1px solid #e5e5e5;">
  {{ group.name }}
</h3>

{% assign sorted_papers = group.items | sort: "sort_date" | reverse %}
{% for paper in sorted_papers %}

<div style="display: grid; grid-template-columns: 2.2em minmax(0, 1fr); gap: 4px; margin-bottom: 12px; line-height: 1.5;">

  <div>
    {% if paper.number != nil %}
      [{{ paper.number }}]
    {% else %}
      [{{ auto_number }}]
      {% assign auto_number = auto_number | minus: 1 %}
    {% endif %}
  </div>

  <div>
    {{ paper.authors }}<br>
    <em>{{ paper.title }}</em><br>

    {% if paper.type == "patent" %}

      {% if paper.url %}<a href="{{ paper.url }}">{% endif %}
      <i>{{ paper.journal }}</i>{% if paper.article %}, {{ paper.article }}{% endif %}{% if paper.date %} ({{ paper.date }}){% endif %}
      {% if paper.url %}</a>{% endif %}

    {% else %}

      {% if paper.journal %}
        {% if paper.url %}<a href="{{ paper.url }}">{% endif %}
        <i>{{ paper.journal }}</i>{% if paper.volume %} <strong>{{ paper.volume }}</strong>{% endif %}{% if paper.article %}, {{ paper.article }}{% endif %} ({{ paper.year }})
        {% if paper.url %}</a>{% endif %}{% if paper.arxiv %}; {% endif %}
      {% endif %}

      {% if paper.arxiv %}
        <a href="https://arxiv.org/abs/{{ paper.arxiv }}">arXiv:{{ paper.arxiv }}</a>{% unless paper.journal %} ({{ paper.year }}){% endunless %}
      {% endif %}

    {% endif %}
  </div>

</div>
{% endfor %}
{% endfor %}
</div>

---

## Selected Presentations

<h3 style="margin-bottom: 8px;">Invited Seminars</h3>

<div style="margin-bottom: 4px;">
  <i>Twisting-Operator Methods in One-Dimensional Spin Chains</i>
</div>

<ul style="padding-left: 1.2em; margin-top: 0; margin-bottom: 20px;">
  <li>The University of Tokyo, Japan (Jul. 2026) — Prof. Naoki Kawashima</li>
  <li>Zhejiang Sci-Tech University, China (Jun. 2026) — Prof. Tiancheng Yi</li>
  <li>Nanjing University, China (Jun. 2026) — Prof. Rui Wang</li>
</ul>

<h3 style="margin-bottom: 8px;">Conference Presentations</h3>

<ul style="padding-left: 1.2em; margin-top: 0; margin-bottom: 20px;">
  <li><strong>Poster</strong>, <i>Chinese Physics Society Fall Meeting</i>, Harbin, China (Sep. 2025)</li>
  <li><strong>Lightning Talk</strong>, <i>2nd Quantum Computation meets Quantum Many-body Conference</i>, Shanghai, China (Jun. 2025)</li>
  <li><strong>Poster</strong>, <i>APS March Meeting</i>, Anaheim, USA (Mar. 2025)</li>
</ul>

---

---

## Academic Visits

**Research Visit** (Jul. 2026)<br>
The University of Tokyo, Japan — Host: Prof. Naoki Kawashima<br>
Research: *Twisting Operators in Two-Dimensional Quantum Magnets*

**Summer Research Internship** (Jul. 2018 – Sep. 2018)<br>
The University of Tokyo, Japan — Advisor: Prof. Shuji Hasegawa<br>
Research: *Molecular Beam Epitaxy and Electronic Transport Properties of SnSe<sub>2</sub> Thin Films on Silicon Substrates*

**Quantum Information Summer School** (Aug. 2017)<br>
University of Oxford, United Kingdom
