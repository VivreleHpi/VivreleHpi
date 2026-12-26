# Mohcine Hmimou

*Développeur indépendant · IA appliquée · Santé numérique · Technologie centrée sur l'humain*

J'explore comment les logiciels *local-first*, l'intelligence artificielle appliquée et une ingénierie transparente peuvent aider les patients, les apprenants et les développeurs — avec la confidentialité et la clarté dès la conception.

> Développeur indépendant autodidacte et fonctionnaire. L'ensemble des projets présentés ici sont conçus sur mon temps personnel, indépendamment de mon activité professionnelle. Je ne suis ni médecin ni titulaire d'un doctorat ; les projets liés à la santé sont des outils personnels descriptifs ou pédagogiques, jamais des dispositifs médicaux certifiés ni des systèmes de diagnostic.

---

## Projets publics sélectionnés

| Projet | Problème traité | Approche technique | Preuves vérifiables | Statut | Limites |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[CrohnApp](https://crohnapp.com)** ([documentation publique](https://github.com/VivreleHpi/crohnapp-docs)) | Les personnes vivant avec la maladie de Crohn ont besoin d'un carnet privé, utilisable hors ligne, pour suivre symptômes, selles et traitements et préparer leurs consultations. | PWA React/TypeScript *local-first* avec coffre local chiffré (carnet + espace photos séparé), exports PDF/CSV/JSON/PNG, sans IA et sans synchronisation distante. | Application en ligne (v1.3.5) + dépôt public de transparence (`crohnapp-docs` : journal des mises à jour, notes de maintenance, gestion des dépendances, sécurité et 13 documents RGPD/réglementaires `compliance/`). | Bêta publique (code privé ; documentation publique) | Carnet personnel descriptif uniquement ; non revendiqué comme dispositif médical ; calcul HBI suspendu depuis la v1.2.6 ; pas d'étude clinique. |
| **[AIDUSIA Studio](https://aidusia-studio.vercel.app)** ([code](https://github.com/VivreleHpi/aidusia-studio)) | Tester et comparer des modèles d'IA locaux et cloud depuis le navigateur sans compte, sans télémétrie et en gardant le contrôle de ses clés API. | Studio navigateur React/TypeScript compatible Ollama (local), WebGPU et wllama/GGUF sur l'appareil, et fournisseurs cloud BYOK, avec mode benchmark et export Markdown. | Open source (AGPL-3.0), 100+ commits, 5 workflows GitHub Actions (CI, CodeQL, Security, Dependabot), tests E2E Playwright desktop/mobile & accessibilité `axe-core`, `PRIVACY.md`. | Actif (v0.2.1) | L'inférence navigateur dépend du GPU/RAM ; les appels cloud/proxy restent soumis aux conditions des fournisseurs ; les petits modèles peuvent commettre des erreurs. |
| **[OncoAtlas Digestive](https://oncohack.vercel.app)** | La participation au dépistage du cancer colorectal reste insuffisante (30,7 % en France), en partie faute de supports visuels clairs sur les mécanismes biologiques. | Atlas web interactif Vite : 6 chapitres visuels (de l'organe 1× à l'ADN 2 500×), 17 repères cliquables, film documentaire 1 min 25, quiz adaptatif, 14 flashcards illustrées, zéro collecte de données. | Plateforme en ligne avec transcription FR/EN et 23 sources scientifiques DOI/PMID vérifiées (INCa, NCI SEER, Santé publique France, IARC GLOBOCAN). | En ligne (CanDig'Hathon 2027) | Vulgarisation pédagogique uniquement ; ni outil de diagnostic ni recommandation thérapeutique ; illustrations pédagogiques IA explicitement signalées comme non cliniques. |
| **[FLORE — Odyssée Intestinale](https://florequest.vercel.app/)** | Rendre compréhensibles le microbiote intestinal, l'inflammation (MICI) et leurs effets digestifs au quotidien par l'exploration interactive plutôt que par des textes abstraits. | Jeu d'aventure 3D éducatif dans le navigateur en React et Three.js : 3 chapitres et 10 missions à travers le duodénum, l'iléon et le côlon. | Jeu web 3D en ligne sur Vercel (`FLORE par CrohnApp`). | En ligne (code privé) | Jeu de vulgarisation scientifique uniquement ; ni avis médical ni outil de diagnostic ; interface en français. |
| **[Assemblée nationale — Parcours CM2](https://depute-junior-cm2.vercel.app)** ([code](https://github.com/VivreleHpi/assemblercm2)) | Offrir aux élèves de Cycle 3 (9–11 ans) un parcours civique gratuit, sans publicité et accessible pour comprendre l'Assemblée nationale, la Constitution et le vote des lois. | Site statique Astro + Tailwind multi-pages, police auto-hébergée *Atkinson Hyperlegible*, images AVIF/WebP Wikimedia Commons, 12 étapes, 36 questions de quiz, lecture audio. | En ligne sur Vercel & GitHub Pages, tests unitaires + Playwright E2E + accessibilité `axe-core`, 217 fichiers structurés. | Finalisé (v2.0.0) | Centré sur le programme français de Cycle 3 (CM2) ; volontairement sans compte élève. |
| **[Tableau Périodique Interactif](https://tableau-periodique.vercel.app)** ([code](https://github.com/VivreleHpi/Tableau.Periodique.io)) | Disposer d'un outil léger, sans dépendance externe, pour découvrir les éléments chimiques de façon interactive. | Application HTML/CSS/JavaScript natif avec catégories d'éléments et exploration ludique. | 46 commits, déployé en ligne sur Vercel. | Stable / projet fondateur | Premier projet d'apprentissage ; documentation minimale et absence de tests automatisés. |

---

## R&D privée

- **CrohnApp Pro** — *Projet expérimental privé explorant le traitement de documents cliniques respectueux de la confidentialité, la traçabilité de l'information et la fiabilité logicielle dans les maladies inflammatoires chroniques de l'intestin.* (Strictement privé ; non certifié comme dispositif médical et non validé cliniquement.)

---

## Domaines techniques et méthode

- **Domaines clés** : IA appliquée · Santé numérique · Applications *local-first* · *Privacy by Design* · Technologie centrée sur l'humain · Accessibilité · Évaluation de l'IA · Fiabilité logicielle · Technologies éducatives · Traitement documentaire clinique · Systèmes *human-in-the-loop*
- **Stack vérifiée** : TypeScript, React, Vite, Astro, Tailwind CSS, Python (FastAPI), IA navigateur WebGPU / WASM (`@mlc-ai/web-llm`, `wllama`, `@xenova/transformers`), Playwright, `axe-core`, GitHub Actions (CI, CodeQL, audits de sécurité)
- **Méthode et transparence IA** : Développeur autodidacte travaillant de manière itérative avec des assistants IA de programmation pour l'exploration et le prototypage, tout en assurant la responsabilité humaine sur la définition du problème, l'architecture, les frontières de confidentialité, les tests automatisés, l'accessibilité et la vérification factuelle.

---

## Liens

[LinkedIn](https://www.linkedin.com/in/mohcine-hmimou-6b7a8394) · [CrohnApp](https://crohnapp.com) · [AIDUSIA Studio](https://aidusia-studio.vercel.app) · [OncoAtlas Digestive](https://oncohack.vercel.app) · [FLORE](https://florequest.vercel.app/) · [English version](./README.md)
