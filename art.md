---
layout: page
title: Art
permalink: /art/
description: >
  The art behind the look of Davide Cortinovis's website, from Henri
  Rousseau's jungles to Vietnamese lacquer painting, and his photos.
---

## The look of this website

The colours and textures of the main page are inspired by Henri Rousseau, a French painter. While the settings of his paintings are often jungles, Rousseau never left France and he got inspired by visiting botanical gardens in Paris.

The project page is instead inspired by Vietnamese lacquer painting, or *sơn mài* (*sơn* is the lacquer, the resin from the *sơn* tree, and *mài* means to grind or polish); this is possibly my favourite form of art (aside from street art, of course!). I discovered *sơn mài* while living in Sài Gòn, visiting the Ho Chi Minh City Fine Arts Museum. Below you can see a set of (badly taken) photos of the art from the museum, mostly by the late artist Nguyễn Gia Trí.

## Photos

{% comment %}
  Kept free of blank lines and indentation on purpose: in a Markdown page, a
  blank line inside the list would turn the next tag into a code block.
{% endcomment %}
{%- if site.data.art_photos.size > 0 -%}
<ul class="gallery">
{%- for photo in site.data.art_photos -%}
<li><figure><a href="{{ site.baseurl }}{{ photo.file }}" target="_blank" rel="noopener"><img src="{{ site.baseurl }}{{ photo.file }}" alt="{{ photo.alt | default: photo.caption | escape }}" loading="lazy"></a>{%- if photo.caption -%}<figcaption>{{ photo.caption }}</figcaption>{%- endif -%}</figure></li>
{%- endfor -%}
</ul>
{%- else -%}
<p class="gallery-empty">Photos coming soon.</p>
{%- endif %}
