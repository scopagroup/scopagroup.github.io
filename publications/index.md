---
layout: default
title: "Publications"
description: "Journal articles, preprints, conference papers, book chapters, talks, and posters by members of the SCOPA group, newest first and filterable by type."
permalink: /publications/
---

# Publications & Presentations

Below you can find the publications, talks, and posters of members of the SCOPA group, newest first. Names of group members are shown in bold. A more complete list of publications can be found on the [Google Scholar profile](https://scholar.google.com/citations?user=CJc0_msAAAAJ) of Andreas Mang.

{%- assign cats = site.data.publications | map: "category" -%}
{%- assign n_journal     = 0 -%}{%- assign n_preprint = 0 -%}{%- assign n_conference = 0 -%}
{%- assign n_book        = 0 -%}{%- assign n_chapter  = 0 -%}
{%- for c in cats -%}
  {%- case c -%}
    {%- when "journal" -%}{%- assign n_journal = n_journal | plus: 1 -%}
    {%- when "preprint" -%}{%- assign n_preprint = n_preprint | plus: 1 -%}
    {%- when "conference" -%}{%- assign n_conference = n_conference | plus: 1 -%}
    {%- when "book" -%}{%- assign n_book = n_book | plus: 1 -%}
    {%- when "bookchapter" -%}{%- assign n_chapter = n_chapter | plus: 1 -%}
  {%- endcase -%}
{%- endfor -%}
{%- assign n_talk = site.data.talks | size -%}
{%- assign n_poster = site.data.posters | size -%}
{%- comment -%}
  Trailing `%}` (not `-%}`) is deliberate: it preserves the blank line that
  follows, without which kramdown treats the <div> below as inline text.
{%- endcomment -%}
{%- assign n_all = cats | size | plus: n_talk | plus: n_poster %}

<div class="pub-filters">
  <div class="pub-filter-group" role="group" aria-label="Filter by type">
    <button type="button" class="pub-filter active" data-filter-type="all" aria-pressed="true">All <span class="pub-filter-n">{{ n_all }}</span></button>
    <button type="button" class="pub-filter" data-filter-type="journal" aria-pressed="false">Journal <span class="pub-filter-n">{{ n_journal }}</span></button>
    <button type="button" class="pub-filter" data-filter-type="preprint" aria-pressed="false">Preprint <span class="pub-filter-n">{{ n_preprint }}</span></button>
    <button type="button" class="pub-filter" data-filter-type="conference" aria-pressed="false">Conference <span class="pub-filter-n">{{ n_conference }}</span></button>
    <button type="button" class="pub-filter" data-filter-type="book" aria-pressed="false">Book <span class="pub-filter-n">{{ n_book }}</span></button>
    <button type="button" class="pub-filter" data-filter-type="bookchapter" aria-pressed="false">Chapter <span class="pub-filter-n">{{ n_chapter }}</span></button>
    <button type="button" class="pub-filter" data-filter-type="talk" aria-pressed="false">Talk <span class="pub-filter-n">{{ n_talk }}</span></button>
    <button type="button" class="pub-filter" data-filter-type="poster" aria-pressed="false">Poster <span class="pub-filter-n">{{ n_poster }}</span></button>
  </div>
</div>

<section class="output-section" id="section-publications">
<h2>Publications</h2>
{%- assign years = site.data.publications | group_by: "year" %}
{%- for year in years %}
<div class="pub-year-group">
<h3 class="pub-year">{{ year.name }}</h3>
<ul class="pub-list">
{%- for pub in year.items %}
  {%- assign authors = pub.authors | escape %}
  {%- for member in site.data.members %}
    {%- capture bold %}<strong>{{ member }}</strong>{% endcapture %}
    {%- assign authors = authors | replace: member, bold %}
  {%- endfor %}
  <li class="pub-item" data-category="{{ pub.category }}">
    <div class="pub-title">{{ pub.title | escape }}</div>
    <div class="pub-meta">{{ authors }}. {% if pub.venue and pub.venue != "" %}{{ pub.venue | escape }}{% else %}{{ pub.year }}{% endif %}.</div>
    <div class="pub-links">
      {%- if pub.category == "bookchapter" %}<span class="pub-category bookchapter">chapter</span>
      {%- else %}<span class="pub-category {{ pub.category }}">{{ pub.category }}</span>
      {%- endif %}
      {%- if pub.doi %}<a href="{{ pub.doi }}">doi</a>{% endif %}
      {%- if pub.arxiv %}<a href="{{ pub.arxiv }}">arXiv</a>{% endif %}
    </div>
  </li>
{%- endfor %}
</ul>
</div>
{%- endfor %}
</section>

<section class="output-section" id="section-talks">
<h2>Talks</h2>
{%- assign years = site.data.talks | group_by: "year" %}
{%- for year in years %}
<div class="pub-year-group">
<h3 class="pub-year">{{ year.name }}</h3>
<ul class="pub-list">
{%- for talk in year.items %}
  <li class="pub-item" data-category="talk">
    <div class="pub-title">{{ talk.title | escape }}</div>
    <div class="pub-meta">{{ talk.speaker | escape }}. {{ talk.kind | escape }}{% if talk.host %} (host: {{ talk.host | escape }}){% endif %} at {{ talk.venue | escape }}{% if talk.acronym or talk.session %} ({% if talk.acronym %}{{ talk.acronym | escape }}{% if talk.session %}; {% endif %}{% endif %}{% if talk.session %}Session: {{ talk.session | escape }}{% endif %}){% endif %}, {{ talk.location | escape }}, {{ talk.year }}.</div>
    <div class="pub-links"><span class="pub-category talk">talk</span></div>
  </li>
{%- endfor %}
</ul>
</div>
{%- endfor %}
</section>

<section class="output-section" id="section-posters">
<h2>Posters</h2>
{%- assign years = site.data.posters | group_by: "year" %}
{%- for year in years %}
<div class="pub-year-group">
<h3 class="pub-year">{{ year.name }}</h3>
<ul class="pub-list">
{%- for poster in year.items %}
  <li class="pub-item" data-category="poster">
    <div class="pub-title">{{ poster.title | escape }}</div>
    <div class="pub-meta">{{ poster.speaker | escape }}. Poster at {{ poster.venue | escape }}{% if poster.acronym %} ({{ poster.acronym | escape }}){% endif %}, {{ poster.location | escape }}, {{ poster.year }}.</div>
    <div class="pub-links"><span class="pub-category poster">poster</span></div>
  </li>
{%- endfor %}
</ul>
</div>
{%- endfor %}
</section>

<p class="pub-status visually-hidden" role="status" aria-live="polite"></p>
<p class="pub-empty" hidden>No entries match the selected filter.</p>

<script>
(function () {
  var typeBtns = Array.prototype.slice.call(document.querySelectorAll('.pub-filter'));
  var sections = Array.prototype.slice.call(document.querySelectorAll('.output-section'));
  var yearGroups = Array.prototype.slice.call(document.querySelectorAll('.pub-year-group'));
  var items = Array.prototype.slice.call(document.querySelectorAll('.pub-item'));
  var empty = document.querySelector('.pub-empty');
  var status = document.querySelector('.pub-status');
  var curType = 'all';

  function apply() {
    var visible = 0;
    items.forEach(function (it) {
      var show = curType === 'all' || it.getAttribute('data-category') === curType;
      it.hidden = !show;
      if (show) { visible++; }
    });
    // Hide a year heading when the filter leaves nothing under it.
    yearGroups.forEach(function (grp) {
      grp.hidden = grp.querySelectorAll('.pub-item:not([hidden])').length === 0;
    });
    sections.forEach(function (sec) {
      var shown = sec.querySelectorAll('.pub-item:not([hidden])').length;
      sec.hidden = shown === 0;
    });
    if (empty) { empty.hidden = visible !== 0; }
    if (status) {
      status.textContent = visible + (visible === 1 ? ' entry' : ' entries') +
        ' shown' + (curType === 'all' ? '' : ' for filter: ' + curType) + '.';
    }
  }

  typeBtns.forEach(function (btn) {
    btn.addEventListener('click', function () {
      curType = this.getAttribute('data-filter-type');
      typeBtns.forEach(function (b) {
        var active = b === btn;
        b.classList.toggle('active', active);
        b.setAttribute('aria-pressed', active ? 'true' : 'false');
      });
      apply();
    });
  });
})();
</script>
