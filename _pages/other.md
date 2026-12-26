---
layout: academic-page
title: Other
permalink: /other/
description: Presentations, awards, professional service, creative projects, and travel.
nav: true
nav_order: 4
---

<style>
  .other-page .periodical {
    display: none !important;
  }

  .other-section-title {
    margin: 3.4rem 0 0.75rem;
  }

  .other-section-title:first-of-type {
    margin-top: 0;
  }

  .other-page .publications {
    margin-top: 0.75rem;
  }

  .other-page .publications ol.bibliography,
  .other-page .publications ol.bibliography > li:last-child {
    margin-bottom: 0;
  }

  .other-list ul {
    margin: 0;
    padding-left: 1.25rem;
  }

  .other-list li {
    line-height: 1.55;
  }

  .other-list li + li {
    margin-top: 0.45rem;
  }

  .project-list li + li {
    margin-top: 0.8rem;
  }

  .other-subtitle {
    margin: 1.1rem 0 0.4rem;
    font-size: 0.74rem;
    font-weight: 600;
    letter-spacing: 0.07em;
    text-transform: uppercase;
    color: var(--global-text-color-light);
  }

  .award-row {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    gap: 1rem;
  }

  html[data-theme="dark"] .entry-logo--amazon {
    box-sizing: border-box;
    padding: 0.06em;
    border-radius: 0.16em;
    background: #f2f0eb;
  }

  .entry-item {
    display: grid;
    grid-template-columns: 40px minmax(0, 1fr) auto;
    align-items: center;
    column-gap: 14px;
    padding: 0.35rem 0;
  }

  .entry-logo {
    width: 20px;
    height: 20px;
    justify-self: center;
    object-fit: contain;
  }

  .entry-logo--seal {
    width: 30px;
    height: 30px;
  }

  .entry-logo--wide {
    width: 40px;
    height: auto;
  }

  .entry-info {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    gap: 0 0.5rem;
    line-height: 1.45;
  }

  .entry-name {
    font-weight: 600;
  }

  .entry-detail,
  .entry-date {
    font-size: 0.92em;
    color: var(--global-text-color-light);
  }

  .entry-date {
    white-space: nowrap;
  }

  .travel-map-block {
    width: 100%;
    margin: 0;
  }

  .interest-description {
    margin: 0 0 0.8rem;
    color: var(--c-text-2);
    font-size: 0.94rem;
    line-height: 1.6;
    text-wrap: pretty;
  }

  .project-awards {
    margin: 0.15rem 0 0;
    color: var(--global-text-color-light);
    font-family: var(--font-serif);
    font-size: 0.9rem;
    font-weight: 500;
    line-height: 1.45;
  }

  .project-row {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    gap: 1rem;
  }

  .travel-map-description {
    margin: 0 0 0.65rem;
    color: var(--global-text-color-light);
  }

  .travel-map-frame {
    width: 100%;
    height: 360px;
    display: block;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.75rem;
    background: var(--global-bg-color);
    box-shadow: 0 0.25rem 1rem rgba(0, 0, 0, 0.08);
  }

  html[data-theme="dark"] .travel-map-frame {
    box-shadow: 0 0.25rem 1rem rgba(0, 0, 0, 0.24);
  }

  @media (max-width: 576px) {
    .entry-item {
      grid-template-columns: 36px minmax(0, 1fr);
    }

    .entry-logo {
      width: 18px;
      height: 18px;
    }

    .entry-logo--seal {
      width: 26px;
      height: 26px;
    }

    .entry-logo--wide {
      width: 36px;
      height: auto;
    }

    .entry-date {
      grid-column: 2;
    }

    .travel-map-block {
      width: 100%;
    }

    .travel-map-frame {
      height: 300px;
    }
  }
</style>

<div class="other-page">

<h3 class="other-section-title">Talks &amp; Posters<span class="title-emoji" aria-hidden="true">🎤</span></h3>

