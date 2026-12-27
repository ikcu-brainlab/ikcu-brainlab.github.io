---
layout: about
title: home
permalink: /
subtitle: Biomedical Research in AI & Neuroscience Laboratory

selected_papers: false
social: false

announcements:
  enabled: false

latest_posts:
  enabled: false
---

{% include brain_style.liquid %}
<style>.post-header { display: none; }</style>

{% include brain_sim.liquid %}

<div class="b-split">
  <div>
    <div class="b-eyebrow">About the lab</div>
    <h2 style="margin-top:.4rem">From biomedical data to intelligent healthcare</h2>
  </div>
  <div>
    <p>Founded in 2025 at İzmir Kâtip Çelebi University, Türkiye, the BRAIN Lab is an interdisciplinary laboratory working at the intersection of artificial intelligence, neuroscience, biomedical engineering, signal processing and medical imaging.</p>
    <p>From neural activity and physiological signals to medical images, cellular responses and molecular data, we study how AI can turn complex biomedical information into meaningful, actionable knowledge, supporting early diagnosis, predictive and personalized medicine, and next-generation digital health.</p>
    <div class="b-links"><a href="{{ '/people/' | relative_url }}">Meet the team <i class="fa-solid fa-arrow-right"></i></a></div>
  </div>
</div>

<div class="b-eyebrow" style="margin-top:2.6rem">Research</div>
<h2 style="margin-top:.4rem">Our research at a glance</h2>

<div class="b-areas">
  <a class="b-area" href="{{ '/research/' | relative_url }}#neuroscience"><span class="n">01</span><i class="fa-solid fa-brain"></i><h3>Neuroscience &amp; Neuroengineering</h3><p>Understanding brain function through neural signal analysis, neuroimaging and computational intelligence.</p></a>
  <a class="b-area" href="{{ '/research/' | relative_url }}#signals"><span class="n">02</span><i class="fa-solid fa-wave-square"></i><h3>Biomedical Signal Processing</h3><p>Extracting meaningful information from physiological signals with advanced computational methods.</p></a>
  <a class="b-area" href="{{ '/research/' | relative_url }}#imaging"><span class="n">03</span><i class="fa-solid fa-x-ray"></i><h3>Medical Imaging</h3><p>AI-driven image analysis, segmentation, classification and quantitative assessment.</p></a>
  <a class="b-area" href="{{ '/research/' | relative_url }}#ai"><span class="n">04</span><i class="fa-solid fa-microchip"></i><h3>Artificial Intelligence</h3><p>Deep learning, explainable AI and multimodal computational frameworks.</p></a>
  <a class="b-area" href="{{ '/research/' | relative_url }}#diagnostics"><span class="n">05</span><i class="fa-solid fa-vial-circle-check"></i><h3>Intelligent Diagnostics</h3><p>AI combined with biosensors and automated biomedical measurement platforms.</p></a>
  <a class="b-area" href="{{ '/research/' | relative_url }}#digital-health"><span class="n">06</span><i class="fa-solid fa-heart-pulse"></i><h3>Digital Health</h3><p>Intelligent healthcare technologies for personalized medicine and clinical decision support.</p></a>
</div>

<div class="b-eyebrow" style="margin-top:2.6rem">Featured projects</div>
<h2 style="margin-top:.4rem">From research to real-world impact</h2>

<div class="b-list">
  <div>
    <div class="meta">TÜBİTAK 1005 · 2026 · Funding approved</div>
    <h4><a href="{{ '/projects/' | relative_url }}#ast">AI-Supported Modular Optical Platform for Automated Antimicrobial Susceptibility Testing</a></h4>
    <p>Optical sensing, controlled incubation and machine learning for faster, automated antimicrobial susceptibility assessment.</p>
  </div>
  <div>
    <div class="meta">TÜSEB Group B · 2026 · Funding approved</div>
    <h4><a href="{{ '/projects/' | relative_url }}#parathyroid">Development of a Parathyroid Adenoma Localization and Clinical Decision Support System Based on the Integration of Multimodal Imaging and Clinical Data with Artificial Intelligence in Primary Hyperparathyroidism</a></h4>
    <p>Multimodal medical imaging and clinical data combined with AI to locate parathyroid adenomas before surgery.</p>
  </div>
  <div>
    <div class="meta">TÜSEB Group B · 2026 · Funding approved</div>
    <h4><a href="{{ '/projects/' | relative_url }}#smart-pr">SMART-PR: Development and Pilot Clinical Evaluation of a Parameter-Driven, Explainable Clinical Decision Support Software for Pulmonary Rehabilitation and Ventilator Weaning in Intensive Care</a></h4>
    <p>Explainable decision support for pulmonary rehabilitation and ventilator weaning in intensive care.</p>
  </div>
  <div>
    <div class="meta">European Union · Interreg NEXT MED · 2025–2028</div>
    <h4><a href="{{ '/projects/' | relative_url }}#medaigency">MEDAIGENCY – Mediterranean Health in Crisis: Harnessing AI for Resilience</a></h4>
    <p>AI-enabled solutions for healthcare emergency preparedness and crisis response across the Mediterranean.</p>
  </div>
</div>

<div class="b-links"><a href="{{ '/projects/' | relative_url }}">All projects <i class="fa-solid fa-arrow-right"></i></a></div>

<div class="b-eyebrow" style="margin-top:2.6rem">Recent publications</div>
<h2 style="margin-top:.4rem">Latest from the lab</h2>

{% comment %} The four newest journal articles in _data/publications.yml {% endcomment %}
{% assign recent = site.data.publications | where_exp: "p", "p.year >= 2025" | where: "type", "journal" %}
<div class="b-list">
{% for p in recent limit: 4 %}<div><div class="meta">{{ p.year }} · {{ p.venue | split: "," | first }}</div><h4>{% if p.doi %}<a href="{{ p.doi }}" target="_blank" rel="noopener">{{ p.title }}</a>{% else %}{{ p.title }}{% endif %}</h4><p>{{ p.authors | replace: ";", "," }}</p></div>
{% endfor %}</div>
<div class="b-links"><a href="{{ '/publications/' | relative_url }}">All publications <i class="fa-solid fa-arrow-right"></i></a></div>

<div class="b-split" style="margin-top:2.6rem">
  <div>
    <div class="b-eyebrow">Mission</div>
    <p style="margin-top:.6rem">To advance biomedical research and healthcare innovation through intelligent, reliable and interpretable computational technologies, bridging AI research and real-world biomedical challenges by combining advanced algorithms, experimental data, biomedical instrumentation and interdisciplinary expertise.</p>
  </div>
  <div>
    <div class="b-eyebrow">Vision</div>
    <p style="margin-top:.6rem">A future in which artificial intelligence plays a meaningful and responsible role in understanding human health, improving clinical decision-making and enabling more accessible, personalized healthcare.</p>
  </div>
</div>
