---
layout: about
title: about
permalink: /
subtitle: <a href='https://www.inria.fr/'>Inria</a>

profile:
  align: right
  image: vosges_round.png # circular cut-out of vosges.jpg with transparent corners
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

  /* No footer: the copyright line is hard-coded in the theme's footer include. */
  footer[role="contentinfo"] { display: none; }

  /* Font Awesome 7's Medium glyph renders as a clipped "Me" square; draw Medium's mark instead,
     masked so it keeps the theme's icon colour, hover colour and dark mode. */
  .contact-icons .fa-medium::before {
    content: "";
    display: inline-block;
    width: 1.25em;
    height: 1em;
    vertical-align: -0.125em;
    background-color: var(--global-text-color);
    -webkit-mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24'%3E%3Cpath d='M13.54 12a6.8 6.8 0 0 1-6.77 6.82A6.8 6.8 0 0 1 0 12a6.8 6.8 0 0 1 6.77-6.82A6.8 6.8 0 0 1 13.54 12zm7.42 0c0 3.54-1.51 6.42-3.38 6.42-1.87 0-3.39-2.88-3.39-6.42s1.52-6.42 3.39-6.42 3.38 2.88 3.38 6.42M24 12c0 3.17-.53 5.75-1.19 5.75-.66 0-1.19-2.58-1.19-5.75s.53-5.75 1.19-5.75C23.47 6.25 24 8.83 24 12z'/%3E%3C/svg%3E") center / contain no-repeat;
    mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24'%3E%3Cpath d='M13.54 12a6.8 6.8 0 0 1-6.77 6.82A6.8 6.8 0 0 1 0 12a6.8 6.8 0 0 1 6.77-6.82A6.8 6.8 0 0 1 13.54 12zm7.42 0c0 3.54-1.51 6.42-3.38 6.42-1.87 0-3.39-2.88-3.39-6.42s1.52-6.42 3.39-6.42 3.38 2.88 3.38 6.42M24 12c0 3.17-.53 5.75-1.19 5.75-.66 0-1.19-2.58-1.19-5.75s.53-5.75 1.19-5.75C23.47 6.25 24 8.83 24 12z'/%3E%3C/svg%3E") center / contain no-repeat;
  }
  .contact-icons a:hover .fa-medium::before { background-color: var(--global-theme-color); }

  /* Round play buttons centred under the two spectrograms of the AVSE GIF; left offsets are the spectrograms' centres in the GIF. */
  .avse-audio { position: relative; height: 2.75rem; margin-top: 0.5rem; }
  .avse-play {
    position: absolute;
    transform: translateX(-50%);
    width: 2.5rem;
    height: 2.5rem;
    padding: 0;
    font-size: 0.9rem;
    color: var(--global-text-color);
    background: transparent;
    border: 1px solid var(--global-text-color);
    border-radius: 50%;
    cursor: pointer;
  }
  .avse-play .fa-play { margin-left: 0.15em; } /* optical centring of the triangle */
  .avse-play:hover, .avse-play.playing { color: var(--global-theme-color); border-color: var(--global-theme-color); }

  /* Publication miniature on the left, details on the right. */
  @media (min-width: 576px) {
    .publications .abbr { flex: 0 0 33.33%; max-width: 33.33%; }
    .publications .abbr + div { flex: 0 0 66.67%; max-width: 66.67%; }
  }
</style>

<script>
  document.getElementById("navbarNav").classList.add("show");

  // One sample plays at a time: starting one pauses the other, and each button toggles play/pause.
  document.addEventListener("DOMContentLoaded", function () {
    const buttons = document.querySelectorAll(".avse-play");
    buttons.forEach(function (button) {
      const audio = new Audio(button.dataset.src);
      const icon = button.querySelector("i");
      button.audio = audio;
      audio.addEventListener("play", function () {
        buttons.forEach(function (other) {
          if (other !== button) other.audio.pause();
        });
        button.classList.add("playing");
        icon.className = "fa-solid fa-pause";
      });
      audio.addEventListener("pause", function () {
        button.classList.remove("playing");
        icon.className = "fa-solid fa-play";
      });
      audio.addEventListener("ended", function () {
        audio.currentTime = 0;
      });
      button.addEventListener("click", function () {
        if (audio.paused) audio.play();
        else audio.pause();
      });
    });
  });
</script>

I am an AI Research Engineer at Inria, within the [Multispeech](https://team.inria.fr/multispeech/home/) team. 
I am currently working on Audio-visual Fusion for Unsupervised Speech Enhancement using Diffusion Models with Mostafa Sadeghi, Romain Serizel and Jean-Eudes Ayilo.

I previously worked on Deep Reinforcement Learning and Unsupervised Classification.

I also worked as a Software Engineer for several years in image processing, embedded systems and software development.

I did a master's in [AI, Data Science and Machine Learning](https://www.hh.se/english/education/programmes/masters-programme-in-information-technology---data-science-ai-and-machine-learning.html) at Halmstad University (Sweden) and a master's in [Electronics and Telecommunications](https://www.ensil-ensci.unilim.fr/formations/cycle-ingenieur-en-alternance/elt-electronique-et-telecommunications/) at ENSIL (Limoges, France).

<!-- Plain <img> rather than figure.liquid: the responsive WebP copies it would serve are static, which drops the animation. -->
<div style="clear: both; margin: 2rem 0 1.5rem">
  <img src="{{ '/assets/img/avdiffse_demo.gif' | relative_url }}" alt="AVDiffSE demo: a silent lip video and a noisy speech spectrogram go into the model, and reverse diffusion turns Gaussian noise into a clean speech estimate over 30 steps" style="display: block; width: 100%" loading="lazy">
  <div class="avse-audio">
    <button type="button" class="avse-play" style="left: 20.4%" data-src="{{ '/assets/audio/noisy_input.wav' | relative_url }}" aria-label="Play noisy audio input" title="Noisy audio input"><i class="fa-solid fa-play"></i></button>
    <button type="button" class="avse-play" style="left: 79.6%" data-src="{{ '/assets/audio/clean_speech_estimate.wav' | relative_url }}" aria-label="Play clean speech estimate" title="Clean speech estimate"><i class="fa-solid fa-play"></i></button>
  </div>
</div>

<h2 style="clear: both">publications</h2>

<div class="publications">

{% bibliography --group_by none %}

</div>
