---
layout: about
title: about
permalink: /
subtitle: <a href='https://www.inria.fr/'>Inria</a>

profile:
  align: right
  image: prof_pic_round.png # circular cut-out with transparent corners
  image_circular: true # crops the image to make it circular


selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # true  includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<style>
  /* One-page site: drop the "about" menu link and show the theme toggle on every screen size. */
  #navbar .nav-item, #navbar .navbar-toggler { display: none; }
  #navbar .navbar-nav { flex-direction: row; justify-content: flex-end; width: 100%; }

  /* Publication miniature on the left, details on the right. */
  @media (min-width: 576px) {
    .publications .abbr { flex: 0 0 33.33%; max-width: 33.33%; }
    .publications .abbr + div { flex: 0 0 66.67%; max-width: 66.67%; }
  }
</style>

<script>
  document.getElementById("navbarNav").classList.add("show");
</script>

I am an AI Research Engineer at Inria, within the [Multispeech](https://team.inria.fr/multispeech/home/) team. 
I am currently working on Audio-visual Fusion for Unsupervised Speech Enhancement using Diffusion Models with Mostafa Sadeghi, Romain Serizel and Jean-Eudes Ayilo.

I previously worked on Deep Reinforcement Learning and Unsupervised Classification.

I also worked as a Software Engineer for several years in image processing, embedded systems and software development.

I did a master's in [AI, Data Science and Machine Learning](https://www.hh.se/english/education/programmes/masters-programme-in-information-technology---data-science-ai-and-machine-learning.html) at Halmstad University (Sweden) and a master's in [Electronics and Telecommunications](https://www.ensil-ensci.unilim.fr/formations/cycle-ingenieur-en-alternance/elt-electronique-et-telecommunications/) at ENSIL (Limoges, France).

<!-- Plain <img> rather than figure.liquid: the responsive WebP copies it would serve are static, which drops the animation. -->
<div style="clear: both; margin: 2rem 0 1.5rem">
  <img src="{{ '/assets/img/avdiffse_demo.gif' | relative_url }}" alt="AVDiffSE demo: a silent lip video and a noisy speech spectrogram go into the model, and reverse diffusion turns Gaussian noise into a clean speech estimate over 30 steps" style="display: block; width: 100%" loading="lazy">
</div>

<h2 style="clear: both">publications</h2>

<div class="publications">

{% bibliography --group_by none %}

</div>
