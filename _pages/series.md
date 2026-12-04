---
title: "Series"
permalink: /series/
---

Las entradas agrupadas por tema, de la más antigua a la más reciente.

{% assign series = "gaisler|LEON3, GRLIB y GRMON|Depuración y software para procesadores LEON3, la biblioteca GRLIB y los dispositivos de Gaisler.;atsam4s|ARM Cortex-M4 (ATSAM4S)|Programación bare-metal de microcontroladores SAM4S sin ASF.;fpga|FPGA|Vivado, MicroBlaze y SoC LEON3 sobre placas Digilent.;archlinux|Arch Linux|Instalación y administración de Arch Linux en el PC de trabajo.;podman|DevOps con podman|Servicios autoalojados en contenedores sobre Fedora." | split: ";" %}

{% for s in series %}
{% assign p = s | split: "|" %}
{% assign tag = p[0] %}
<h2 id="{{ tag }}">{{ p[1] }}</h2>
<p>{{ p[2] }}</p>
<ul>
{% assign posts = site.tags[tag] | sort: "date" %}
{% for post in posts %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a> <small>({{ post.date | date: "%Y" }})</small></li>
{% endfor %}
</ul>
{% endfor %}

El resto de etiquetas está en [Etiquetas](/tags/).
