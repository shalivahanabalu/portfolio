# Bala Krishna Kalavakunta — Portfolio

Personal portfolio site for **Bala Krishna Kalavakunta**, AI/ML Engineer focused on Generative AI, agentic systems, and LLM infrastructure. Built as a single, self-contained HTML file — no build step, no dependencies to install.

**Live site:** https://shalivahanabalu.github.io/portfolio/ *(update this once GitHub Pages is enabled — see below)*

![Portfolio preview](assets/preview.png)

## About

A recruiter-focused portfolio summarizing 6+ years of experience building production Machine Learning and Generative AI systems, including agentic AI infrastructure at Meta (5M+ daily inference requests) and MLOps platforms at Flipkart (99.9% availability, multi-terabyte pipelines). All content is sourced directly from my resume.

## Sections

- **Hero** — name, role, value proposition, primary CTAs
- **About** — background summary and quick facts
- **Skills & Technologies** — filterable, categorized skill grid (LLMs & Agentic AI, RAG, Model Training, Inference & Evaluation, Cloud & Data, DevOps, etc.)
- **Professional Experience** — timeline for Meta and Flipkart roles
- **Projects & Case Studies** — Agentic RAG Evaluation Platform, Distributed LLM Serving & Quantization Benchmark
- **Achievements & Certifications** — Google, Microsoft, and AWS ML certifications plus quantified impact highlights
- **Portfolio / Work Showcase** — animated "Impact by the Numbers" stat tiles and before/after comparison bars
- **Resume Download** — one-click PDF download
- **Contact** — email (with copy-to-clipboard), phone, LinkedIn, location

## Features

- Premium dark, SaaS-style UI with gradient accents and glass-panel cards
- Scroll-reveal animations, animated counters, typewriter role text, subtle project-card tilt
- Fully responsive (tested at 320px–1440px+ widths)
- Accessible: skip link, visible focus states, `prefers-reduced-motion` support, semantic HTML
- SEO-ready: meta description, Open Graph tags, and JSON-LD structured data (`Person` schema)
- Fast-loading: single HTML file, no frameworks, no build tooling

## Tech Stack

- HTML5 / CSS3 (custom properties, CSS Grid, no framework)
- Vanilla JavaScript (IntersectionObserver for scroll effects, no libraries)
- Google Fonts: Sora, Inter, JetBrains Mono

## Running Locally

No build step required — just serve the folder:

```bash
git clone https://github.com/shalivahanabalu/portfolio.git
cd portfolio
python3 -m http.server 8080
# open http://localhost:8080
```

## Deployment (GitHub Pages)

1. Go to **Settings → Pages** in this repository.
2. Under "Build and deployment," set **Source** to "Deploy from a branch."
3. Branch: `main`, folder: `/ (root)`. Save.
4. Site goes live at `https://shalivahanabalu.github.io/portfolio/` within a minute or two.

## Files

| File | Purpose |
|---|---|
| `index.html` | The full site (HTML, CSS, and JS in one file) |
| `resume-bala-krishna-kalavakunta.pdf` | Downloadable resume, linked from the Resume Download button |

## Contact

- Email: [krsnakkalavakunta@gmail.com](mailto:krsnakkalavakunta@gmail.com)
- LinkedIn: [linkedin.com/in/kalavakunta](https://linkedin.com/in/kalavakunta)
- Location: San Francisco, CA

## License

Site code is free to reference under the [MIT License](https://opensource.org/licenses/MIT). Resume content, project descriptions, and personal information are © Bala Krishna Kalavakunta — please don't reuse those as your own.
