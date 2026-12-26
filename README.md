English · [Français](./README.fr.md)

# Mohcine Hmimou

*Self-taught Developer & Civil Servant · Applied AI · Digital Health · Local-first Software · Privacy by Design*

Building local-first web applications, browser-native AI tools and open educational platforms — with privacy, accessibility and verifiable engineering by design.

---

## Selected Public Projects

| Project | Focus & Technical Evidence | Category, Status & Key Limits |
| :--- | :--- | :--- |
| **[AIDUSIA Studio](https://aidusia-studio.vercel.app)** ([code](https://github.com/VivreleHpi/aidusia-studio)) *(2026)* | **Local-first AI studio in the browser** — local Ollama, WebGPU (`@mlc-ai/web-llm`), CPU/WASM GGUF (`wllama`) and BYOK cloud providers without accounts or telemetry. Includes side-by-side benchmark mode (latency, TTFT, throughput, Markdown export). Open source (AGPL-3.0) with `PRIVACY.md` and `SECURITY.md`. GitHub Actions CI, CodeQL and security workflows configured; Playwright desktop/mobile E2E and `axe-core` scripts — automated checks, not a compliance certification. | **Public tool · Active (v0.2.1).** Browser inference depends on device GPU/RAM; cloud/proxy calls remain subject to provider terms; small local models can make mistakes. Automated checks are not an external compliance certification. |
| **[CrohnApp](https://crohnapp.com)** ([public docs](https://github.com/VivreleHpi/crohnapp-docs)) *(2025–2026)* | **Local-first personal Crohn's diary** — React/TypeScript PWA with encrypted local storage (diary + separate photo vault), offline use, PDF consultation summaries and CSV/JSON/PNG/encrypted backup exports. No AI and no remote sync. Backed by a public transparency repo (data-flow diagram, GDPR register, security risk analysis, regulatory boundaries and release changelog). | **Personal descriptive diary · Public beta (v1.3.5; source private, docs public).** Currently not certified as a medical device and not clinically validated; HBI score suspended since v1.2.6 pending clinical/regulatory review; no clinical trial. |
| **[OncoAtlas Digestive](https://oncohack.vercel.app)** *(2026)* | **Interactive colorectal cancer educational atlas** — Vite web platform spanning 6 visual chapters (1× organ to 2,500× DNA), 17 clickable hotspots, a 1 min 25 documentary film, adaptive quiz and 14 flashcards. Zero data collection; bilingual FR/EN transcription; cites 23 verified DOI/PMID scientific and public-health sources (INCa, NCI SEER, Santé publique France, IARC GLOBOCAN). | **Educational project · Live web release (CanDig'Hathon 2027).** Educational popularization only; not a diagnostic or therapeutic tool; AI-generated pedagogical illustrations explicitly disclosed as non-clinical. |
| **[FLORE — Odyssée Intestinale](https://florequest.vercel.app/)** *(2026)* | **3D digestive & IBD educational game** — browser-based React + Three.js interactive adventure across 3 chapters and 10 missions exploring the gut microbiome, IBD inflammation and daily digestive life. | **Educational project · Live web release (source private).** Educational popularization game only; not medical advice or a diagnostic tool; French-language interface. |
| **[Assemblée nationale — Parcours CM2](https://depute-junior-cm2.vercel.app)** ([code](https://github.com/VivreleHpi/assemblercm2)) *(2026)* | **Accessible civic-education platform (ages 9–11)** — 100% static Astro + Tailwind site with 12 lessons, 36 quiz questions, audio reading, self-hosted *Atkinson Hyperlegible* typography and responsive AVIF/WebP Wikimedia Commons media. Includes unit test and Playwright/`axe-core` accessibility check scripts; deployed on Vercel and [GitHub Pages](https://vivrelehpi.github.io/assemblercm2/). | **Educational project · Complete (v2.0.0).** Focused on French Cycle 3 curriculum (CM2); no student accounts by design. Automated `axe-core` checks do not constitute an external WCAG/RGAA certification. |
| **[Tableau Périodique Interactif](https://tableau-periodique.vercel.app)** ([code](https://github.com/VivreleHpi/Tableau.Periodique.io)) *(2025)* | **Zero-dependency chemistry web tool** — vanilla HTML, CSS and JavaScript interactive periodic table with element categories and score-based exploration. | **Educational project · Stable early release.** Minimal documentation; no automated test suite. |

---

## Visual Demos

<details>
<summary>View authentic captures from public projects (expandable to keep the profile concise)</summary>

**AIDUSIA Studio — full walkthrough**
![AIDUSIA Studio: full walkthrough of the local and browser AI studio](https://raw.githubusercontent.com/VivreleHpi/aidusia-studio/main/docs/demo.gif)

**CrohnApp — Desktop walkthrough (recorded on fictional data, v1.2.7)**
![CrohnApp desktop walkthrough on a fictional profile](https://raw.githubusercontent.com/VivreleHpi/crohnapp-docs/master/docs/assets/tutorial-desktop.gif)

**Assemblée nationale — Parcours CM2 (Civic Education, Cycle 3)**
![Assemblée nationale Parcours CM2 overview](https://raw.githubusercontent.com/VivreleHpi/assemblercm2/main/public/og/og-default.jpg)

</details>

---

## Private Experimental R&D

- **CrohnApp Pro** — *Private experimental project exploring privacy-preserving clinical document processing, information traceability and software reliability in inflammatory bowel disease.* (Strictly private; currently not certified as a medical device and not clinically validated.)

---

## Learning & Continuing Education

- **Verified certificate obtained** — European Crohn's and Colitis Organisation (ECCO): *e-Course on Extremes of Body Mass Index in IBD* (December 2026).
- **Continuing learning & platforms** — Self-directed MOOCs and technical/scientific coursework across OpenClassrooms, Coursera, LinkedIn Learning, Amazon and ECCO.
- **Learning method** — Scientific documentation synthesis (including NotebookLM), MOOCs, hands-on prototyping and AI-assisted development with human review.

---

## Technical Focus & Engineering Approach

- **Domains**: Applied AI · Local & Browser AI (WebGPU / WASM) · Digital Health · Local-First Applications · Privacy by Design · Accessibility · AI Evaluation · Software Reliability · Educational Technology · Clinical Document Processing · Human-in-the-Loop Systems
- **Verified stack**: TypeScript, React, Vite, Astro, Tailwind CSS, Three.js, Python (FastAPI), `@mlc-ai/web-llm`, `wllama`, `@xenova/transformers`, Playwright, `axe-core`, GitHub Actions (CI, CodeQL static analysis, security checks)
- **Method & AI transparency**: Self-taught developer working iteratively with AI coding assistants for exploration and scaffolding, while retaining human responsibility for problem framing, architecture, privacy boundaries, automated testing, accessibility checks and factual verification.

---

## Links & General Notice

[LinkedIn](https://www.linkedin.com/in/mohcine-hmimou-6b7a8394) · [AIDUSIA Studio](https://aidusia-studio.vercel.app) · [CrohnApp](https://crohnapp.com) · [OncoAtlas Digestive](https://oncohack.vercel.app) · [FLORE](https://florequest.vercel.app/) · [Français](./README.fr.md)

<sub>Self-taught developer and civil servant. All projects presented here are developed in my personal time, independently of my professional activity. Educational projects are intended solely for public learning, CrohnApp is currently presented as a descriptive personal diary, and CrohnApp Pro is a private experimental R&D project; none of these projects are currently certified as a medical device, clinically validated, or intended as diagnostic or therapeutic tools.</sub>
