---
layout: "default"
title: "AP World Resources"
kicker: "Study resources"
intro: "Note guides, maps, exam strategies, key terms, and the dates that actually show up on the exam — gathered from the class resource doc and made easy to browse."
nav: "home"
url: "/"
permalink: "/"
---
<div class="hero" id="top">
  <div class="wrap">
    <h1>AP World Resources<br><span class="thin">everything in one place.</span></h1>
    <p class="lede">{{ page.intro }}</p>
    <div class="chips">
      <span class="chip"><b>8</b> units</span>
      <span class="chip"><b>15</b> chapters</span>
      <span class="chip"><b>4</b> exam formats</span>
      <span class="chip"><b>200+</b> key terms</span>
      <span class="chip"><b>50+</b> key dates</span>
    </div>
  </div>
</div>

<section class="page-wrap" aria-label="Study resources">
  <div class="grid c2 directory">
    {% for item in site.navigation offset:1 %}
      <a class="card" href="{{ site.baseurl }}{{ item.path }}">
        <h2>{{ item.label }} →</h2>
        <p>{{ item.summary }}</p>
      </a>
    {% endfor %}
  </div>
</section>
