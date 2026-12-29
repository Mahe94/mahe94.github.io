---
layout: default
title: "Recent Trends in Cryptography"
description: "Recent Trends in Cryptography at FSTTCS 2026, December 19–20 at IIT Delhi: invited lectures, schedule, and registration."
permalink: /workshops/FSTTCS-2026/
hide_header: true
flush_top: true
---

<style>
/* =========================================================
   Recent Trends in Cryptography — Workshop Page
   Styles are scoped to .rtc-workshop to avoid interfering
   with the rest of the Jekyll website.
   ========================================================= */

.rtc-workshop {
  --rtc-text: #172033;
  --rtc-title-green: #b6d99c;
  --rtc-muted: #687386;
  --rtc-accent: #173f68;
  --rtc-accent-light: #eaf1f7;
  --rtc-bg: #ffffff;
  --rtc-soft-bg: #f7f8fa;
  --rtc-border: #e3e7ec;
  --rtc-page-padding: max(1.5rem, calc((100vw - 1400px) / 2));

  color: var(--rtc-text);
  font-size: 17px;
  line-height: 1.65;
}

/* Remove theme's default page title if it displays one */
.rtc-workshop .rtc-hidden {
  display: none;
}

.rtc-page-layout {
  --rtc-menu-width: 190px;
  position: relative;
  display: grid;
  grid-template-columns: var(--rtc-menu-width) minmax(0, 1fr) var(--rtc-menu-width);
  gap: 3rem;
  margin: 0 calc(50% - 50vw);
  padding-inline: var(--rtc-page-padding);
}

.rtc-main {
  grid-column: 2;
  grid-row: 1;
  width: 100%;
  margin: 0 auto;
  min-width: 0;
  text-align: center;
}

.rtc-section {
  scroll-margin-top: 1.5rem;
}

.rtc-sidebar {
  grid-column: 3;
  grid-row: 1;
  justify-self: start;
  align-self: start;
  display: block;
  width: var(--rtc-menu-width);
  margin-top: 4.5rem;
  margin-left: 0;
  padding-right: 0;
  position: sticky;
  top: 1.5rem;
  z-index: 2;
}

.rtc-sidebar-inner {
  border-left: 1px solid var(--rtc-border);
  padding-left: 1rem;
}

.rtc-sidebar-nav {
  display: flex;
  flex-direction: column;
  gap: 0.55rem;
}

.rtc-sidebar-nav a {
  color: var(--rtc-muted);
  font-size: 0.95rem;
  line-height: 1.4;
  text-decoration: none !important;
}

.rtc-sidebar-nav a:hover,
.rtc-sidebar-nav a:focus-visible {
  color: var(--rtc-accent);
  text-decoration: none !important;
}

.rtc-sidebar-nav a:focus-visible {
  outline: 2px solid var(--rtc-accent);
  outline-offset: 4px;
}

/* ---------- Hero ---------- */

.rtc-hero {
  position: relative;
  overflow: hidden;
  padding: 1.6rem var(--rtc-page-padding) 2rem;
  margin: 0 calc(50% - 50vw);
  text-align: center;
  background: #171c1b;
  color: #f5f6f2;
  letter-spacing: 0;
  isolation: isolate;
}

.rtc-hero::before {
  position: absolute;
  inset: 0;
  z-index: -1;
  content: "";
  background: url("{{ '/assets/img/FSTTCS-2026/fsttcs-2026-lattice.jpg' | relative_url }}") center / cover no-repeat;
  opacity: 0.55;
  pointer-events: none;
}

.rtc-hero-inner {
  position: relative;
  max-width: 1400px;
  margin: 0 auto;
}

.rtc-hero-context {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 0.5rem 1.25rem;
  margin-bottom: 1.6rem;
  color: #d0d7d2;
  font-size: 0.875rem;
  line-height: 1.5;
}

.rtc-hero .rtc-hero-conference {
  padding-left: 0.85rem;
  border-left: 3px solid #b6d99c;
  color: #f5f6f2;
  font-size: 1rem;
  font-weight: 700;
  text-decoration: none;
}

.rtc-hero .rtc-hero-conference:hover {
  color: #b6d99c;
  text-decoration: underline;
  text-underline-offset: 0.25em;
}

.rtc-hero .rtc-hero-conference:focus-visible {
  outline: 2px solid #b6d99c;
  outline-offset: 5px;
}

.rtc-hero h1 {
  margin: 0;
  color: #f5f6f2;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 4.68rem;
  font-weight: 400;
  line-height: 1.1;
  letter-spacing: 0;
}

.rtc-hero-title-lead {
  display: block;
  margin-bottom: 0.35rem;
  font-size: 3rem;
}

.rtc-hero-title-subject {
  display: block;
  color: var(--rtc-title-green);
}

.rtc-hero .rtc-hero-description {
  max-width: 470px;
  margin: 1.5rem 0 0;
  color: #d0d7d2;
  font-size: 1.0625rem;
  line-height: 1.65;
}

.rtc-hero-meta {
  display: flex;
  gap: 2.5rem;
  flex-wrap: wrap;
  width: fit-content;
  max-width: 100%;
  margin: 1.5rem auto 0;
  padding-top: 1rem;
  border-top: 1px solid #626f65;
}

.rtc-hero .rtc-meta-item {
  min-width: 0;
}

.rtc-hero .rtc-meta-label {
  display: block;
  margin-bottom: 0.4rem;
  color: #c0c9c2;
  font-size: 0.8125rem;
  font-weight: 600;
}

.rtc-hero .rtc-meta-value {
  display: block;
  color: #f5f6f2;
  font-size: 1.25rem;
  font-weight: 600;
  line-height: 1.4;
}


/* ---------- General sections ---------- */

.rtc-group-photo {
  max-width: 900px;
  margin: 2.5rem auto 0;
}

.rtc-group-photo img {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 8px;
}

