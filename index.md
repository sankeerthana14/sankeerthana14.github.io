---
layout: default
title: Home
permalink: /
description: "Research, writing and reflections on AI safety, interpretability and model behaviour."
---

<style>

/* =========================================
   ABOUT ME — DARK EDITORIAL SECTION
   ========================================= */

.personal-about {
  --about-background: #1b3031;
  --about-heading: #f4f1e8;
  --about-text: #c5d0ca;
  --about-accent: #d9b89b;
  --about-border: #526963;

  position: relative;
  isolation: isolate;
  overflow: hidden;

  background: var(--about-background);
  color: var(--about-text);

  margin: 20px 0 35px;
  padding: clamp(32px, 4.5vw, 65px);
}


/* Decorative background circles */

.personal-about::before {
  content: "";
  position: absolute;

  top: -260px;
  right: -180px;

  width: 560px;
  height: 560px;

  border-radius: 50%;
  background: #27413f;

  opacity: 0.5;
  z-index: -1;

  pointer-events: none;
}

.personal-about::after {
  content: "";
  position: absolute;

  top: -220px;
  right: -140px;

  width: 480px;
  height: 480px;

  border: 1px solid #49635c;
  border-radius: 50%;

  box-shadow:
    0 0 0 50px rgba(73, 99, 92, 0.09),
    0 0 0 100px rgba(73, 99, 92, 0.05);

  z-index: -1;
  pointer-events: none;
}


/* Section label */

.personal-about .about-eyebrow {
  display: block;

  font-family: var(--mono);
  font-size: 12px;
  font-weight: 600;

  letter-spacing: 0.12em;
  color: var(--about-accent);

  margin: 0 0 18px;
}

.personal-about .about-rule {
  display: block;

  width: 35px;
  height: 1px;

  background: var(--about-accent);

  margin-bottom: 26px;
}


/* Two-column layout */

.personal-about .about-personal-grid {
  display: grid;

  grid-template-columns:
    minmax(0, 1.5fr)
    minmax(0, 1fr);

  align-items: center;

  gap: clamp(35px, 5vw, 85px);
}

.personal-about .about-copy {
  min-width: 0;
}


/* About Me heading */

.personal-about .about-title {
  font-family: var(--serif);

  font-size: clamp(43px, 4.8vw, 68px);
  font-weight: 400;

  line-height: 1.12;
  letter-spacing: -0.035em;

  color: var(--about-heading);

  margin: 0 0 28px;
}

.personal-about .about-title em {
  color: var(--about-accent);

  font-weight: 400;
  font-style: italic;
}


/* Personal introduction */

.personal-about .about-body {
  display: block;

  font-size: 16px;
  line-height: 1.85;

  color: var(--about-text);
}

.personal-about .about-body p {
  margin: 0 0 19px;
}

.personal-about .about-body p:last-child {
  margin-bottom: 0;
}

.personal-about .about-body ul {
  margin: 0 0 19px;
  padding-left: 1.25em;
  list-style: disc;
}

.personal-about .about-body li {
  padding-left: 0.15em;
  margin: 0 0 12px;
}

.personal-about .about-body li:last-child {
  margin-bottom: 0;
}

.personal-about .about-body li::marker {
  color: var(--about-accent);
}

.personal-about .about-body strong {
  color: var(--about-heading);
  font-weight: 600;
}


/* =========================================
   CIRCULAR PROFILE PHOTOGRAPH
   ========================================= */

.personal-about .about-portrait {
  position: relative;

  width: 100%;
  max-width: 370px;

  margin: 0 auto;
  padding: 15px;

  box-sizing: border-box;
  text-align: center;
}


/* Outer circular frame */

.personal-about .portrait-outer {
  position: relative;

  width: 100%;
  aspect-ratio: 1 / 1;

  padding: 10px;

  box-sizing: border-box;

  border: 1px solid #91a48f;
  border-radius: 50%;
}


/* Inner circular frame */

.personal-about .portrait-inner {
  position: relative;

  width: 100%;
  height: 100%;

  padding: 5px;

  box-sizing: border-box;

  border: 1px solid #607c70;
  border-radius: 50%;
}


/* Circular image crop */

.personal-about .portrait-crop {
  position: relative;

  width: 100%;
  aspect-ratio: 1 / 1;

  border-radius: 50%;
  overflow: hidden;

  background: #304946;
}


/*
   Crop settings tailored to the supplied photo.

   Width: controls zoom.
   Left: controls horizontal position.
   Top: controls vertical position.

   The original photograph remains unchanged.
*/

.personal-about .portrait-crop img {
  position: static;
  display: block;

  width: 100%;
  height: 100%;
  max-width: 100%;

  object-fit: cover;
  object-position: center;

  transform: translateX(-3%) scale(1.25);
  transform-origin: 50% 35%;   

  border-radius: 50%;

  margin: 0;
  padding: 0;
  border: 0;
}

