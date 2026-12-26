# Mohcine Hmimou

*Independent Developer · Applied AI · Digital Health · Human-Centered Technology*

Exploring how local-first software, applied artificial intelligence and transparent engineering can support patients, learners and developers — with privacy and clarity by design.

> Self-taught independent developer and French civil servant. All projects presented here are developed strictly in my personal time, independently of my professional activity. I am neither a physician nor a PhD holder; health-related projects are educational or descriptive personal tools, never certified medical devices or diagnostic systems.

---

## Selected Public Projects

| Project | Problem Addressed | Technical Approach | Evidence | Status | Limitations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[CrohnApp](https://crohnapp.com)** ([public docs](https://github.com/VivreleHpi/crohnapp-docs)) | People living with Crohn's disease need a private, offline-capable way to log symptoms, stools and treatments and prepare clear consultation summaries. | Local-first React/TypeScript PWA with encrypted local storage (diary + separate photo vault), PDF/CSV/JSON/PNG exports, no AI and no remote sync. | Live app (v1.3.5) + public transparency repo (`crohnapp-docs`: release changelog, maintenance notes, dependency policy, security & 13 GDPR/regulatory `compliance/` docs). | Public beta (source private; docs public) | Descriptive diary only; not a certified medical device; HBI score suspended since v1.2.6 pending clinical/regulatory review; no clinical trial. |
| **[AIDUSIA Studio](https://aidusia-studio.vercel.app)** ([code](https://github.com/VivreleHpi/aidusia-studio)) | Developers and users want to test and compare local and cloud LLMs without creating accounts, sharing telemetry or losing control of API keys. | Browser-first React/TypeScript studio supporting Ollama (local), WebGPU & wllama/GGUF in-browser inference, and BYOK cloud providers, with benchmark mode and Markdown export. | Open-source (AGPL-3.0), 100+ commits, 5 GitHub Actions workflows (CI, CodeQL, Security, Dependabot), Playwright desktop/mobile E2E & `axe-core` accessibility tests, `PRIVACY.md`. | Active (v0.2.1) | Browser inference depends on device GPU/RAM; cloud & proxy calls remain subject to provider terms; small portable models can hallucinate. |
| **[OncoAtlas Digestive](https://oncohack.vercel.app)** | Colorectal cancer screening participation remains low (30.7% in France) partly due to abstract, hard-to-grasp biological and anatomical explanations. | Interactive Vite web atlas: 6 visual chapters (1× organ to 2,500× DNA), 17 clickable hotspots, 1 min 25 documentary film, adaptive quiz, 14 illustrated flashcards, zero data collection. | Live bilingual-transcript platform citing 23 verified DOI/PMID scientific sources (INCa, NCI SEER, Santé publique France, IARC GLOBOCAN). | Live web release (CanDig'Hathon 2027) | Educational popularization only; not a diagnostic or therapeutic tool; AI-generated pedagogical illustrations explicitly disclosed as non-clinical. |
| **[FLORE — Odyssée Intestinale](https://florequest.vercel.app/)** | Make the gut microbiome, IBD inflammation and daily digestive impact understandable through interactive exploration rather than dense text. | Browser-based 3D educational adventure game built with React and Three.js: 3 chapters and 10 missions across the duodenum, ileum and colon. | Live 3D web release on Vercel (`FLORE par CrohnApp`). | Live web release (source private) | Educational popularization game only; not a medical advice or diagnostic tool; French-language interface. |
| **[Assemblée nationale — Parcours CM2](https://depute-junior-cm2.vercel.app)** ([code](https://github.com/VivreleHpi/assemblercm2)) | Primary-school pupils (9–11 years) need an engaging, ad-free, accessible way to learn how the French Parliament, Constitution and laws work. | 100% static Astro + Tailwind multi-page site, self-hosted *Atkinson Hyperlegible* font, responsive AVIF/WebP Wikimedia Commons media, 12 lessons, 36 quiz questions, audio reading. | Live on Vercel & GitHub Pages, unit + Playwright E2E + `axe-core` accessibility tests, 217 structured files. | Complete (v2.0.0) | Focused on French Cycle 3 curriculum (CM2); no backend user accounts by design. |
| **[Tableau Périodique Interactif](https://tableau-periodique.vercel.app)** ([code](https://github.com/VivreleHpi/Tableau.Periodique.io)) | Students benefit from lightweight, zero-dependency interactive tools to explore chemical elements. | Vanilla HTML/CSS/JavaScript interactive periodic table with categories and score-based exploration. | 46 commits, live deployment on Vercel. | Stable / legacy learning project | Early foundational project; minimal documentation and no automated test suite. |

---

## Private R&D

- **CrohnApp Pro** — *Private experimental project exploring privacy-preserving clinical document processing, information traceability and software reliability in inflammatory bowel disease.* (Strictly private; not a certified medical device and not clinically validated.)

---

## Technical Focus & Engineering Approach

- **Core domains**: Applied AI · Digital Health · Local-First Applications · Privacy by Design · Human-Centered Technology · Accessibility · AI Evaluation · Software Reliability · Educational Technology · Clinical Document Processing · Human-in-the-Loop Systems
- **Verified stack**: TypeScript, React, Vite, Astro, Tailwind CSS, Python (FastAPI), WebGPU / WASM in-browser AI (`@mlc-ai/web-llm`, `wllama`, `@xenova/transformers`), Playwright, `axe-core`, GitHub Actions (CI, CodeQL, security audits)
- **Method & AI transparency**: Self-taught builder working iteratively with AI coding assistants for scaffolding and exploration, while retaining human responsibility for problem framing, architecture, privacy boundaries, automated testing, accessibility checks and factual verification.

---

## Links

[LinkedIn](https://www.linkedin.com/in/mohcine-hmimou-6b7a8394) · [CrohnApp](https://crohnapp.com) · [AIDUSIA Studio](https://aidusia-studio.vercel.app) · [OncoAtlas Digestive](https://oncohack.vercel.app) · [FLORE](https://florequest.vercel.app/) · [Version française](./README.fr.md)
