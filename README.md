<div align="center">
  <img src="assets/hero.png" alt="Omar Ahmed Samir — Arabic-first AI, RAG, EdTech, Cairo" width="100%" />
</div>

<div align="center">

### Arabic-first AI that shows its work.

I build retrieval systems, educational platforms, and benchmark harnesses for Arabic.  
Founder of **SANAD** · 16-year-old builder · Cairo, Egypt

[![Portfolio](https://img.shields.io/badge/Portfolio-omarahameds2010--lab-e8b86d?style=for-the-badge&logo=githubpages&logoColor=061016)](https://omarahameds2010-lab.github.io/portfolio-)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Omar%20A.%20Samir-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/omar-ase)
[![X](https://img.shields.io/badge/X-@OmarAhmedS3-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/OmarAhmedS3)
[![Instagram](https://img.shields.io/badge/Instagram-omar__73d-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/omar_73d)
[![TikTok](https://img.shields.io/badge/TikTok-@omarahmed.a.s.e-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@omarahmed.a.s.e)

![Profile views](https://komarev.com/ghpvc/?username=omarahameds2010-lab&style=for-the-badge&color=061016&label=PROFILE+VIEWS)
![SANAD-Bench tag](https://img.shields.io/github/v/tag/omarahameds2010-lab/sanad-rag?style=for-the-badge&label=SANAD-Bench&color=e8b86d&labelColor=061016)
![License](https://img.shields.io/github/license/omarahameds2010-lab/sanad-rag?style=for-the-badge&color=5eead4&labelColor=061016)

</div>

<div align="center">

![SANAD-Bench](https://img.shields.io/badge/SANAD--Bench-319%20questions-e8b86d?style=for-the-badge&labelColor=061016)
![Chunks](https://img.shields.io/badge/frozen%20corpus-544%20chunks-5eead4?style=for-the-badge&labelColor=061016)
![SANAD tests](https://img.shields.io/badge/SANAD%20tests-225%20passing-brightgreen?style=for-the-badge&labelColor=061016)
![Repositories](https://img.shields.io/badge/public%20repositories-32-9fb0b4?style=for-the-badge&labelColor=061016)

</div>

---

## The short version

```text
I don't ship demos and call them evidence.
I build the harness, freeze the labels, run the ablations,
and keep the result even when it embarrasses my own design.
```

I work at the intersection of **Arabic NLP**, **retrieval-augmented generation**, and **education infrastructure**. The recurring question: *does the system actually retrieve the passage that supports the answer?*

## Why Arabic-first?

Arabic is not English with a different font. Root-pattern morphology, optional diacritics, RTL layout, and sentence boundaries that do not match Latin tokenization all change what a retriever can see. I build for that reality first, then measure it.

---

## Featured work

<table>
<tr>
<td width="50%" valign="top">

<h3>🔎 <a href="https://github.com/omarahameds2010-lab/sanad-rag">SANAD-RAG</a></h3>
<p>Arabic-first RAG evaluation platform and the home of <b>SANAD-Bench v1</b>: 319 questions, 18 ingested sources, 544 frozen chunks, verbatim evidence, exact chunk labels, a validator, an evaluator, and baseline predictions.</p>
<p><code>Python</code> <code>BGE-M3</code> <code>Qdrant</code> <code>FastAPI</code> <code>BM25</code></p>

</td>
<td width="50%" valign="top">

<h3>🎓 <a href="https://github.com/omarahameds2010-lab/sanad-edtech">SANAD EdTech</a></h3>
<p>Multi-tenant white-label learning platform for Egyptian teachers: Next.js + NestJS + PostgreSQL RLS, payments, protected video, and server-authoritative exam timers.</p>
<p><a href="https://sanad-edtech.vercel.app">Live demo</a> · <code>TypeScript</code> <code>Next.js</code> <code>NestJS</code> <code>PostgreSQL</code></p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>📡 <a href="https://github.com/omarahameds2010-lab/Ultra-Efficient-Semantic-Communication">Ultra-Efficient Semantic Communication</a></h3>
<p>A PyTorch experiment in extreme IoT compression: 4096-D signals → 2-D latent → a 9-bit codebook index → reconstruction. The repo contains the model, training loop, demo, and metrics.</p>
<p><code>PyTorch</code> <code>VQ-VAE</code> <code>Signal processing</code></p>

</td>
<td width="50%" valign="top">

<h3>🧠 <a href="https://github.com/omarahameds2010-lab/ai-code-review-assistant">AI Code Review Assistant</a></h3>
<p>An AI-assisted code review interface: paste code, get structured findings, and read the reasoning behind each comment.</p>
<p><code>TypeScript</code> <code>React</code> <code>LLM</code></p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>🏛️ <a href="https://github.com/omarahameds2010-lab/Saleh-Arabic-Platform">Saleh Arabic Platform</a></h3>
<p>An Arabic-language learning platform with gamified progress, exams, a leaderboard, and an admin surface — built RTL-first.</p>
<p><a href="https://saleh-arabic-platform.vercel.app">Live site</a> · <code>HTML</code> <code>CSS</code> <code>JavaScript</code></p>

</td>
<td width="50%" valign="top">

<h3>⚡ <a href="https://github.com/omarahameds2010-lab/omar-os">OmarOS</a></h3>
<p>A browser-based OS portfolio with draggable windows, a terminal, and a cyberpunk interface. Built to make a portfolio feel like a place, not a page.</p>
<p><code>HTML</code> <code>JavaScript</code> <code>CSS</code></p>

</td>
</tr>
</table>

---

## SANAD-Bench v1.0 at a glance

| Retrieval arm | P@5 | R@5 | MRR@5 |
|---|---:|---:|---:|
| BM25 only | 0.1962 | 0.9655 | 0.8365 |
| Hybrid RRF 1:1 (canonical) | 0.1931 | 0.9498 | 0.7799 |
| + `BAAI/bge-reranker-base` | 0.1843 | 0.9075 | 0.7328 |

319 questions · 18 ingested sources · 544 frozen chunks · one labeled chunk for most questions. The reranker lowers every metric, and that negative result stays in the paper. [Benchmark card](https://github.com/omarahameds2010-lab/sanad-rag/blob/main/benchmark/README.md) · [Paper draft](https://github.com/omarahameds2010-lab/sanad-rag/blob/main/docs/PAPER_DRAFT.md)

---

## What I'm building now

- **SANAD-RAG v1.0** — an Arabic retrieval benchmark plus a paper draft that reports the uncomfortable results: BM25 beats the hybrid on this set, and the cross-encoder reranker hurts every metric.
- **SANAD EdTech** — a multi-tenant learning platform where one codebase serves many teachers, each with their own identity, courses, students, and payments.
- **Semantic communication experiments** — testing how far a discrete bottleneck can compress structured signals before reconstruction breaks.
- **Arabic-first interfaces** — RTL typography, evidence-first design, and dashboards that make a system's reasoning visible.

---

## Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=py,ts,js,html,css,react,nextjs,nestjs,postgres,prisma,redis,docker,pytorch,fastapi,git,githubactions&theme=dark" alt="Python, TypeScript, JavaScript, HTML, CSS, React, Next.js, NestJS, PostgreSQL, Prisma, Redis, Docker, PyTorch, FastAPI, Git, GitHub Actions" />

<br /><br />

![Qdrant](https://img.shields.io/badge/Qdrant-vector%20search-061016?style=flat-square&labelColor=5eead4)
![BGE-M3](https://img.shields.io/badge/BAAI-bge--m3-061016?style=flat-square&labelColor=e8b86d)
![Arabic NLP](https://img.shields.io/badge/Arabic-NLP-061016?style=flat-square&labelColor=f4f0e8)
![RTL](https://img.shields.io/badge/RTL-first-061016?style=flat-square&labelColor=9fb0b4)

</div>

---

## How I work

| Principle | What it means in practice |
|---|---|
| **Measure before claiming** | A retrieval number comes from a stored run, not a vibe. If I can't reproduce it, I don't report it. |
| **Keep the negative result** | A reranker that lowers Recall@5 is a finding, not a bug to hide. |
| **Freeze the test set** | Labels stay fixed; defects get reported instead of silently patched. |
| **Make it executable** | A benchmark label should be checkable by a validator, not trusted because a model said so. |

---

## GitHub pulse

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=omarahameds2010-lab&show_icons=true&include_all_commits=true&count_private=false&hide_rank=true&theme=dark&bg_color=061016&title_color=e8b86d&icon_color=5eead4&text_color=f4f0e8&border_color=1f3a42" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=omarahameds2010-lab&layout=compact&langs_count=8&theme=dark&bg_color=061016&title_color=e8b86d&text_color=f4f0e8&border_color=1f3a42" alt="Top languages" />

<br />

<img src="https://streak-stats.demolab.com?user=omarahameds2010-lab&theme=dark&background=061016&border=1f3a42&stroke=e8b86d&ring=5eead4&fire=e8b86d&currStreakLabel=f4f0e8&sideLabels=9fb0b4&dates=9fb0b4" alt="GitHub streak" />

</div>

---

## Everything else

<details>
<summary><b>All 32 public repositories, grouped</b></summary>

### AI, retrieval & systems

- [SANAD-RAG](https://github.com/omarahameds2010-lab/sanad-rag) — Arabic-first RAG evaluation platform and SANAD-Bench v1.
- [Ultra-Efficient-Semantic-Communication](https://github.com/omarahameds2010-lab/Ultra-Efficient-Semantic-Communication) — VQ-VAE experiment for extreme IoT signal compression.
- [ai-code-review-assistant](https://github.com/omarahameds2010-lab/ai-code-review-assistant) — AI-assisted code review interface.
- [-smart-home-ecosystem](https://github.com/omarahameds2010-lab/-smart-home-ecosystem) — Python smart-home ecosystem experiment.

### EdTech & Arabic learning

- [sanad-edtech](https://github.com/omarahameds2010-lab/sanad-edtech) — Multi-tenant white-label learning platform.
- [Saleh-Arabic-Platform](https://github.com/omarahameds2010-lab/Saleh-Arabic-Platform) — Arabic learning platform with gamification and analytics.
- [Saleh--Arabic--Platform](https://github.com/omarahameds2010-lab/Saleh--Arabic--Platform) — Earlier version of the Saleh platform.
- [dr-ahmed-website](https://github.com/omarahameds2010-lab/dr-ahmed-website) — Academic website.
- [LinguaStory](https://github.com/omarahameds2010-lab/LinguaStory) — Language-learning story app.
- [python-fundamentals-series](https://github.com/omarahameds2010-lab/python-fundamentals-series) — Build-as-you-learn Python series.
- [python-Basics](https://github.com/omarahameds2010-lab/python-Basics) — Python fundamentals.

### Interfaces & visual experiments

- [portfolio-](https://github.com/omarahameds2010-lab/portfolio-) — Personal portfolio.
- [omar-os](https://github.com/omarahameds2010-lab/omar-os) — Browser-based OS portfolio.
- [OMAR-STUDIO](https://github.com/omarahameds2010-lab/OMAR-STUDIO) — Studio interface experiment.
- [OMAR--Portofolio-Extreme-V.3](https://github.com/omarahameds2010-lab/OMAR--Portofolio-Extreme-V.3) — Earlier extreme portfolio build.
- [architecture-infographic](https://github.com/omarahameds2010-lab/architecture-infographic) — Architecture infographic.
- [kemet-studio](https://github.com/omarahameds2010-lab/kemet-studio) — Studio visual experiment.
- [MERIDIAN](https://github.com/omarahameds2010-lab/MERIDIAN) — Visual web experiment.
- [presence-engine](https://github.com/omarahameds2010-lab/presence-engine) — Presence-focused web experiment.
- [Cinematic-bike-race-](https://github.com/omarahameds2010-lab/Cinematic-bike-race-) — Cinematic bike-race experiment.
- [Codewars-live](https://github.com/omarahameds2010-lab/Codewars-live) — Codewars-inspired live coding surface.

### Commerce & product demos

- [OmarPizza](https://github.com/omarahameds2010-lab/OmarPizza) — Pizza website and admin dashboard.
- [wave-store](https://github.com/omarahameds2010-lab/wave-store) — Clothing-brand store.
- [GH-Bags](https://github.com/omarahameds2010-lab/GH-Bags) — Handmade-bags store.
- [DOKAN---LBS](https://github.com/omarahameds2010-lab/DOKAN---LBS) — Clothing-brand storefront.
- [DOKAN-LBS](https://github.com/omarahameds2010-lab/DOKAN-LBS) — Companion/archive repo for DOKAN.

### Archive & smaller builds

- [omar](https://github.com/omarahameds2010-lab/omar) — Trading interface demo.
- [instgram-stratgy](https://github.com/omarahameds2010-lab/instgram-stratgy) — Instagram strategy experiment.
- [temperature-converte-web](https://github.com/omarahameds2010-lab/temperature-converte-web) — Temperature converter.
- [cuddly-octo-system-Expanses-](https://github.com/omarahameds2010-lab/cuddly-octo-system-Expanses-) — Expenses app experiment.
- [DRAEVON](https://github.com/omarahameds2010-lab/DRAEVON) — Archive project.
- [Killing-Path](https://github.com/omarahameds2010-lab/Killing-Path) — Small experiment.

</details>

---

<div align="center">

### Let's build something that can prove itself.

[Portfolio](https://omarahameds2010-lab.github.io/portfolio-) · [LinkedIn](https://www.linkedin.com/in/omar-ase) · [X](https://x.com/OmarAhmedS3) · [Instagram](https://www.instagram.com/omar_73d) · [TikTok](https://www.tiktok.com/@omarahmed.a.s.e)

Open to collaborations in Arabic NLP, retrieval evaluation, EdTech, and AI research.

<sub>Built in Cairo · Arabic-first · Measurement over marketing</sub>

</div>