/* Portrait caption */

.personal-about .portrait-caption {
  font-family: var(--serif);

  font-size: 16px;
  font-weight: 400;
  font-style: italic;

  line-height: 1.5;
  color: #c1cebd;

  margin: 20px 0 0;

  text-align: center;
}


/* =========================================
   CURRENT RESEARCH INTERESTS
   ========================================= */

.personal-about .about-interests {
  display: flex;

  align-items: center;
  flex-wrap: wrap;

  gap: 16px 25px;

  margin-top: 35px;
  padding-top: 25px;

  border-top: 1px solid var(--about-border);
}

.personal-about .about-interests-label {
  font-family: var(--mono);

  font-size: 11px;
  letter-spacing: 0.08em;

  color: #aebeb4;

  text-transform: uppercase;
}

.personal-about .about-interest-tags {
  display: flex;
  flex-wrap: wrap;

  gap: 10px;
}

.personal-about .about-interest-tags span {
  display: inline-block;

  color: #d6e1d6;

  background: #304946;

  border: 1px solid #48635b;

  padding: 7px 12px;

  font-size: 12px;
  font-weight: 500;
}


/* =========================================
   RESEARCH JOURNAL PREVIEW
   ========================================= */

.writing-preview .journal-preview-title {
  font-family: var(--serif);

  font-size: clamp(45px, 5vw, 68px);
  font-weight: 400;

  line-height: 1.12;
  letter-spacing: -0.035em;

  margin: 12px 0 20px;
}

.writing-preview .journal-preview-title em {
  color: var(--accent-deep);
  font-weight: 400;
}

.writing-preview .journal-preview-description {
  max-width: 540px;
  line-height: 1.8;
}

.writing-preview .journal-preview-categories {
  display: flex;
  flex-wrap: wrap;

  gap: 10px 18px;

  margin: 22px 0 28px;

  font-family: var(--mono);
  font-size: 11px;

  color: #65756c;
}


/* =========================================
   TABLET RESPONSIVENESS
   ========================================= */

@media (max-width: 950px) {

  .personal-about {
    padding: 35px;
  }

  .personal-about .about-personal-grid {
    gap: 30px;
  }

  .personal-about .about-portrait {
    max-width: 290px;
    padding: 8px;
  }

  .personal-about .about-title {
    font-size: 46px;
  }

}


/* =========================================
   MOBILE RESPONSIVENESS
   ========================================= */

@media (max-width: 700px) {

  .personal-about {
    padding: 28px 24px;
    margin: 15px 0 20px;
  }

  .personal-about .about-personal-grid {
    grid-template-columns: 1fr;
    gap: 28px;
  }

  .personal-about .about-title {
    font-size: 43px;
    margin-bottom: 23px;
  }

  .personal-about .about-body {
    font-size: 16px;
    line-height: 1.75;
  }

  .personal-about .about-portrait {
    max-width: 260px;
    margin: 0 auto;
  }

  .personal-about .portrait-caption {
    font-size: 14px;
    margin-top: 14px;
  }

  .personal-about .about-interests {
    align-items: flex-start;
    flex-direction: column;

    gap: 13px;

    margin-top: 26px;
    padding-top: 20px;
  }

  .personal-about .about-interest-tags {
    gap: 7px;
  }

  .personal-about .about-interest-tags span {
    font-size: 11px;
    padding: 6px 9px;
  }

  .writing-preview .journal-preview-title {
    font-size: 44px;
  }

  .writing-preview .journal-preview-categories {
    font-size: 10px;
    gap: 8px 14px;
  }

}
   
/* Full-width About Me section */

html {
  overflow-x: clip;
}

.personal-about {
  width: 100vw;
  max-width: none;
  box-sizing: border-box;

  margin-left: calc(50% - 50vw);
  margin-right: calc(50% - 50vw);

  padding: 65px max(6vw, calc((100vw - 1250px) / 2));
}


/* Justify the About Me paragraphs */

.personal-about .about-body p {
  text-align: justify;
  text-justify: inter-word;
  hyphens: auto;
}


/* Mobile responsiveness */

@media (max-width: 700px) {

  .personal-about {
    padding: 35px 25px;
  }

  .personal-about .about-body p {
    text-align: justify;
  }

}

/* =========================================
   ALTERNATING HOMEPAGE SECTIONS
   Hero: light | About: dark | Research: light
   Journal: dark | Footer: light
   ========================================= */

/* The About section above retains its existing dark treatment.
   Research retains the global light paper background. */