<div class="entry-list">
  <div class="entry-item">
    <img class="entry-logo entry-logo--seal" src="{{ '/assets/img/venues/msu.svg' | relative_url }}" alt="" aria-hidden="true">
    <div class="entry-info">
      <span class="entry-name">Michigan State University</span>
      <span class="entry-detail">Guest Lecture in Statistical Theory of Deep Learning</span>
    </div>
    <span class="entry-date">Nov 2026</span>
  </div>
  <div class="entry-item">
    <img class="entry-logo entry-logo--wide" src="{{ '/assets/img/venues/aistats.svg' | relative_url }}" alt="" aria-hidden="true">
    <div class="entry-info">
      <span class="entry-name">AISTATS 2026</span>
      <span class="entry-detail">Poster · Tangier, Morocco</span>
    </div>
    <span class="entry-date">May 2026</span>
  </div>
</div>

<h3 class="other-section-title">Awards &amp; Service<span class="title-emoji" aria-hidden="true">🏆</span></h3>

<p class="other-subtitle">Awards</p>

<div class="other-list">
  <ul>
    <li>
      <div class="award-row">
        <span>NeurIPS Financial Assistance Award</span>
        <span class="entry-date">2026</span>
      </div>
    </li>
    <li>
      <div class="award-row">
        <span>Outstanding Graduate Award</span>
        <span class="entry-date">2024</span>
      </div>
    </li>
    <li>
      <div class="award-row">
        <span><a href="https://news.ustc.edu.cn/info/1047/86937.htm">First Prize, National Finals of Cesim Elite China Business Simulation</a></span>
        <span class="entry-date">2024</span>
      </div>
    </li>
  </ul>
</div>

<p class="other-subtitle">Service</p>

<div class="other-list">
  <ul>
    <li><strong>Reviewer:</strong> AISTATS, NeurIPS, ICLR, IEEE TSE</li>
  </ul>
</div>

<h3 class="other-section-title">Personal Projects<span class="title-emoji" aria-hidden="true">✨</span></h3>

<p class="interest-description">I enjoy building side projects.</p>

<div class="other-list project-list">
  <ul>
    <li>
      <div class="project-row">
        <div>
          <strong><a href="https://mp.weixin.qq.com/s/kirbXPsOJGJEb_m4kxt8CA">CS PhD Application Assistant</a></strong>
          <span class="entry-detail"> · Datawhale AI Summer Camp</span>
        </div>
        <span class="entry-date">2024</span>
      </div>
      <p class="project-awards">Outstanding Project Award · Best Innovation Award</p>
    </li>
    <li>
      <strong>Travel Footprints</strong>
      <div class="travel-map-block">
      <p class="travel-map-description">Here's a map of the places I've visited!</p>

<iframe
  id="travel-footprints-map"
  class="travel-map-frame"
  src="{{ '/assets/travel-map/index.html' | relative_url }}?embed=1&amp;v=point-size-2"
  title="Weiyi He's travel footprints"
  loading="lazy"
  referrerpolicy="no-referrer"
></iframe>
      </div>
    </li>
  </ul>
</div>

<script>
  (() => {
    const frame = document.getElementById('travel-footprints-map');
    if (!frame) return;

    const syncTheme = () => {
      const theme = document.documentElement.dataset.theme === 'dark' ? 'dark' : 'light';
      if (!frame.contentWindow) return;

      let targetOrigin = '*';
      try {
        targetOrigin = new URL(frame.src, window.location.href).origin;
      } catch (_) {
        // The iframe still accepts the theme when its URL cannot be resolved.
      }
      frame.contentWindow.postMessage({ type: 'via-theme', theme, palette: document.documentElement.dataset.palette }, targetOrigin);
    };

    const scheduleThemeSync = () => {
      syncTheme();
      window.setTimeout(syncTheme, 150);
      window.setTimeout(syncTheme, 600);
    };

    frame.addEventListener('load', scheduleThemeSync);
    window.addEventListener('message', (event) => {
      if (event.source === frame.contentWindow && event.data?.type === 'via-ready') {
        scheduleThemeSync();
      }
    });
    new MutationObserver(scheduleThemeSync).observe(document.documentElement, {
      attributes: true,
      attributeFilter: ['data-theme', 'data-palette'],
    });
  })();
</script>

</div>
