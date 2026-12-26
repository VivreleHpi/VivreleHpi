[English](./README.md) · Français

# Mohcine Hmimou

*Développeur autodidacte & Fonctionnaire · IA appliquée · Santé numérique · Logiciels local-first · Privacy by Design*

Je conçois des applications web *local-first*, des outils d'intelligence artificielle exécutables dans le navigateur et des plateformes éducatives ouvertes — avec la confidentialité, l'accessibilité et une ingénierie vérifiable dès la conception.

---

## Projets publics sélectionnés

| Projet | Objet & preuves techniques | Catégorie, statut & limites clés |
| :--- | :--- | :--- |
| **[AIDUSIA Studio](https://aidusia-studio.vercel.app)** ([code](https://github.com/VivreleHpi/aidusia-studio)) *(2026)* | **Studio d'IA local-first dans le navigateur** — Ollama en local, inférence navigateur WebGPU (`@mlc-ai/web-llm`), CPU/WASM GGUF (`wllama`) et fournisseurs cloud BYOK sans compte ni télémétrie. Mode benchmark intégré (latence, TTFT, débit, export Markdown). Open source (AGPL-3.0) avec `PRIVACY.md` et `SECURITY.md`. Workflows GitHub Actions CI, CodeQL et sécurité configurés ; scripts Playwright E2E desktop/mobile et `axe-core` — contrôles automatisés, pas une certification de conformité. | **Outil public · Actif (v0.2.1).** L'inférence navigateur dépend du GPU/RAM ; les appels cloud/proxy restent soumis aux conditions des fournisseurs ; les petits modèles locaux peuvent commettre des erreurs. Les contrôles automatisés ne constituent pas une certification de conformité externe. |
| **[CrohnApp](https://crohnapp.com)** ([documentation publique](https://github.com/VivreleHpi/crohnapp-docs)) *(2025–2026)* | **Carnet personnel local-first pour la maladie de Crohn** — PWA React/TypeScript avec coffre local chiffré (carnet + espace photos séparé), usage hors ligne, synthèse PDF pour consultation et exports CSV/JSON/PNG/sauvegardes chiffrées. Sans IA et sans synchronisation distante. Appuyé sur un dépôt public de transparence (flux de données, registre RGPD, analyse de risques sécurité, limites réglementaires et journal des changements). | **Carnet descriptif personnel · Bêta publique (v1.3.5 ; code privé, documentation publique).** Actuellement non certifié comme dispositif médical et non validé cliniquement ; calcul HBI suspendu depuis la v1.2.6 en attente de relecture médicale/réglementaire ; pas d'étude clinique. |
| **[OncoAtlas Digestive](https://oncohack.vercel.app)** *(2026)* | **Atlas pédagogique interactif du cancer colorectal** — plateforme web Vite en 6 chapitres visuels (de l'organe 1× à l'ADN 2 500×), 17 repères cliquables, film documentaire 1 min 25, quiz adaptatif et 14 flashcards. Zéro collecte de données ; transcription FR/EN ; 23 sources scientifiques et de santé publique DOI/PMID vérifiées (INCa, NCI SEER, Santé publique France, IARC GLOBOCAN). | **Projet pédagogique · En ligne (CanDig'Hathon 2027).** Vulgarisation pédagogique uniquement ; ni outil de diagnostic ni recommandation thérapeutique ; illustrations pédagogiques IA explicitement signalées comme non cliniques. |
| **[FLORE — Odyssée Intestinale](https://florequest.vercel.app/)** *(2026)* | **Jeu web 3D éducatif sur le système digestif et les MICI** — aventure interactive React + Three.js en 3 chapitres et 10 missions explorant le microbiote, l'inflammation (MICI) et le quotidien digestif. | **Projet pédagogique · En ligne (code privé).** Jeu de vulgarisation uniquement ; ni conseil médical ni outil de diagnostic ; interface en français. |
| **[Assemblée nationale — Parcours CM2](https://depute-junior-cm2.vercel.app)** ([code](https://github.com/VivreleHpi/assemblercm2)) *(2026)* | **Plateforme d'éducation civique accessible (9–11 ans)** — site Astro + Tailwind 100 % statique : 12 étapes, 36 questions de quiz, lecture audio, police auto-hébergée *Atkinson Hyperlegible* et médias AVIF/WebP Wikimedia Commons. Inclut des scripts de tests unitaires et Playwright/`axe-core` ; déployé sur Vercel et [GitHub Pages](https://vivrelehpi.github.io/assemblercm2/). | **Projet pédagogique · Finalisé (v2.0.0).** Centré sur le programme français de Cycle 3 (CM2) ; volontairement sans compte élève. Les contrôles automatisés `axe-core` ne constituent pas une certification WCAG/RGAA externe. |
| **[Tableau Périodique Interactif](https://tableau-periodique.vercel.app)** ([code](https://github.com/VivreleHpi/Tableau.Periodique.io)) *(2025)* | **Outil web de chimie sans dépendance** — tableau périodique interactif en HTML, CSS et JavaScript natifs avec catégories d'éléments et exploration par score. | **Projet pédagogique · Version fondatrice stable.** Documentation minimale ; absence de tests automatisés. |

---

## Démonstrations visuelles

<details>
<summary>Voir les captures authentiques des projets publics (dépliable pour préserver la sobriété du profil)</summary>

**AIDUSIA Studio — parcours complet**
![AIDUSIA Studio : parcours complet du studio d'IA locale et navigateur](https://raw.githubusercontent.com/VivreleHpi/aidusia-studio/main/docs/demo.gif)

**CrohnApp — Parcours ordinateur (enregistré sur données fictives, v1.2.7)**
![Parcours ordinateur de CrohnApp sur profil fictif](https://raw.githubusercontent.com/VivreleHpi/crohnapp-docs/master/docs/assets/tutorial-desktop.gif)

**Assemblée nationale — Parcours CM2 (Éducation civique, Cycle 3)**
![Aperçu d'Assemblée nationale Parcours CM2](https://raw.githubusercontent.com/VivreleHpi/assemblercm2/main/public/og/og-default.jpg)

</details>

---

## R&D expérimentale privée

- **CrohnApp Pro** — *Projet expérimental privé explorant le traitement de documents cliniques respectueux de la confidentialité, la traçabilité de l'information et la fiabilité logicielle dans les maladies inflammatoires chroniques de l'intestin.* (Strictement privé ; actuellement non certifié comme dispositif médical et non validé cliniquement.)

---

## Formation continue & apprentissage

- **Certificat obtenu vérifié** — European Crohn's and Colitis Organisation (ECCO) : *e-Course on Extremes of Body Mass Index in IBD* (décembre 2026).
- **Apprentissage continu & plateformes** — MOOC et formations techniques/scientifiques en autonomie sur OpenClassrooms, Coursera, LinkedIn Learning, Amazon et ECCO.
- **Méthode d'apprentissage** — Synthèse de documentation scientifique (dont NotebookLM), MOOC, prototypage pratique et développement assisté par IA avec relecture humaine.

---

## Domaines techniques et méthode

- **Domaines** : IA appliquée · IA locale et navigateur (WebGPU / WASM) · Santé numérique · Applications *local-first* · *Privacy by Design* · Accessibilité · Évaluation de l'IA · Fiabilité logicielle · Technologies éducatives · Traitement documentaire clinique · Systèmes *human-in-the-loop*
- **Stack vérifiée** : TypeScript, React, Vite, Astro, Tailwind CSS, Three.js, Python (FastAPI), `@mlc-ai/web-llm`, `wllama`, `@xenova/transformers`, Playwright, `axe-core`, GitHub Actions (CI, analyse statique CodeQL, contrôles de sécurité)
- **Méthode et transparence IA** : Développeur autodidacte travaillant de manière itérative avec des assistants IA de programmation pour l'exploration et le prototypage, tout en assurant la responsabilité humaine sur la définition du problème, l'architecture, les frontières de confidentialité, les tests automatisés, l'accessibilité et la vérification factuelle.

---

## Liens et avertissement général

[LinkedIn](https://www.linkedin.com/in/mohcine-hmimou-6b7a8394) · [AIDUSIA Studio](https://aidusia-studio.vercel.app) · [CrohnApp](https://crohnapp.com) · [OncoAtlas Digestive](https://oncohack.vercel.app) · [FLORE](https://florequest.vercel.app/) · [English](./README.md)

<sub>Développeur autodidacte et fonctionnaire. L'ensemble des projets présentés ici sont réalisés sur mon temps personnel, indépendamment de mon activité professionnelle. Les projets pédagogiques sont destinés exclusivement à l'information et à l'apprentissage, CrohnApp est actuellement présenté comme un carnet descriptif personnel, et CrohnApp Pro est un projet de R&D expérimentale privé ; aucun de ces projets n'est actuellement certifié comme dispositif médical, validé cliniquement, ni destiné au diagnostic ou à la recommandation thérapeutique.</sub>