/* RESEARCH JOURNAL / 03 — dark, full-bleed background */
.writing-preview {
  --journal-background: #1b3031;
  --journal-text: #c5d0ca;
  --journal-heading: #f4f1e8;
  --journal-accent: #d9b89b;

  background: var(--journal-background);
  color: var(--journal-heading);
  border-top: 0;

  /* Extend only the background across the full viewport. */
  box-shadow: 0 0 0 100vmax var(--journal-background);
  clip-path: inset(0 -100vmax);
}

.writing-preview .eyebrow,
.writing-preview .writing-sample-label {
  color: var(--journal-accent);
}

.writing-preview .journal-preview-title {
  color: var(--journal-heading);
}

.writing-preview .journal-preview-title em {
  color: var(--journal-accent);
}

.writing-preview .journal-preview-title .brand-dot {
  color: var(--journal-accent);
}

.writing-preview .journal-preview-description {
  color: var(--journal-text);
}

.writing-preview .journal-preview-categories {
  color: #b9c9bd;
}

/* Warm contrast button on the dark journal. */
.writing-preview .primary-link {
  color: #1b3031;
  background: var(--journal-accent);
  border-color: var(--journal-accent);
}

.writing-preview .primary-link:hover {
  color: #1b3031;
  background: #efd0b5;
  border-color: #efd0b5;
}

/* Keep the latest-articles panel light and fully readable. */
.writing-preview .writing-sample {
  color: #202c2e;
  background: #edf0e9;
  border-color: #c7d2c6;
}

.writing-preview .writing-sample-label {
  color: #526b5e;
}

.writing-preview .sample-post strong,
.writing-preview .empty-notebook p {
  color: #2b403b;
}

.writing-preview .sample-post:hover strong {
  color: #954832;
}

/* LET'S CONNECT / 04 — return to the light paper palette.
   The layout generates this footer after the homepage content. */
.site-footer {
  background: var(--paper);
  color: var(--ink);
  border-top: 1px solid var(--line);
  box-shadow: none;
  clip-path: none;
}

.site-footer .eyebrow {
  color: var(--accent-deep);
}

.site-footer .footer-upper h2 {
  color: var(--ink);
}

.site-footer .footer-upper h2 em {
  color: var(--accent-deep) !important;
}

.site-footer .footer-upper p {
  color: var(--muted);
}

.site-footer .contact-links a {
  color: var(--ink);
  border-bottom: 1px solid var(--line);
}

.site-footer .contact-links a span {
  color: var(--accent-deep);
}

.site-footer .contact-links a:hover {
  color: var(--accent-deep);
}

.site-footer .footer-lower {
  color: var(--soft);
  border-top: 1px solid var(--line);
}

.site-footer .footer-lower a {
  color: var(--muted);
}

.site-footer .footer-lower a:hover {
  color: var(--accent-deep);
}

.site-footer a:focus-visible {
  outline: 2px solid var(--accent-deep);
  outline-offset: 4px;
}

/* HERO — full-height artwork */
.site-header { position: relative; z-index: 2; }
.hero { position: relative; z-index: 1; padding-top: 30px; }
.hero-copy { min-width: 0; position: relative; z-index: 1; }
.hero-aside.hero-network {
  position: relative;
  display: block;
  align-self: stretch;
  width: 100%;
  min-width: 0;
  min-height: 0;
  max-width: none;
  max-height: none;
  padding: 0;
  margin: 0;
  border: 0;
  border-radius: 0;
  background: transparent;
  box-shadow: none;
  overflow: hidden;
  pointer-events: none;
  -webkit-mask-image: linear-gradient(to right, transparent, black 12%, black 94%, transparent);
  mask-image: linear-gradient(to right, transparent, black 12%, black 94%, transparent);
}
.hero-aside.hero-network::before,
.hero-aside.hero-network::after { display: none; content: none; }
.hero-network img {
  position: absolute;
  inset: 0;
  display: block;
  width: 100%;
  height: 100%;
  max-width: none;
  object-fit: cover;
  object-position: center;
  margin: 0;
  padding: 0;
  border: 0;
}
@media (min-width: 701px) {
  .hero {
    display: grid;
    grid-template-columns: minmax(0, 1.22fr) minmax(0, .78fr);
    align-items: stretch;
    box-sizing: border-box;
    min-height: calc(100vh - 80px);
    min-height: calc(100svh - 80px);
    padding: 30px 0;
  }
  .hero-copy { grid-column: 1; grid-row: 1; align-self: start; }
  .hero-aside.hero-network {
  grid-column: 2;
  grid-row: 1;

  height: auto;

  margin-top: -115px;
  margin-bottom: -30px;
}
}
@media (max-width: 700px) {
  .hero { padding-top: 25px; }
  .hero-aside.hero-network {
    align-self: center;
    width: 100%;
    max-width: 540px;
    aspect-ratio: 4 / 3;
    max-height: 380px;
    margin: 0 auto;
  }
  .hero-network img { object-fit: contain; }
}
   /* Minimal CV link beneath profile photograph */

