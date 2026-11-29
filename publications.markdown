---
layout: page
title: Publications
subtitle: "Journal articles, conference proceedings, and preprints · † denotes equal contribution."
permalink: /publications/
update: "Last Updated: Nov 2026"
---

<div class="pub-controls">
  <div class="filter-tabs" role="tablist" aria-label="Filter publications by type">
    <button type="button" class="filter-tab is-active" data-filter="all">All ({{ site.data.publications | size }})</button>
    <button type="button" class="filter-tab" data-filter="journal">Journals</button>
    <button type="button" class="filter-tab" data-filter="conference">Conferences</button>
    <button type="button" class="filter-tab" data-filter="preprint">Preprints</button>
  </div>
  <input id="pub-search-input" class="pub-search" type="search" placeholder="Filter by title, author, or venue..." aria-label="Filter publications">
</div>

<p id="pub-count-note" class="pub-count-note">Showing all {{ site.data.publications | size }} publications</p>

<div id="pub-list-all" class="pub-list">
  {%- for pub in site.data.publications -%}
    {%- include pub_card.html pub=pub prefix="pub" -%}
  {%- endfor -%}
</div>

<script>
  (function () {
    var tabs = document.querySelectorAll('.filter-tab');
    var searchInput = document.getElementById('pub-search-input');
    var cards = document.querySelectorAll('#pub-list-all .pub-card');
    var countNote = document.getElementById('pub-count-note');
    var activeType = 'all';

    function applyFilter() {
      var q = (searchInput ? searchInput.value : '').trim().toLowerCase();
      var shown = 0;
      cards.forEach(function (card) {
        var typeMatch = activeType === 'all' || card.getAttribute('data-type') === activeType;
        var textMatch = !q || (card.getAttribute('data-search') || '').indexOf(q) !== -1;
        var visible = typeMatch && textMatch;
        card.style.display = visible ? '' : 'none';
        if (visible) shown += 1;
      });
      if (countNote) {
        countNote.textContent = 'Showing ' + shown + ' of ' + cards.length + ' publications';
      }
    }

    tabs.forEach(function (tab) {
      tab.addEventListener('click', function () {
        tabs.forEach(function (t) { t.classList.remove('is-active'); });
        tab.classList.add('is-active');
        activeType = tab.getAttribute('data-filter');
        applyFilter();
      });
    });

    if (searchInput) {
      searchInput.addEventListener('input', applyFilter);
    }
  })();
</script>
