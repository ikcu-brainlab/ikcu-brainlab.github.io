---
layout: page
title: publications
permalink: /publications/
description: Publications of the BRAIN Lab since its founding in 2025.
nav: true
nav_order: 4
---

{% include brain_style.liquid %}

{% comment %} Lab publications: entries of _data/publications.yml from 2025 on. The full list is on the principal investigator's page. {% endcomment %}
{% assign pubs = site.data.publications | where_exp: "p", "p.year >= 2025" | where_exp: "p", "p.type != 'thesis'" %}

<p class="b-lead">Journal articles and conference papers by the lab's members and collaborators.</p>

{% include brain_pubs.liquid %}

<p class="b-muted">Looking for earlier work? See the <a href="{{ '/people/mehmet-akif-ozdemir/' | relative_url }}#publications">PI's publications</a>.</p>