.personal-about .about-cv {
  display: flex;
  justify-content: center;
  margin-top: 12px;
}

.personal-about .about-cv-link {
  display: inline-flex;
  align-items: center;
  gap: 7px;

  padding-bottom: 3px;

  font-family: var(--sans);
  font-size: 13px;
  font-weight: 500;
  font-style: normal;
  line-height: 1.5;

  color: #d9b89b;
  text-decoration: none;

  border-bottom: 1px solid rgba(217, 184, 155, 0.45);

  transition: color 0.2s ease, border-color 0.2s ease;
}

.personal-about .about-cv-arrow {
  font-size: 13px;
  transition: transform 0.2s ease;
}

.personal-about .about-cv-link:hover {
  color: #f4f1e8;
  border-bottom-color: #f4f1e8;
}

.personal-about .about-cv-link:hover .about-cv-arrow {
  transform: translate(2px, -2px);
}
   /* Swap caption and CV link colours */

.personal-about .portrait-caption {
  color: #d9b89b;
}

.personal-about .about-cv-link {
  color: #c1cebd;
  border-bottom-color: rgba(193, 206, 189, 0.45);
}

.personal-about .about-cv-link:hover {
  color: #f4f1e8;
  border-bottom-color: #f4f1e8;
}

/* =========================================
   HORIZONTALLY SCROLLABLE RESEARCH CARDS
   ========================================= */

html {
  scroll-behavior: smooth;
}

#research {
  scroll-margin-top: 40px;
  min-width: 0;
}


/* Research carousel navigation */

.research-carousel-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 15px;
  margin: 28px 0 12px;
}

.research-carousel-label {
  font-family: var(--mono);
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.08em;
  color: var(--muted);
  text-transform: uppercase;
}

.research-carousel-controls {
  display: flex;
  align-items: center;
  gap: 8px;
}

.research-scroll-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;

  width: 43px;
  height: 43px;

  padding: 0;

  background: transparent;
  border: 1px solid var(--line);

  color: var(--accent-deep);
  cursor: pointer;

  transition:
    background 0.2s ease,
    color 0.2s ease,
    border-color 0.2s ease;
}

.research-scroll-button:hover:not(:disabled) {
  background: var(--deep);
  border-color: var(--deep);
  color: var(--white);
}

.research-scroll-button:disabled {
  opacity: 0.3;
  cursor: default;
}

.research-scroll-button:focus-visible {
  outline: 2px solid var(--accent-deep);
  outline-offset: 3px;
}


/* Horizontal scrolling container */

#research .research-grid {
  display: flex;
  flex-wrap: nowrap;
  align-items: stretch;

  gap: 18px;

  width: 100%;
  max-width: 100%;

  box-sizing: border-box;

  overflow-x: auto;
  overflow-y: hidden;

  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;

  overscroll-behavior-x: contain;

  padding: 6px 4px 20px;
  margin-top: 0;

  scrollbar-width: thin;
  scrollbar-color: #a1b0a4 transparent;
}


/* Individual research cards */

#research .research-grid > .research-card {
  flex: 0 0 39%;
  min-width: 0;

  box-sizing: border-box;

  scroll-snap-align: start;

  display: flex;
  flex-direction: column;

  position: relative;
}

/* Override old responsive grid behaviour */

#research .research-grid > .research-card:last-child {
  grid-column: auto;
}


/* Keep all project links aligned at the bottom */

#research .project-bottom {
  margin-top: auto;
}


/* Horizontal scrollbar */

#research .research-grid::-webkit-scrollbar {
  height: 5px;
}

#research .research-grid::-webkit-scrollbar-track {
  background: transparent;
}

#research .research-grid::-webkit-scrollbar-thumb {
  background: #a1b0a4;
  border-radius: 5px;
}

#research .research-grid::-webkit-scrollbar-thumb:hover {
  background: #718b7e;
}


/* Tablet layout */

@media (max-width: 1000px) {

  #research .research-grid > .research-card {
    flex-basis: 48%;
  }

}


/* Mobile layout */

@media (max-width: 700px) {

  #research {
    scroll-margin-top: 20px;
  }

  #research .research-grid {
    gap: 14px;
    padding-bottom: 16px;
  }

  #research .research-grid > .research-card {
    flex-basis: 86%;
  }

  .research-carousel-toolbar {
    margin-top: 20px;
  }

  .research-carousel-label {
    font-size: 10px;
  }

  .research-scroll-button {
    width: 37px;
    height: 37px;
  }

}


/* Respect reduced-motion preferences */

