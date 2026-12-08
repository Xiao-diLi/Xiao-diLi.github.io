---
permalink: /
title: "Li Xiaodi (李逍迪)"
seo_title: "Li Xiaodi (李逍迪) | Quantum Computing Researcher"
description: "Li Xiaodi is a researcher at Intelligent Quantum Inception, working on quantum computing theory, quantum information theory, neutral-atom quantum computing, and AI for Science."
lang: en
og_locale: en_US
alternate_og_locale: zh_CN
alternate_lang: zh-CN
alternate_url: /zh/
x_default_url: /
author_profile: true
hide_title: true
has_cover: true
redirect_from:
  - /about/
  - /about.html
---

{%- include base_path -%}

<h1 class="sr-only" itemprop="headline">Li Xiaodi (李逍迪)</h1>

<figure class="home-hero">
  <img class="home-hero__img" src="{{ base_path }}/images/hero-desert.jpg" alt="Desert dune silhouette photographed by Li Xiaodi" />
  <figcaption class="home-hero__credit">Photo · Li Xiaodi</figcaption>
</figure>

I am currently at **Intelligent Quantum Inception**, working on **quantum computing**, **quantum information theory**, and **AI for Science**.
{: .home-lead}

During my Ph.D. at Zhejiang University (2016–2021), I worked in theoretical high-energy physics, focusing on **quantum field theory** and **scattering amplitudes**.

During my postdoctoral research at Fudan University (2023–2025), my focus shifted toward **quantum information theory**.

I am now at **Intelligent Quantum Inception**, focusing on **neutral-atom quantum computing** and exploring the intersection of quantum computing and artificial intelligence.

## Research Interests

<div class="research-grid">
  <div class="research-card">
  <div class="research-card__icon" aria-hidden="true"><i class="fas fa-braille"></i></div>
  <div class="research-card__body">
  <h3>Neutral-Atom Quantum Computing</h3>
  <p>Fast assembly of large-scale defect-free atom arrays and hardware-aware control.</p>
  </div>
  </div>
  <div class="research-card">
  <div class="research-card__icon" aria-hidden="true"><i class="fas fa-cubes"></i></div>
  <div class="research-card__body">
  <h3>Quantum Error Correction</h3>
  <p>Fault-tolerant quantum architectures, error-correcting codes, and hardware-efficient algorithms.</p>
  </div>
  </div>
  <div class="research-card">
  <div class="research-card__icon" aria-hidden="true"><i class="fas fa-diagram-project"></i></div>
  <div class="research-card__body">
  <h3>Quantum Compilation</h3>
  <p>Verifiable quantum compilation and circuit optimization via LLMs and verifier-guided RL.</p>
  </div>
  </div>
  <div class="research-card">
  <div class="research-card__icon" aria-hidden="true"><i class="fas fa-atom"></i></div>
  <div class="research-card__body">
  <h3>AI for Science</h3>
  <p>Exploring the intersection of artificial intelligence with quantum physics and scientific computing.</p>
  </div>
  </div>
</div>

## Recent Publications

<div class="home-pubs">
{%- assign recent_pubs = site.publications | sort: "date" | reverse -%}
{%- for post in recent_pubs limit:3 -%}
  <article class="home-pub-item">
  <div class="home-pub-item__top">
  <span class="home-pub-item__year">{{ post.date | date: "%Y" }}</span>
  {%- if post.venue contains 'arXiv' -%}<span class="pub-badge preprint-badge">Preprint</span>{%- else -%}<span class="pub-badge journal-badge">Journal</span>{%- endif -%}
  <span class="home-pub-item__venue">{{ post.venue }}</span>
  </div>
  <h3 class="home-pub-item__title"><a href="{{ post.paperurl | default: post.url }}" target="_blank" rel="noopener noreferrer">{{ post.title }}<i class="fas fa-arrow-up-right-from-square pub-ext-icon" aria-hidden="true"></i></a></h3>
  {%- if post.authors -%}<p class="home-pub-item__authors">{{ post.authors | replace: "XD Li", "<strong>XD Li</strong>" | replace: "X Li", "<strong>X Li</strong>" }}</p>{%- endif -%}
  </article>
{%- endfor -%}
</div>

<div class="home-actions">
  <a class="btn btn--primary" href="{{ base_path }}/publications/"><i class="fas fa-book-open" aria-hidden="true"></i> View all {{ site.publications | size }} publications</a>
  <a class="home-text-link" href="{{ base_path }}/cv/"><i class="fas fa-file-lines" aria-hidden="true"></i> Curriculum Vitae</a>
  <a class="home-text-link" href="https://scholar.google.com/citations?user=h80jD5gAAAAJ&hl=en" target="_blank" rel="noopener noreferrer"><i class="ai ai-google-scholar" aria-hidden="true"></i> Google Scholar</a>
</div>

## Contact

<div class="home-contact-card">
  <p>I welcome conversations about research collaboration in quantum computing, quantum information theory, and neutral-atom platforms. Academic profiles and links are available in the sidebar.</p>
  <div class="home-contact-links">
  <a href="https://scholar.google.com/citations?user=h80jD5gAAAAJ&hl=en" target="_blank" rel="noopener noreferrer"><i class="ai ai-google-scholar" aria-hidden="true"></i> Google Scholar</a>
  <a href="https://orcid.org/0000-0001-9208-7673" target="_blank" rel="noopener noreferrer"><i class="ai ai-orcid" aria-hidden="true"></i> ORCID</a>
  <a href="https://github.com/Xiao-diLi" target="_blank" rel="noopener noreferrer"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a>
  </div>
</div>
