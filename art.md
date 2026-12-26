---
layout: page
title: Art
permalink: /art/
description: >
  The art behind the look of Davide Cortinovis's website, and his photos.
---

## The look of this website

The colours and textures of this site are inspired by **Vietnamese lacquer painting**, known in Vietnamese as *sơn mài*. *Sơn* is the lacquer, a resin tapped from the *sơn* tree, and *mài* means to grind or polish, which is how the pictures are made.

A lacquer painting is built up from the back, layer after layer, on a black lacquered board. The artist sets down coloured lacquer, gold and silver leaf, and fragments of eggshell, then grinds the surface back so that the hidden layers reappear: gold starts to glow and the eggshell turns into a fine crackle. The medium became a form of fine art painting in Hanoi in the 1930s, at the Indochina Fine Arts College.

That is where the gold of the opening screen and the black, red, gold and ivory of the rest of the page come from. The painting in the background, with its silver moon, cranes, eggshell mountains, bamboo and lotus, was made for this site. It is not a copy of any existing artwork.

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