.rtc-section {
  max-width: none;
  margin: 0;
  padding: 3.15rem 0;
}

.rtc-section-header {
  max-width: 750px;
  margin: 0 auto 2.4rem;
}

.rtc-section h2 {
  margin: 0 0 1rem;
  color: var(--rtc-text);
  font-size: clamp(1.8rem, 3vw, 2.5rem);
  font-weight: 650;
  letter-spacing: -0.02em;
}

.rtc-section-intro {
  color: var(--rtc-muted);
  font-size: 1.05rem;
}

.rtc-main .rtc-section > .rtc-form-link,
.rtc-main .rtc-registration .rtc-form-link {
  margin: 0.5rem 0 1rem;
  text-align: center;
}

.rtc-form-link a {
  display: inline-block;
  padding: 0.65rem 1.25rem;
  border: 2px solid var(--rtc-accent);
  border-radius: 0.75rem;
  color: var(--rtc-accent) !important;
  font-weight: 700;
  text-decoration: none !important;
}

.rtc-form-link a:hover,
.rtc-form-link a:focus-visible {
  background: var(--rtc-accent-light);
}

.rtc-form-link a:focus-visible {
  outline: 2px solid var(--rtc-accent);
  outline-offset: 3px;
}

.rtc-main .rtc-section > p,
.rtc-registration p,
.rtc-abstract-content p,
.rtc-venue-details p,
.rtc-venue-details li {
  text-align: justify;
}


/* ---------- Placeholder ---------- */

.rtc-placeholder {
  color: var(--rtc-muted);
  font-style: italic;
}

.rtc-placeholder-box {
  padding: 1.5rem;
  border: 1px dashed #b9c2cc;
  border-radius: 8px;
  background: var(--rtc-soft-bg);
  color: var(--rtc-muted);
}


/* ---------- Information cards ---------- */

.rtc-info-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.2rem;
}

.rtc-info-card {
  padding: 1.6rem;
  border: 1px solid var(--rtc-border);
  border-radius: 8px;
  background: var(--rtc-bg);
}

.rtc-info-label {
  margin-bottom: 0.4rem;
  color: var(--rtc-accent);
  font-size: 0.77rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.rtc-info-value {
  font-size: 1.02rem;
}


/* ---------- Speakers ---------- */

.rtc-speaker-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 1.4rem;
  justify-content: center;
}

.rtc-speaker {
  display: block;
  box-sizing: border-box;
  flex: 0 0 calc((100% - 2 * 1.4rem) / 3);
  min-height: 190px;
  padding: 1.6rem;
  border: 1px solid var(--rtc-border);
  border-radius: 8px;
  background: white;
  color: inherit;
  text-decoration: none !important;
  transition: border-color 0.2s ease, box-shadow 0.2s ease, transform 0.2s ease;
}

.rtc-speaker:hover,
.rtc-organiser:hover {
  border-color: rgba(23, 63, 104, 0.45);
  box-shadow: 0 14px 30px rgba(23, 63, 104, 0.12);
  color: inherit;
  text-decoration: none !important;
  transform: translateY(-2px);
}

.rtc-speaker-photo,
.rtc-organiser-photo {
  display: flex;
  align-items: center;
  justify-content: center;
  aspect-ratio: 1 / 1;
  margin-bottom: 1.2rem;
  border: 1px dashed #b9c2cc;
  border-radius: 8px;
  background: var(--rtc-soft-bg);
  color: var(--rtc-muted);
  font-size: 0.82rem;
  font-style: italic;
  text-align: center;
}

.rtc-speaker-photo img,
.rtc-organiser-photo img {
  width: 100%;
  height: 100%;
  border-radius: 8px;
  object-fit: cover;
}

.rtc-speaker h3 {
  margin: 0 0 0.35rem;
  color: var(--rtc-text);
  font-size: 1.2rem;
}

.rtc-speaker-affiliation {
  color: var(--rtc-muted);
  font-size: 0.93rem;
}


/* ---------- Programme ---------- */

.rtc-programme {
  border-top: 1px solid var(--rtc-border);
}

.rtc-programme-day {
  padding: 1.6rem 0 0.6rem calc(130px + 1.5rem);
  border-bottom: 1px solid var(--rtc-border);
  color: #75945f;
  font-size: 1.875rem;
  font-weight: 700;
}

.rtc-programme-row {
  display: grid;
  grid-template-columns: 130px 1fr;
  gap: 1.5rem;
  padding: 1.25rem 0;
  border-bottom: 1px solid var(--rtc-border);
}

.rtc-programme-break {
  background: #e7ebef;
}

.rtc-programme-break .rtc-programme-title {
  color: var(--rtc-muted);
}

.rtc-programme-time {
  color: var(--rtc-accent);
  font-weight: 650;
}

.rtc-programme-title {
  font-weight: 600;
}

.rtc-abstract {
  margin-top: 0.8rem;
}

.rtc-abstract summary {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  color: var(--rtc-accent);
  cursor: pointer;
  font-size: 0.92rem;
  font-weight: 650;
  list-style: none;
}

.rtc-abstract summary::-webkit-details-marker {
  display: none;
}

.rtc-abstract summary::before {
  display: inline-block;
  width: 0;
  height: 0;
  border-top: 0.32rem solid transparent;
  border-bottom: 0.32rem solid transparent;
  border-left: 0.48rem solid var(--rtc-accent);
  content: "";
  transition: transform 0.2s ease;
}

.rtc-abstract[open] summary::before {
  transform: rotate(90deg);
}

.rtc-abstract-content {
  margin-top: 0.65rem;
  padding: 0.85rem 1rem;
  border-left: 3px solid var(--rtc-accent);
  background: var(--rtc-soft-bg);
  color: var(--rtc-muted);
}

.rtc-abstract-content p {
  margin: 0;
}