@media (prefers-reduced-motion: reduce) {

  html,
  #research .research-grid {
    scroll-behavior: auto;
  }

  .research-scroll-button {
    transition: none;
  }

}

/* =========================================
   RESEARCH OUTPUT — PUBLICATIONS & PRESENTATIONS
   ========================================= */

#research .research-output {
  margin-top: clamp(42px, 5vw, 68px);
  padding-top: clamp(28px, 3vw, 42px);
  border-top: 1px solid var(--line);
  scroll-margin-top: 35px;
  min-width: 0;
}

#research .research-output-title {
  font-family: var(--serif);
  font-size: clamp(26px, 3vw, 36px);
  font-weight: 400;
  line-height: 1.12;
  letter-spacing: -0.035em;
  color: var(--ink);
  margin: 0 0 26px;
}

#research .publication-group {
  display: grid;
  grid-template-columns: minmax(150px, 0.7fr) minmax(0, 2.3fr);
  align-items: start;
  gap: clamp(20px, 4vw, 60px);
  padding: 24px 0;
  border-top: 1px solid var(--line);
}

#research .publication-group-title {
  font-family: var(--mono);
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.07em;
  line-height: 1.65;
  text-transform: uppercase;
  color: var(--accent-deep);
  margin: 4px 0 0;
}

#research .publication-list {
  min-width: 0;
}

#research .publication-item {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  align-items: start;
  gap: 12px 20px;
  padding: 0 0 20px;
  margin: 0 0 20px;
  border-bottom: 1px solid var(--line);
}

#research .publication-item:last-child {
  padding-bottom: 0;
  margin-bottom: 0;
  border-bottom: 0;
}

#research .publication-details {
  min-width: 0;
  overflow-wrap: anywhere;
}

#research .publication-title {
  font-family: var(--serif);
  font-size: clamp(21px, 2.1vw, 28px);
  font-weight: 400;
  line-height: 1.3;
  letter-spacing: -0.015em;
  color: var(--ink);
  margin: 0 0 7px;
}

#research .publication-authors {
  font-family: var(--sans);
  font-size: 14px;
  line-height: 1.6;
  color: var(--muted);
  margin: 0 0 6px;
}

#research .publication-authors strong {
  color: var(--ink);
  font-weight: 600;
}

#research .publication-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 4px 10px;
  font-family: var(--sans);
  font-size: 13px;
  line-height: 1.5;
  color: var(--muted);
  margin: 0;
}

#research .publication-meta .publication-venue {
  color: var(--accent-deep);
  font-weight: 700;
}

#research .publication-meta .publication-type {
  color: var(--accent-deep);
  font-weight: 500;
}

#research .publication-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  justify-content: flex-end;
  gap: 8px 14px;
  padding-top: 5px;
}

#research .publication-link {
  font-family: var(--mono);
  font-size: 12px;
  font-weight: 500;
  line-height: 1.5;
  color: var(--accent-deep);
  text-decoration: none;
  padding-bottom: 3px;
  border-bottom: 1px solid var(--line);
  white-space: nowrap;
}

#research .publication-link:hover {
  color: var(--ink);
  border-color: var(--accent-deep);
}

#research .publication-link:focus-visible {
  outline: 2px solid var(--accent-deep);
  outline-offset: 3px;
}

@media (max-width: 700px) {
  #research .research-output {
    margin-top: 36px;
    padding-top: 25px;
    scroll-margin-top: 20px;
  }

  #research .publication-group {
    grid-template-columns: minmax(0, 1fr);
    gap: 14px;
    padding: 20px 0;
  }

  #research .publication-group-title {
    margin: 0;
  }

  #research .publication-item {
    grid-template-columns: minmax(0, 1fr);
    gap: 6px;
  }

  #research .publication-actions {
    justify-content: flex-start;
    padding-top: 6px;
  }
}

</style>

<div class="homepage-content" markdown="0">


<!-- =======================================
     MAIN HERO
     ======================================= -->

<section class="hero" aria-labelledby="hero-title">

  <div class="hero-copy">

    <p class="hero-kicker">

      <span class="pulse"></span>

      PhD researcher · AI safety &amp; reliability

    </p>

    <h1 id="hero-title">

      <span>How do Internal Representations</span>

      <em>translate into Model Behaviour?</em>

    </h1>

    <p class="hero-description">

      I'm interested in uncovering the mechanisms that drive language model behaviour, 
      establishing meaningful connections between internal representations and observable responses, 
      and using these insights to improve model safety.

    </p>

    <div class="hero-actions">

      <a class="primary-link" href="#research">

        Explore my research <span>↗</span>

      </a>

      <a class="quiet-link"
         href="{{ '/writing/' | relative_url }}">

        Read my writing ↗

      </a>


    </div> <!-- end hero-actions -->
  </div> <!-- end hero-copy -->

  <!-- Research illustration: separate right-hand grid column -->
  <aside class="hero-aside hero-network">
    <img
      src="{{ '/assets/images/neural-network.png' | relative_url }}"
      alt="Abstract artwork of interconnected neural pathways"
      loading="eager"
    >
  </aside>

