---
layout: default
title: Premiações
subtitle: Trabalhos premiados na XI ERAD/SE 2026
permalink: /premiacoes
---

## Premiações {#premiacoes}

Parabéns a todos os autores premiados e a todos que apresentaram trabalhos na {{ site.event.sigla }}!

{% for cat in site.data.premiacoes %}
<h3 class="premio-categoria">{{ cat.icone }} {{ cat.categoria }}</h3>
<div class="premios-grid">
  {% for p in cat.premios %}
  <div class="premio-card{% if p.tipo == 'Melhor trabalho' %} premio-melhor{% endif %}">
    <span class="premio-tipo">{% if p.tipo == 'Melhor trabalho' %}🏆{% else %}🏅{% endif %} {{ p.tipo }}</span>
    <h4>{{ p.titulo }}</h4>
    <p class="premio-autores">{{ p.autores }} <span class="premio-inst">({{ p.instituicao }})</span></p>
  </div>
  {% endfor %}
</div>
{% endfor %}