/* ---------- Organisers ---------- */

.rtc-organiser-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 280px));
  gap: 1.5rem;
  justify-content: center;
}

.rtc-organiser {
  display: block;
  padding: 2rem;
  border: 1px solid transparent;
  border-radius: 8px;
  background: var(--rtc-soft-bg);
  color: inherit;
  text-align: center;
  text-decoration: none !important;
  transition: border-color 0.2s ease, box-shadow 0.2s ease, transform 0.2s ease;
}

.rtc-organiser h3 {
  margin: 0 0 0.3rem;
  color: var(--rtc-text);
  font-size: 1.35rem;
}

.rtc-organiser h3.rtc-organiser-name-long {
  font-size: 1.1rem;
}

.rtc-organiser-role {
  margin-bottom: 0.8rem;
  color: var(--rtc-accent);
  font-size: 0.88rem;
  font-weight: 650;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.rtc-organiser-affiliation {
  color: var(--rtc-muted);
}


/* ---------- Registration ---------- */

.rtc-registration {
  padding: 0;
}

.rtc-registration h3 {
  margin-top: 2.25rem;
}

.rtc-button {
  display: inline-block;
  margin-top: 1.2rem;
  padding: 0.8rem 1.4rem;
  border-radius: 5px;
  background: var(--rtc-accent);
  color: white !important;
  font-weight: 600;
  text-decoration: none !important;
}

.rtc-button:hover {
  opacity: 0.9;
}


/* ---------- Venue ---------- */

.rtc-venue-grid {
  display: grid;
  gap: 1.5rem;
}

.rtc-venue-details {
  padding: 1.5rem;
  border: 1px solid var(--rtc-border);
  border-radius: 8px;
  background: var(--rtc-bg);
}

.rtc-venue-details h3 {
  margin: 0 0 0.45rem;
  color: var(--rtc-text);
  font-size: 1.15rem;
  font-weight: 700;
}

.rtc-venue-details p {
  margin-bottom: 1.2rem;
}

.rtc-venue-details ul {
  margin: 0 0 1.2rem;
  padding-left: 0;
  list-style-position: inside;
}

.rtc-map {
  min-height: 420px;
  overflow: hidden;
  border: 1px solid var(--rtc-border);
  border-radius: 8px;
  background: var(--rtc-soft-bg);
}

.rtc-map iframe {
  display: block;
  width: 100%;
  height: 100%;
  min-height: 420px;
  border: 0;
}


/* ---------- Sponsors ---------- */

.rtc-sponsor-grid {
  display: grid;
  grid-template-columns: minmax(0, 260px);
  gap: 1.2rem;
  justify-content: center;
}

.rtc-sponsor {
  display: flex;
  align-items: center;
  flex-direction: column;
  justify-content: center;
  gap: 1rem;
  min-height: 104px;
  padding: 1.4rem;
  border: 1px solid var(--rtc-border);
  border-radius: 8px;
  background: white;
  color: inherit;
  text-decoration: none !important;
  transition: border-color 0.2s ease, box-shadow 0.2s ease, transform 0.2s ease;
}

.rtc-sponsor:hover {
  border-color: rgba(23, 63, 104, 0.45);
  box-shadow: 0 14px 30px rgba(23, 63, 104, 0.12);
  color: inherit;
  text-decoration: none !important;
  transform: translateY(-2px);
}

.rtc-sponsor-logo {
  display: grid;
  place-items: center;
  flex: 0 0 72px;
  width: 72px;
  height: 72px;
  border: 1px solid var(--rtc-border);
  border-radius: 8px;
  background: #ffffff;
}

.rtc-sponsor-logo img {
  display: block;
  max-width: 58px;
  max-height: 58px;
  object-fit: contain;
}

.rtc-sponsor-name {
  color: var(--rtc-text);
  font-size: 1.15rem;
  font-weight: 700;
  line-height: 1.3;
}


/* ---------- Footer ---------- */

.rtc-footer {
  max-width: 1050px;
  margin: 0 auto;
  padding: 2rem 1.5rem 4rem;
  border-top: 1px solid var(--rtc-border);
  color: var(--rtc-muted);
  font-size: 0.9rem;
}


/* ---------- Mobile ---------- */

@media (max-width: 1259.98px) {
  .rtc-page-layout {
    grid-template-columns: minmax(0, 1fr);
  }

  .rtc-main {
    grid-column: 1;
  }

  .rtc-sidebar {
    display: none;
  }
}

@media (max-width: 800px) {
  .rtc-info-grid {
    grid-template-columns: 1fr 1fr;
  }

  .rtc-speaker {
    flex-basis: calc((100% - 1.4rem) / 2);
  }

  .rtc-organiser-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 550px) {
  .rtc-workshop {
    --rtc-page-padding: 1.1rem;
  }

  .rtc-hero {
    padding: 1.4rem var(--rtc-page-padding) 1.7rem;
  }

  .rtc-hero::before {
    background-position: 65% center;
    opacity: 0.22;
  }

  .rtc-hero-context {
    align-items: flex-start;
    flex-direction: column;
    gap: 0.5rem;
    margin-bottom: 1.4rem;
  }

  .rtc-hero h1 {
    font-size: 2.6rem;
  }

  .rtc-hero-title-lead {
    font-size: 2rem;
    margin-bottom: 0.5rem;
  }

  .rtc-hero .rtc-hero-description {
    font-size: 1rem;
    max-width: 320px;
  }

  .rtc-hero-meta {
    width: 100%;
    margin-top: 1.25rem;
    gap: 0.85rem;
    flex-direction: column;
  }

  .rtc-hero .rtc-meta-value {
    font-size: 1.125rem;
  }

  .rtc-section {
    padding: 2.24rem 0;
  }

  .rtc-info-grid {
    grid-template-columns: 1fr;
  }

  .rtc-speaker {
    flex-basis: 100%;
  }

  .rtc-programme-row {
    grid-template-columns: 1fr;
    gap: 0.25rem;
  }

  .rtc-programme-day {
    padding-left: 0;
  }

  .rtc-map,
  .rtc-map iframe {
    min-height: 320px;
  }
}
</style>


<div class="rtc-workshop">

  <!-- =====================================================
       HERO
       ===================================================== -->

  <section class="rtc-hero" aria-labelledby="rtc-workshop-title">
    <div class="rtc-hero-inner">

      <div class="rtc-hero-context">
        <a class="rtc-hero-conference" href="https://www.fsttcs.org.in/2026/">FSTTCS 2026</a>
        Post-conference workshop
      </div>

      <h1 id="rtc-workshop-title"><span class="rtc-hero-title-subject">Recent Trends in Cryptography</span></h1>

      <!-- <p class="rtc-hero-description">Two days of ideas, techniques, and conversations shaping modern cryptography.</p> -->

      <div class="rtc-hero-meta">
        <div class="rtc-meta-item">
          <span class="rtc-meta-label">Date</span>
          <span class="rtc-meta-value"><time datetime="2026-12-19">December 19</time>&ndash;<time datetime="2026-12-20">20, 2026</time></span>
        </div>
        <div class="rtc-meta-item">
          <span class="rtc-meta-label">Venue</span>
          <span class="rtc-meta-value">SIT 001, School of Information Technology, IIT Delhi</span>
        </div>
      </div>

    </div>
  </section>

  <div class="rtc-page-layout">
    <main class="rtc-main">

  <!-- =====================================================
       OVERVIEW
       ===================================================== -->

  <section class="rtc-section" id="about-the-workshop">

    <div class="rtc-section-header">

      <h2>About the Workshop</h2>

    </div>

    <p>
      The workshop aims to bring together graduate students, postdoctoral researchers, early-career academics, senior researchers, and experts from across the cryptography community to discuss some of the most significant recent developments. The program will feature a combination of introductory and advanced lectures delivered by leading researchers, focusing on influential ideas, techniques, and results that have shaped the field, including work appearing in leading international conferences in cryptography and theoretical computer science over the past few years.
    </p>

    <figure class="rtc-group-photo">
      <img src="{{ '/assets/img/FSTTCS-2026/FSTTCS-2026-group.jpg' | relative_url }}" alt="Workshop participants gathered for a group photo at IIT Delhi" loading="lazy">
    </figure>

  </section>


  <!-- =====================================================
       EVENT INFORMATION
       ===================================================== -->

  <!-- <section class="rtc-section">

    <div class="rtc-section-header">

      <h2>At a Glance</h2>

    </div>

    <div class="rtc-info-grid">

      <div class="rtc-info-card">
        <div class="rtc-info-label">Date</div>
        <div class="rtc-info-value rtc-placeholder">
          December 19-20, 2026
        </div>
      </div>

      <div class="rtc-info-card">
        <div class="rtc-info-label">Venue</div>
        <div class="rtc-info-value rtc-placeholder">
          SIT 001, School of Information Technology, IIT Delhi
        </div>
      </div>

      <div class="rtc-info-card">
        <div class="rtc-info-label">Time</div>
        <div class="rtc-info-value rtc-placeholder">
          [START TIME – END TIME]
        </div>
      </div>

    </div>

  </section> -->


  <!-- =====================================================
       THEMES
       ===================================================== -->

  <!-- <section class="rtc-section">

    <div class="rtc-section-header">

      <h2>Topics</h2>

      <p class="rtc-section-intro rtc-placeholder">
        [PLACEHOLDER: Short introduction to the themes covered by the
        workshop.]
      </p>

    </div>

    <div class="rtc-placeholder-box">
      [PLACEHOLDER: List the main cryptographic themes/topics here.]
    </div>

  </section> -->


<!-- =====================================================
       SPEAKERS
       Mahesh and Venkata are organisers as well as speakers.
       Replace/add cards once the speaker list is finalized.
       ===================================================== -->

  <section class="rtc-section" id="speakers">

    <div class="rtc-section-header">

      <h2>Invited Speakers</h2>

      <!-- <p class="rtc-section-intro rtc-placeholder">
        [PLACEHOLDER: Introductory sentence about the invited speakers.]
      </p> -->

    </div>

    <div class="rtc-speaker-grid">

      <a class="rtc-speaker" href="https://pratyay.net">
        <div class="rtc-speaker-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/pratyay.png' | relative_url }}" alt="Pratyay Mukherjee">
        </div>
        <h3>Pratyay Mukherjee</h3>
        <div class="rtc-speaker-affiliation">
          Hashgraph
        </div>
      </a>

      <a class="rtc-speaker" href="https://www.cse.iitb.ac.in/~ckamath/">
        <div class="rtc-speaker-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/chethan.jpg' | relative_url }}" alt="Chethan Kamath">
        </div>
        <h3>Chethan Kamath</h3>
        <div class="rtc-speaker-affiliation">
          Indian Institute of Technology Bombay
        </div>
      </a>

      <a class="rtc-speaker" href="https://sruthisekar.in">
        <div class="rtc-speaker-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/sruthi-cropped.png' | relative_url }}" alt="Sruthi Sekar">
        </div>
        <h3>Sruthi Sekar</h3>
        <div class="rtc-speaker-affiliation">
          Indian Institute of Technology Bombay
        </div>
      </a>

      <a class="rtc-speaker" href="https://varunnkv.github.io">
        <div class="rtc-speaker-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/varun-cropped.png' | relative_url }}" alt="Varun Narayanan">
        </div>
        <h3>Varun Narayanan</h3>
        <div class="rtc-speaker-affiliation">
          Chennai Mathematical Institute
        </div>
      </a>

      <a class="rtc-speaker" href="https://yadav-anshu.github.io">
        <div class="rtc-speaker-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/anshu-cropped.png' | relative_url }}" alt="Anshu Yadav">
        </div>
        <h3>Anshu Yadav</h3>
        <div class="rtc-speaker-affiliation">
          Indian Institute of Technology Kanpur
        </div>
      </a>

      <a class="rtc-speaker" href="https://kabirtomer.github.io">
        <div class="rtc-speaker-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/kabir.jpeg' | relative_url }}" alt="Kabir Tomer">
        </div>
        <h3>Kabir Tomer</h3>
        <div class="rtc-speaker-affiliation">
          University of Illinois Urbana-Champaign
        </div>
      </a>

      <a class="rtc-speaker" href="https://www.tcgcrest.org/people/mridul-nandi/">
        <div class="rtc-speaker-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/mridul-cropped.png' | relative_url }}" alt="Mridul Nandi">
        </div>
        <h3>Mridul Nandi</h3>
        <div class="rtc-speaker-affiliation">Indian Statistical Institute, Kolkata</div>
      </a>

      <a class="rtc-speaker" href="https://www.tcs.tifr.res.in/~ramprasad/">
        <div class="rtc-speaker-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/ramprasad-cropped.png' | relative_url }}" alt="Ramprasad Saptharishi">
        </div>
        <h3>Ramprasad Saptharishi</h3>
        <div class="rtc-speaker-affiliation">Tata Institute of Fundamental Research, Mumbai</div>
      </a>

    </div>

  </section>


  <!-- =====================================================
       PROGRAMME
       ===================================================== -->

  <section class="rtc-section" id="schedule">

    <div class="rtc-section-header">
      <h2>Schedule</h2>
    </div>

    <div class="rtc-programme">

      <div class="rtc-programme-day">
        Day 1: December 19, 2026
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          09:00&ndash;09:15
        </div>
        <div>
          <div class="rtc-programme-title">Opening Remarks</div>
          <a href="{{ '/assets/pdf/slides/workshops/FSTTCS-2026/FSTTCS-2026-Workshop-Opening-Presentation.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">Opening slides (PDF)</a>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          09:15&ndash;09:30
        </div>
        <div>
          <div class="rtc-programme-title">Sponsor Introduction: IITB Trust Lab</div>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          09:30&ndash;10:30
        </div>
        <div>
          <div class="rtc-programme-title">Timed Cryptography: Attacks and Separations</div>
          <div>
            Chethan Kamath
          </div>
          <a href="https://drive.google.com/file/d/1zM4no_w9azRYd4-PWR6RPHd3UO2ewJ-k/view?usp=sharing" target="_blank" rel="noopener noreferrer">Slides (PDF)</a>
          <details class="rtc-abstract rtc-bio">
            <summary>Bio</summary>
            <div class="rtc-abstract-content">
              <p>Chethan Kamath is an Assistant Professor in the Department of Computer Science and Engineering at IIT Bombay, where he is a member of the Theory Group and IITB Trust Lab. His primary research area is cryptography, particularly its foundations, with broader interests in theoretical computer science.</p>
            </div>
          </details>
        </div>
      </div>

      <div class="rtc-programme-row rtc-programme-break">
        <div class="rtc-programme-time">
          10:30&ndash;11:00
        </div>
        <div>
          <div class="rtc-programme-title">Tea</div>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          11:00&ndash;12:00
        </div>
        <div>
          <div class="rtc-programme-title">Collaborative zkSNARKs: How to Outsource Expensive Proof Computation?</div>
          <div>
            Sruthi Sekar
          </div>
          <a href="https://drive.google.com/file/d/1A7W2raSKOKj6TkGohXdg98NLHTBckRb4/view?usp=drive_link" target="_blank" rel="noopener noreferrer">Slides (PDF)</a>
          <details class="rtc-abstract rtc-bio">
            <summary>Bio</summary>
            <div class="rtc-abstract-content">
              <p>Sruthi Sekar is an Assistant Professor in the Department of Computer Science and Engineering at IIT Bombay and a Principal Investigator at IITB Trust Lab. Her research interests are in cryptography and theoretical computer science. Before joining IIT Bombay, she was a postdoctoral researcher at UC Berkeley, hosted by Sanjam Garg. She completed her PhD at the Indian Institute of Science, advised by Bhavana Kanukurthi and Manjunath Krishnapur.</p>
            </div>
          </details>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          12:00&ndash;13:00
        </div>
        <div>
          <div class="rtc-programme-title">FracPlonk: Plonkish Proofs without Fiat-Shamir from Partial Fractions</div>
          <div>
            Pratyay Mukherjee
          </div>
          <a href="https://drive.google.com/file/d/1-mYXU7dhGjjVEZjVgdEUvf6CwQij54RL/view?usp=drive_link" target="_blank" rel="noopener noreferrer">Slides</a>
          <details class="rtc-abstract rtc-bio">
            <summary>Bio</summary>
            <div class="rtc-abstract-content">
              <p>Pratyay Mukherjee is a Principal Researcher at Hashgraph, a Visiting Scientist and Guest Faculty member at ISI Kolkata, and the Founder and Director of AlgoBengal Research Labs. His research encompasses cryptography and security, with recent work focusing on applications of cryptography in payments and blockchain.</p>
            </div>
          </details>
        </div>
      </div>

      <div class="rtc-programme-row rtc-programme-break">
        <div class="rtc-programme-time">
          13:00&ndash;14:20
        </div>
        <div>
          <div class="rtc-programme-title">Lunch</div>
        </div>
      </div>

      <div class="rtc-programme-row rtc-programme-break">
        <div class="rtc-programme-time">
          14:20&ndash;14:30
        </div>
        <div>
          <div class="rtc-programme-title">Group Photo</div>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          14:30&ndash;15:30
        </div>
        <div>
          <div class="rtc-programme-title">Applications of Polynomial Preprocessing in Cryptography</div>
          <div>
            Varun Narayanan
          </div>
          <a href="https://drive.google.com/file/d/1tSOmv4V8XrDzpLvKxVCu_n_CraX3P93Z/view?usp=drive_link" target="_blank" rel="noopener noreferrer">Slides</a>
          <details class="rtc-abstract rtc-bio">
            <summary>Bio</summary>
            <div class="rtc-abstract-content">
              <p>Varun Narayanan is an Assistant Professor at Chennai Mathematical Institute. His research interests include secure multiparty computation, cryptography, and information theory. Previously, he held postdoctoral positions at the Indian Institute of Science, hosted by Chaya Ganesh; UCLA, hosted by Rafail Ostrovsky; and Technion, hosted by Yuval Ishai and Eyal Kushilevitz. He completed his PhD under the guidance of Vinod Prabhakaran at the Tata Institute of Fundamental Research.</p>
            </div>
          </details>
        </div>
      </div>

      <div class="rtc-programme-row rtc-programme-break">
        <div class="rtc-programme-time">
          15:30&ndash;16:00
        </div>
        <div>
          <div class="rtc-programme-title">Tea</div>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          16:00&ndash;16:45
        </div>
        <div>
          <div class="rtc-programme-title">Improved Reduction in Cascade Construction</div>
          <div>Mridul Nandi</div>
          <details class="rtc-abstract rtc-bio">
            <summary>Bio</summary>
            <div class="rtc-abstract-content">
              <p>Mridul Nandi is a Professor in the Applied Statistics Unit at the Indian Statistical Institute, Kolkata, and an Honorary Adjunct Professor at TCG CREST. His research focuses on symmetric cryptography, cryptographic algorithms, and security analysis. He earned his B.Stat, M.Stat, and PhD from the Indian Statistical Institute. His earlier appointments include a postdoctoral fellowship at the University of Waterloo and research positions at CINVESTAV, NIST, and George Washington University.</p>
            </div>
          </details>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">16:45&ndash;18:00</div>
        <div>
          <div class="rtc-programme-title">Panel Discussion</div>
        </div>
      </div>

      <div class="rtc-programme-day">
        Day 2: December 20, 2026
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          09:00&ndash;10:30
        </div>
        <div>
          <div class="rtc-programme-title">LWE assumption - New Variants and Applications</div>
          <div>
            Anshu Yadav
          </div>
          <a href="https://docs.google.com/presentation/d/1-MkVILBeN23RZjJNgj9J8NFk8-7Cw_kU/edit?usp=drive_link&amp;ouid=113006682527466754628&amp;rtpof=true&amp;sd=true" target="_blank" rel="noopener noreferrer">Slides</a>
          <details class="rtc-abstract rtc-bio">
            <summary>Bio</summary>
            <div class="rtc-abstract-content">
              <p>Anshu Yadav is an Assistant Professor in the Computer Science and Engineering Department at IIT Kanpur. Her research interests are in theoretical cryptography, especially constructions of advanced cryptographic primitives under various assumptions. Before joining IIT Kanpur, she was a postdoctoral researcher in Krzysztof Pietrzak's group at the Institute of Science and Technology Austria. She completed her PhD at IIT Madras.</p>
            </div>
          </details>
        </div>
      </div>

      <div class="rtc-programme-row rtc-programme-break">
        <div class="rtc-programme-time">
          10:30&ndash;11:00
        </div>
        <div>
          <div class="rtc-programme-title">Tea</div>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          11:00&ndash;12:30
        </div>
        <div>
          <div class="rtc-programme-title">Laying the Foundations of Quantum Cryptography</div>
          <div>
            Kabir Tomer
          </div>
          <a href="https://docs.google.com/presentation/d/1kUVQ4YcD04zFGt_4uoUShLOaCzt3DjZ5/edit?usp=drive_link&amp;ouid=113006682527466754628&amp;rtpof=true&amp;sd=true" target="_blank" rel="noopener noreferrer">Slides</a>
          <details class="rtc-abstract rtc-bio">
            <summary>Bio</summary>
            <div class="rtc-abstract-content">
              <p>Kabir Tomer is a fifth-year PhD student at UIUC, advised by Dakshita Khurana. He is broadly interested in theoretical computer science, with research focusing on questions at the intersection of quantum computing and cryptography. Previously, he was an undergraduate at IIT Delhi advised by Venkata Koppula.</p>
            </div>
          </details>
        </div>
      </div>

      <div class="rtc-programme-row rtc-programme-break">
        <div class="rtc-programme-time">
          12:30&ndash;14:00
        </div>
        <div>
          <div class="rtc-programme-title">Lunch</div>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          14:00&ndash;14:45
        </div>
        <div>
          <div class="rtc-programme-title">Pseudorandom Error-Correcting Codes: Foundations, Constructions and Barriers</div>
          <div>
            Venkata Koppula
          </div>
          <details class="rtc-abstract rtc-bio">
            <summary>Bio</summary>
            <div class="rtc-abstract-content">
              <p>Venkata Koppula is an Assistant Professor in the Department of Computer Science and Engineering at IIT Delhi. His research interests are in theoretical cryptography, including both classical and quantum cryptography. Before joining IIT Delhi, he was a postdoctoral researcher at the Weizmann Institute of Science, hosted by Zvika Brakerski. He obtained his PhD from the University of Texas at Austin, advised by Brent Waters.</p>
            </div>
          </details>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">14:45&ndash;15:30</div>
        <div>
          <div class="rtc-programme-title">Incompressible Cryptography: How Much Must an Adversary Store?</div>
          <div>Mahesh Sreekumar Rajasree</div>
          <a href="{{ '/assets/pdf/slides/workshops/FSTTCS-2026/incompressible-cryptography-fsttcs-2026.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">Slides (PDF)</a>
          <details class="rtc-abstract rtc-bio">
            <summary>Bio</summary>
            <div class="rtc-abstract-content">
              <p>Mahesh Sreekumar Rajasree is an Assistant Professor at the University of Warsaw. His research focuses on public-key cryptography and quantum cryptography. Previously, he was a Postdoctoral Researcher at CISPA Helmholtz Center for Information Security, hosted by Prof. Nico Doettling. Before joining CISPA, he was a Postdoctoral Fellow at IITD under the guidance of Prof. Venkata Koppula. He completed his PhD and MTech at IIT Kanpur under Prof. Manindra Agrawal.</p>
            </div>
          </details>
        </div>
      </div>

      <div class="rtc-programme-row rtc-programme-break">
        <div class="rtc-programme-time">
          15:30&ndash;16:00
        </div>
        <div>
          <div class="rtc-programme-title">Tea</div>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          16:00&ndash;17:30
        </div>
        <div>
          <div class="rtc-programme-title">The Exponential Time Hypothesis is False</div>
          <div>
            Ramprasad Saptharishi
          </div>
          <div>Shared with the <a href="https://vaishs.github.io/DepthTCS/index.html#ramprasad">Workshop on Exposition, Exploration, and Depth</a>.</div>
          <a href="https://www.tcs.tifr.res.in/~ramprasad/eth-false/" target="_blank" rel="noopener noreferrer">Talk webpage</a>
          <details class="rtc-abstract rtc-bio">
            <summary>Bio</summary>
            <div class="rtc-abstract-content">
              <p>Ramprasad Saptharishi is an Associate Professor in the School of Technology and Computer Science at the Tata Institute of Fundamental Research, Mumbai. His research interests include arithmetic circuit complexity, pseudorandomness, and derandomization. He received his PhD from Chennai Mathematical Institute under Manindra Agrawal and held research positions at Microsoft Research India and Tel Aviv University before joining TIFR.</p>
            </div>
          </details>
        </div>
      </div>

      <div class="rtc-programme-row">
        <div class="rtc-programme-time">
          17:30&ndash;17:40
        </div>
        <div>
          <div class="rtc-programme-title">Closing Remarks</div>
        </div>
      </div>

    </div>
  </section>


  <!-- =====================================================
       REGISTRATION
       ===================================================== -->

  <section class="rtc-section" id="participate">

    <div class="rtc-registration">


<h2>Participate</h2>

<p>
  Please complete the workshop participation form to provide your attendee
  details and, if needed, request a registration-fee waiver or free on-campus
  accommodation at IIT Delhi. Official FSTTCS registration is a separate step
  required for all attendees.
</p>

<p class="rtc-form-link">
  <a href="https://forms.gle/SMkuXSvYeX7bWUKz8" target="_blank" rel="noopener noreferrer">Participation form</a>
</p>

<p>
  Please submit the participation form by <strong>November 28, 2026, at 11:59 PM IST</strong>.
</p>

<h3>Registration-Fee Waivers</h3>

<p>
  We are planning to offer a <strong>limited number of registration-fee
  waivers</strong>, with priority given to students. Other participants
  are also welcome to apply, subject to availability.
  The number of waivers and their allocation will be determined
  after the participation form deadline. The registration-fee waivers are generously funded by
  <strong>IITB Trust Lab</strong>.
</p>

<p>
  Participants requesting a registration-fee waiver should complete
  the workshop participation form <strong>before paying the registration
  fee and wait for the waiver decision, which will be communicated
  by November 30, 2026</strong>. Participants who are not granted a
  waiver must complete the mandatory registration through the
  <a href="https://fmindia.cmi.ac.in/fsttcs2026-local/registration.html">
    official FSTTCS 2026 registration portal</a>.
  Submitting a waiver request does not guarantee a waiver.
</p>

<h3>Free Accommodation at IIT Delhi</h3>

<p>
  A limited number of <strong>free on-campus accommodation slots
  at IIT Delhi</strong> will be available, with priority given to
  students. Other participants may also request accommodation,
  subject to availability. The free on-campus accommodation is generously supported by
  <strong>IITB Trust Lab</strong>.
</p>

<p>
  Accommodation requests must be submitted through the same participation form mentioned above.
  Accommodation allocation and further details will be
  communicated after the submission deadline.
  Please note that submitting a request does not guarantee accommodation.
</p>

<h3>Official FSTTCS Registration</h3>

<p>
  The registration fee must be paid unless you receive an approved
  fee waiver. Register for both December 19 and 20
  to attend the entire two-day workshop. If you plan to attend only
  one day, the FSTTCS registration system allows you to register
  for a single workshop day. You must select your exact workshop
  dates in the official Registration Details Form.
</p>

<p>
  The official workshop fee is <strong>&#8377;3,000 for two days</strong>
  with early registration or <strong>&#8377;5,000 for two days</strong>
  with late registration. A single day costs &#8377;1,500 early or
  &#8377;2,500 late. These amounts exclude 18% tax and any
  payment-method markup. Early registration closes on
  <strong>December 3, 2026, at 11:59:59 PM IST</strong>.
  Registration includes lunch and two tea breaks on each registered
  workshop day. Please check the
  <a href="https://fmindia.cmi.ac.in/fsttcs2026-local/registration.html">
    official FSTTCS registration page</a>
  for the payment link, fee details, and the Registration Details Form,
  which must be completed after payment.
</p>

<p>
  Separately, the FSTTCS organizers also offer limited registration-fee
  waivers and travel support. These are distinct from the
  registration-fee waivers offered by our workshop.
  Please check the
  <a href="https://fmindia.cmi.ac.in/fsttcs2026-local/registration.html">
    FSTTCS registration page</a>
  for details.
</p>



    </div>

  </section>


  <!-- =====================================================
       VENUE & TRAVEL
       ===================================================== -->

  <section class="rtc-section" id="venue-travel">

    <div class="rtc-section-header">

      <h2>Venue &amp; Travel</h2>

    </div>

    <div class="rtc-venue-grid">

      <div class="rtc-map">
        <iframe
          src="https://www.google.com/maps?q=Amar%20Nath%20and%20Shashi%20Khosla%20School%20of%20Information%20Technology%20IIT%20Delhi&output=embed"
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
          title="Map showing the School of Information Technology, IIT Delhi">
        </iframe>
      </div>

      <div class="rtc-venue-details">
        <h3>Venue</h3>
        <p>
          The workshop will be held in room SIT 001 on the ground floor of the
          <a href="https://sit.iitd.ac.in/">Amar Nath and Shashi Khosla School of Information Technology</a>,
          Indian Institute of Technology Delhi, Hauz Khas, New Delhi 110016, India.
        </p>

        <h3>Getting There</h3>
        <ul>
          <li>
            <strong>By air:</strong> Indira Gandhi International Airport
            (DEL) is approximately 10 km from IIT Delhi's campus from Terminal 1
            and 15 km from Terminal 3. Prepaid taxis and
            app-based cabs are available from the airport. From Terminal 1,
            the Delhi Metro Magenta Line connects to IIT Delhi Metro Station;
            from Terminal 3, use the airport shuttle to Terminal 1 or take a
            cab directly.
          </li>
          <li>
            <strong>By train:</strong> New Delhi Railway Station and Hazrat
            Nizamuddin Railway Station are both about 14-15 km from IIT
            Delhi. Taxis and app-based cabs are available from the stations.
            By metro, travel towards Hauz Khas/IIT Delhi and continue to IIT
            Delhi Metro Station on the Magenta Line.
          </li>
          <li>
            <strong>By metro:</strong> IIT Delhi Metro Station is on the
            Magenta Line and is the closest metro stop for the campus.
          </li>
        </ul>

      </div>

    </div>

  </section>



  <!-- =====================================================
       ORGANISERS
       ===================================================== -->

  <section class="rtc-section" id="organisers">

    <div class="rtc-section-header">

      <h2>Organisers</h2>

    </div>

    <div class="rtc-organiser-grid">

      <a class="rtc-organiser" href="https://web.iitd.ac.in/~kvenkata/">

        <div class="rtc-organiser-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/kvenkata.jpg' | relative_url }}" alt="Venkata Koppula">
        </div>

        <h3>Venkata Koppula</h3>

        <div class="rtc-organiser-role">
          Organiser &amp; Speaker
        </div>

        <div class="rtc-organiser-affiliation">
          Indian Institute of Technology, Delhi
        </div>

      </a>

      <a class="rtc-organiser" href="{{ '/' | relative_url }}">

        <div class="rtc-organiser-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/mahe-2-cropped.png' | relative_url }}" alt="Mahesh Sreekumar Rajasree">
        </div>

        <h3 class="rtc-organiser-name-long">Mahesh Sreekumar Rajasree</h3>

        <div class="rtc-organiser-role">
          Organiser &amp; Speaker
        </div>

        <div class="rtc-organiser-affiliation">
          University of Warsaw, Poland
        </div>

      </a>

    </div>

  </section>


  <!-- =====================================================
       VOLUNTEERS
       ===================================================== -->

  <section class="rtc-section" id="volunteers">
    <div class="rtc-section-header">
      <h2>Volunteers</h2>
    </div>

    <div class="rtc-speaker-grid">
      <div class="rtc-speaker">
        <div class="rtc-speaker-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/yaashica-closeup.png' | relative_url }}" alt="Yaashica Bhatla">
        </div>
        <h3>Yaashica Bhatla</h3>
        <div class="rtc-speaker-affiliation">IISER Pune</div>
      </div>

      <div class="rtc-speaker">
        <div class="rtc-speaker-photo">
          <img src="{{ '/assets/img/FSTTCS-2026/mritunjya-closeup.png' | relative_url }}" alt="Mritunjya Sharma">
        </div>
        <h3>Mritunjya Sharma</h3>
        <div class="rtc-speaker-affiliation">IIT Delhi</div>
      </div>
    </div>
  </section>


  <!-- =====================================================
       SPONSORS
       ===================================================== -->

  <section class="rtc-section" id="sponsors">

    <div class="rtc-section-header">

      <h2>Sponsors</h2>

    </div>

    <div class="rtc-sponsor-grid">

      <a class="rtc-sponsor" href="https://trustlab.iitb.ac.in">
        <span class="rtc-sponsor-logo">
          <img
            src="{{ '/assets/img/FSTTCS-2026/trust-lab-logo.png' | relative_url }}"
            alt="IITB Trust Lab">
        </span>
        <span class="rtc-sponsor-name">IITB Trust Lab</span>
      </a>

    </div>

  </section>

  <!-- =====================================================
       CONTACT
       ===================================================== -->

  <section class="rtc-section" id="questions">

    <div class="rtc-section-header">

      <h2>Questions?</h2>

    </div>

    <div class="rtc-placeholder-box">
      For questions, please email <a href="mailto:crypto.fsttcs2026@gmail.com">crypto.fsttcs2026@gmail.com</a>.
    </div>

  </section>

    </main>

    <aside class="rtc-sidebar" aria-label="Workshop sections">
      <div class="rtc-sidebar-inner">
        <nav class="rtc-sidebar-nav">
          <a href="#about-the-workshop">About the Workshop</a>
          <a href="#speakers">Invited Speakers</a>
          <a href="#schedule">Schedule</a>
          <a href="#participate">Participate</a>
          <a href="#venue-travel">Venue &amp; Travel</a>
          <a href="#organisers">Organisers</a>
          <a href="#volunteers">Volunteers</a>
          <a href="#sponsors">Sponsors</a>
          <a href="#questions">Questions?</a>
        </nav>
      </div>
    </aside>
  </div>

</div>