</section>


<!-- =======================================
     ABOUT ME / 01
     Dark background and personal photograph
     ======================================= -->

<section class="personal-about" id="about">

  <span class="about-eyebrow">

    ABOUT ME / 01

  </span>

  <span class="about-rule"></span>


  <div class="about-personal-grid">


    <!-- LEFT: PERSONAL INTRODUCTION -->

    <div class="about-copy">

      <h2 class="about-title">

        A little about <em>me.</em>

      </h2>

      <div class="about-body">

        <p>
          Hello! I'm <strong>Sankeerthana</strong>, a PhD student in Computer Science at
          <strong>Nanyang Technological University (NTU), Singapore.</strong>
        </p>

        <p>
          I'm fascinated by the relationship between what language models internally represent
          and how they actually behave. Why do models sometimes fail to act on information they
          seemingly possess, and how can understanding their internal mechanisms help us build
          safer and more reliable AI systems?
        </p>

        <p>
          My research interests lie primarily in two interconnected areas:
        </p>

        <ul>
          <li>
            <strong>AI Safety, Mechanistic Interpretability &amp; Trustworthy AI:</strong>
            Understanding the mechanisms that drive model behaviour, with a particular interest
            in <strong>model introspection</strong>, <strong>representation–behaviour relationships</strong>,
            and <strong>causal interventions</strong> for improving the safety and reliability of AI systems.
          </li>
          <li>
            <strong>AI in Healthcare:</strong> Exploring <strong>medical language model reliability</strong>,
            <strong>evidence insufficiency</strong>, <strong>hallucination mitigation</strong>,
            and the potential of <strong>AI co-scientist systems</strong> to support scientific
            discovery and healthcare research.
          </li>
        </ul>

        <p>
          What connects these interests is my curiosity about how a deeper understanding of AI
          systems can help us better predict, explain and ultimately influence their behaviour.
          I'm motivated by research that is both scientifically interesting and practically impactful.
          Healthcare is particularly meaningful to me because it offers an opportunity to connect
          fundamental research in AI safety with real-world problems where the decisions made by
          AI systems can have profound consequences.
        </p>

        <p>
          I created this website as a space to share my research, document what I'm learning,
          explore questions that intrigue me, and reflect on my journey as a researcher.
          I'm always excited to learn from others, exchange ideas, and explore new research directions.
        </p>

      </div>

    </div>


    <!-- RIGHT: CIRCULAR PERSONAL PHOTOGRAPH -->

    <figure class="about-portrait">

      <div class="portrait-outer">

        <div class="portrait-inner">

          <div class="portrait-crop">

            <img
              src="/assets/images/profile-portrait.jpg"
               alt="Portrait of Sankeerthana"
               loading="eager"
               >

          </div>

        </div>

      </div>

      <figcaption class="portrait-caption">

  Always curious. Always learning.

  <span class="about-cv">

    <a class="about-cv-link"
       href="{{ '/assets/Sankeerthana_Satini_CV.pdf' | relative_url }}"
       target="_blank"
       rel="noopener noreferrer">

      <svg xmlns="http://www.w3.org/2000/svg"
           width="14"
           height="14"
           viewBox="0 0 24 24"
           fill="none"
           stroke="currentColor"
           stroke-width="1.5"
           stroke-linecap="round"
           stroke-linejoin="round"
           aria-hidden="true">

        <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8Z"/>
        <path d="M14 2v6h6"/>
        <path d="M8 13h8"/>
        <path d="M8 17h8"/>

      </svg>

      <span>View my CV</span>

      <span class="about-cv-arrow">↗</span>

    </a>

  </span>

</figcaption>

    </figure>

  </div>


  <!-- CURRENT RESEARCH INTERESTS -->

  <div class="about-interests">

    <span class="about-interests-label">

      Current interests

    </span>

    <div class="about-interest-tags">

      <span>AI Safety</span>

      <span>Interpretability</span>

      <span>Model Introspection</span>

      <span>Trustworthy LLMs</span>

      <span>AI in Healthcare</span>

    </div>

  </div>

</section>



<!-- =======================================
     RESEARCH / 02
     ======================================= -->

