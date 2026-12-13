---
layout: default
title: Rob Baker
---

# Hi, I'm Rob

<p class="tagline">Writer and literary editor in Worcester County, Massachusetts.</p>

I write poems, flash fiction, and short stories in Worcester County, Massachusetts. I am Assistant Managing Editor of *The Worcester Review* and a board member of the Worcester County Poetry Association. I am also Founding Editor of two journals: *Three Decker*, a bi-annual magazine for Worcester County writers, and *&mdash;after*, an art journal where each piece responds to an inspiring work. I build tools for writers, such as KeepWrit, and I keep Awesome Ergodic Literature, a list of ergodic books and works. I am writing my first novel.

{% comment %}
  Writing: the list comes from _data/publications.yml, newest first.
  The whole section (heading too) stays hidden while that list is empty.
{% endcomment %}
{%- assign publications = site.data.publications | sort: "date" | reverse -%}
{%- if publications.size > 0 %}

## Writing

<ul role="list">
  {%- for pub in publications %}
  <li>
    {% if pub.url %}<a href="{{ pub.url }}">&ldquo;{{ pub.title }}&rdquo;</a>{% else %}&ldquo;{{ pub.title }}&rdquo;{% endif %}
    <span class="note"><em>{{ pub.journal }}</em>, <time datetime="{{ pub.date | date: '%Y-%m-%d' }}">{{ pub.date | date: '%B %Y' }}</time></span>
  </li>
  {%- endfor %}
</ul>
{%- endif %}

## Editing and community

<ul role="list">
  <li>
    <a href="https://theworcesterreview.org"><em>The Worcester Review</em></a>
    <span class="note">Assistant Managing Editor. The annual journal of the Worcester County Poetry Association, publishing since 1972.</span>
  </li>
  <li>
    <a href="https://threedecker.org"><em>Three Decker</em></a>
    <span class="note">Founding Editor. A bi-annual literary magazine for poets and writers living, working, or attending school in Worcester County, MA.</span>
  </li>
  <li>
    <a href="https://afterjournal.org"><em>&mdash;after</em></a>
    <span class="note">Founding Editor. A monthly art journal where every submission (fiction, poetry, art, photography, music) is written in reaction to an inspirational work.</span>
  </li>
  <li>
    <a href="https://www.worcestercountypoetry.org">Worcester County Poetry Association</a>
    <span class="note">Board member. A nonprofit supporting poets and readers in central Massachusetts.</span>
  </li>
</ul>

## Resources for writers

<ul role="list">
  <li>
    KeepWrit (coming soon)
    <span class="note">An online platform to support a daily writing practice, featuring daily word count goals, statuses, tagging, and views to track your best work.</span>
  </li>
  <li>
    <a href="https://ergodic.rrbaker.com">Awesome Ergodic Literature</a>
    <span class="note">A curated list of ergodic literature (texts that take nontrivial effort to traverse), organized by reading mechanics: footnote mazes, multiple paths, permutational and reader-assembled works, hypertext, and more.</span>
  </li>
</ul>
