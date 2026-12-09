---
layout: page
title: People
permalink: /people/
ref: people
description: The teams and experts behind MECANET.
nav: true
nav_order: 4
---

{% assign p = site.data.people %}

<section class="mx-section" style="margin-top: 1rem">
  <h2>Coordination</h2>
  <div class="mx-grid-2">
    {% for c in p.coordinators %}
      <div class="mx-card mx-person">
        <span class="mx-avatar">{{ c.initials }}</span>
        <div>
          <h3>{{ c.name }}</h3>
          <p><b>{{ c.role }}</b></p>
          {% if c.title %}<p class="mx-person-title">{{ c.title }}</p>{% endif %}
          <p>{{ c.affiliation }}</p>
        </div>
      </div>
    {% endfor %}
    <div class="mx-card mx-person">
      <span class="mx-avatar">{{ p.engineer.initials }}</span>
      <div>
        <h3>{{ p.engineer.name }}</h3>
        <p><b>{{ p.engineer.role }}</b></p>
        {% if p.engineer.title %}<p class="mx-person-title">{{ p.engineer.title }}</p>{% endif %}
        <p>{{ p.engineer.affiliation }}</p>
      </div>
    </div>
  </div>
</section>

<section class="mx-section">
  <h2>Expert committee</h2>
  <p class="mx-section-intro">
    Specialists of every technique in the portfolio. The committee reviews complex or interdisciplinary requests and guides how the
    portfolio evolves.
  </p>
  {% if p.expert_committee.size > 0 %}
    <ul class="mx-chips">
      {% for m in p.expert_committee %}<li>{{ m }}</li>{% endfor %}
    </ul>
  {% else %}
    <p class="mx-note">Composition to be announced.</p>
  {% endif %}
</section>

<section class="mx-section">
  <h2>Steering committee (COPIL)</h2>
  {% comment %}TODO: one sentence on the COPIL's role (to be provided by Etienne).{% endcomment %}
  {% assign t = site.data.i18n[page.lang] | default: site.data.i18n.en %}
  {% assign copil_groups = 'Nice:copil_group_nice|Marseille:copil_group_marseille|Montpellier:copil_group_montpellier|Canceropôle PACA:copil_group_canceropole' | split: '|' %}
  {% for g in copil_groups %}
    {% assign g_parts = g | split: ':' %}
    {% assign g_key = g_parts[1] %}
    {% assign members = p.copil | where: 'site', g_parts[0] %}
    {% if members.size > 0 %}
      <h3 class="mx-subhead">{{ t[g_key] }}</h3>
      <ul class="mx-list-plain">
        {% for m in members %}
          <li><b>{{ m.name }}</b>{% if m.title %} · {{ m.title }}{% endif %} · <a href="{{ m.url }}" target="_blank" rel="noopener">{{ m.affiliation }}</a></li>
        {% endfor %}
      </ul>
    {% endif %}
  {% endfor %}
</section>

<section class="mx-section">
  <h2>Partner institutes</h2>
  <ul class="mx-list-plain">
    {% for i in p.institutes %}
      <li><b>{% if i.url %}<a href="{{ i.url }}" target="_blank" rel="noopener">{{ i.name }}</a>{% else %}{{ i.name }}{% endif %}</b> · {{ i.full }}, {{ i.city }}</li>
    {% endfor %}
  </ul>
</section>

<section class="mx-section">
  <h2>Selected references</h2>
  <ul>
    {% for r in p.references %}
      <li>{{ r.text }} <a href="https://doi.org/{{ r.doi }}" target="_blank" rel="noopener">doi:{{ r.doi }}</a></li>
    {% endfor %}
  </ul>
</section>