<section class="section research-section"
         id="research">

  <div class="section-heading">

    <div>

      <span class="eyebrow">
        SELECTED RESEARCH / 02
      </span>

      <h2>Research &amp; contributions.</h2>

    </div>

    <p>

      My research focuses on understanding and
      improving the reliability of AI systems,
      from evidence-aware language models to
      safer and more trustworthy model behaviour.

    </p>

  </div>


  <!-- RESEARCH CAROUSEL NAVIGATION -->

  <div class="research-carousel-toolbar">

    <span class="research-carousel-label">

      Explore selected projects

    </span>

    <div class="research-carousel-controls">

      <button
        type="button"
        class="research-scroll-button"
        id="research-scroll-prev"
        aria-label="Previous research project"
        aria-controls="research-carousel"
        disabled>

        <svg xmlns="http://www.w3.org/2000/svg"
             width="19"
             height="19"
             viewBox="0 0 24 24"
             fill="none"
             stroke="currentColor"
             stroke-width="1.5"
             stroke-linecap="round"
             stroke-linejoin="round"
             aria-hidden="true">

          <path d="M19 12H5"/>
          <path d="m12 19-7-7 7-7"/>

        </svg>

      </button>


      <button
        type="button"
        class="research-scroll-button"
        id="research-scroll-next"
        aria-label="Next research project"
        aria-controls="research-carousel">

        <svg xmlns="http://www.w3.org/2000/svg"
             width="19"
             height="19"
             viewBox="0 0 24 24"
             fill="none"
             stroke="currentColor"
             stroke-width="1.5"
             stroke-linecap="round"
             stroke-linejoin="round"
             aria-hidden="true">

          <path d="M5 12h14"/>
          <path d="m12 5 7 7-7 7"/>

        </svg>

      </button>

    </div>

  </div>


  <!-- HORIZONTALLY SCROLLABLE RESEARCH PROJECTS -->

  <div class="research-grid"
       id="research-carousel"
       role="region"
       aria-label="Selected research projects"
       tabindex="0">

    {% for project in site.data.research %}

    <article class="research-card">

      <div class="project-top">

        <span class="project-index">

          {{ project.number }} / {{ project.short_title }}

        </span>

        <span class="project-status">

          {{ project.status }}

        </span>

      </div>


      <div class="project-content">

        <p class="project-category">

          {{ project.category }}

        </p>

        <h3>{{ project.title }}</h3>

        <p>{{ project.summary }}</p>

      </div>


      <div class="project-bottom">

        <div class="tags">

          {% for tag in project.tags %}

            <span>{{ tag }}</span>

          {% endfor %}

        </div>


        <!-- INDIVIDUAL PROJECT PAGE -->

        {% assign project_slug = project.short_title | slugify %}

        {% assign project_path = '/research/' | append: project_slug | append: '/' %}

        <a class="research-card-link"
           href="{{ project_path | relative_url }}"
           aria-label="View {{ project.short_title }} research project">

          <span>View project</span>

          <span class="research-card-arrow"
                aria-hidden="true">↗</span>

        </a>


        <!-- OPTIONAL ADDITIONAL LINKS -->

        {% if project.links %}

        <div class="card-links">

          {% for link in project.links %}

          <a href="{{ link.url }}"
             target="_blank"
             rel="noopener noreferrer">

            {{ link.label }} ↗

          </a>

          {% endfor %}

        </div>

        {% endif %}

      </div>

    </article>

    {% endfor %}

  </div>


  <!-- RESEARCH OUTPUTS — maintained in _data/publications.yml -->
  {% for output_section in site.data.publications.sections %}

    {% assign has_outputs = false %}
    {% for output_group in output_section.groups %}
      {% if output_group.items.size > 0 %}
        {% assign has_outputs = true %}
      {% endif %}
    {% endfor %}

    {% if has_outputs %}
    <section class="research-output"
             id="{{ output_section.id | escape }}"
             aria-labelledby="{{ output_section.id | escape }}-title">

      <h3 class="research-output-title"
          id="{{ output_section.id | escape }}-title">
        {{ output_section.title | escape }}
      </h3>

      {% for output_group in output_section.groups %}
        {% if output_group.items.size > 0 %}
          <section class="publication-group"
                   aria-labelledby="{{ output_section.id | escape }}-group-{{ forloop.index }}">

            <h4 class="publication-group-title"
                id="{{ output_section.id | escape }}-group-{{ forloop.index }}">
              {{ output_group.title | escape }}
            </h4>

            <div class="publication-list">
              {% for item in output_group.items %}
              <article class="publication-item">
                <div class="publication-details">

                  <h5 class="publication-title">{{ item.title | escape }}</h5>

                  {% if item.authors and item.authors.size > 0 %}
                  <p class="publication-authors">
                    {% for author in item.authors %}{% if author == "Sankeerthana Satini" %}<strong>{{ author | escape }}</strong>{% else %}{{ author | escape }}{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}
                  </p>
                  {% endif %}

                  <p class="publication-meta">
                    {% if item.venue %}
                    <strong class="publication-venue">{{ item.venue | escape }}</strong>
                    {% endif %}
                    {% if item.year %}
                    <span>{{ item.year | escape }}</span>
                    {% endif %}
                    {% if item.field %}
                    <span>{{ item.field | escape }}</span>
                    {% endif %}
                    {% if item.type %}
                    <span class="publication-type">{{ item.type | escape }}</span>
                    {% endif %}
                  </p>
                </div>

                {% if item.url or item.project_path %}
                <div class="publication-actions">
                  {% if item.url %}
                  <a class="publication-link"
                     href="{{ item.url | escape }}"
                     target="_blank"
                     rel="noopener noreferrer"
                     aria-label="{{ item.link_label | default: 'Paper' | escape }}: {{ item.title | escape }}">
                    {{ item.link_label | default: 'Paper' | escape }} <span aria-hidden="true">↗</span>
                  </a>
                  {% endif %}
                  {% if item.project_path %}
                  <a class="publication-link"
                     href="{{ item.project_path | relative_url }}"
                     aria-label="View project: {{ item.title | escape }}">
                    View project <span aria-hidden="true">↗</span>
                  </a>
                  {% endif %}
                </div>
                {% endif %}
              </article>
              {% endfor %}
            </div>

          </section>
        {% endif %}
      {% endfor %}

    </section>
    {% endif %}

  {% endfor %}

</section>


<!-- =======================================
     RESEARCH CAROUSEL FUNCTIONALITY
     ======================================= -->

<script>
(function () {

  const carousel = document.getElementById(
    'research-carousel'
  );

  const previous = document.getElementById(
    'research-scroll-prev'
  );

  const next = document.getElementById(
    'research-scroll-next'
  );

  if (!carousel || !previous || !next) return;


  function getScrollDistance() {

    const card = carousel.querySelector(
      '.research-card'
    );

    if (!card) {
      return carousel.clientWidth;
    }

    const styles = window.getComputedStyle(carousel);

    const gap = parseFloat(styles.columnGap) || 18;

    return card.getBoundingClientRect().width + gap;

  }


  function updateButtons() {

    const maxScroll =
      carousel.scrollWidth - carousel.clientWidth;

    previous.disabled =
      carousel.scrollLeft <= 2;

    next.disabled =
      carousel.scrollLeft >= maxScroll - 2;

  }


  function scrollCarousel(direction) {

    const reduceMotion = window.matchMedia(
      '(prefers-reduced-motion: reduce)'
    ).matches;

    carousel.scrollBy({

      left: direction * getScrollDistance(),

      behavior: reduceMotion ? 'auto' : 'smooth'

    });

  }


  previous.addEventListener('click', function () {

    scrollCarousel(-1);

  });


  next.addEventListener('click', function () {

    scrollCarousel(1);

  });


  carousel.addEventListener(
    'scroll',
    updateButtons,
    { passive: true }
  );


  window.addEventListener(
    'resize',
    updateButtons
  );


  if ('ResizeObserver' in window) {

    const observer = new ResizeObserver(updateButtons);

    observer.observe(carousel);

  }


  updateButtons();

})();
</script>

<!-- =======================================
     RESEARCH JOURNAL / 03
     ======================================= -->

<section class="writing-preview" id="journal">

  <div>

    <span class="eyebrow">

      RESEARCH JOURNAL / 03

    </span>

    <h2 class="journal-preview-title">

      My research<br>

      <em>journal<span class="brand-dot">.</span></em>

    </h2>

    <p class="journal-preview-description">

      A consolidated space for my learnings,
      reflections and discoveries as I explore
      how language models work internally,
      what drives their behaviour, and how
      we can make them safer.

    </p>

    <div class="journal-preview-categories">

      <span>Concept Explainers</span>

      <span>Paper Reflections</span>

      <span>Learning to Research</span>

    </div>

    <a class="primary-link"
       href="{{ '/writing/' | relative_url }}">

      Explore my journal <span>↗</span>

    </a>

  </div>


  <!-- Latest articles: automatically updated -->

  <div class="writing-sample">

    <span class="writing-sample-label">

      LATEST ARTICLES

    </span>

    {% if site.posts.size > 0 %}

      {% for post in site.posts limit:2 %}

      <a class="sample-post"
         href="{{ post.url | relative_url }}">

        <span>

          {{ post.date | date: '%d %b %Y' }}

        </span>

        <strong>{{ post.title }}</strong>

        <span>↗</span>

      </a>

      {% endfor %}

    {% else %}

      <div class="empty-notebook">

        <span class="notebook-asterisk">✳</span>

        <p>

          A journey of curiosity,<br>

          discovery and growth.

        </p>

        <small>First articles forthcoming</small>

      </div>

    {% endif %}

  </div>

</section>


<!-- The contact footer is automatically
     generated by _layouts/default.html. -->


</div>
