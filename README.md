# VentureLense

![GitHub stars](https://img.shields.io/github/stars/Shiv24angi/VentureLense?style=for-the-badge&logo=github) ![GitHub forks](https://img.shields.io/github/forks/Shiv24angi/VentureLense?style=for-the-badge&logo=github) ![GitHub issues](https://img.shields.io/github/issues/Shiv24angi/VentureLense?style=for-the-badge&logo=github) ![Last commit](https://img.shields.io/github/last-commit/Shiv24angi/VentureLense?style=for-the-badge&logo=github)

## 📑 Table of Contents

- [Description](#description)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
- [Environment Variables](#environment-variables)
- [Key Dependencies](#key-dependencies)
- [Available Scripts](#available-scripts)
- [Project Structure](#project-structure)
- [Development Setup](#development-setup)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contributors](#contributors)
- [Contributing](#contributing)

## 📝 Description

Multi-agent AI platform for business idea evaluation and strategic decision-making, powered by six specialized agents, FastAPI, structured outputs and Supabase.

## 🛠️ Tech Stack

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

**Notable libraries:** Framer Motion, Radix UI, Uvicorn, pytest

## 🏗️ Architecture

A high-level view of how the main pieces fit together:

```mermaid
flowchart TD
    User["👤 User / Browser"]
    FE["🖼️ React Frontend"]
    User --> FE
    API["⚙️ FastAPI"]
    FE --> API
    BAAS["🔥 Supabase"]
    API --> BAAS
```

## ⚡ Quick Start

```bash

# 1. Clone the repository
git clone https://github.com/Shiv24angi/VentureLense.git

# 2. Install dependencies
npm install

# 3. Configure environment
cp .env.example .env   # then fill in the values

# 4. Start the dev server
npm run dev
```

## 🔑 Environment Variables

The following environment variables are required (see `.env.example`):

```bash
PORT=
HOST=
ENVIRONMENT=
GEMINI_API_KEY=
GEMINI_MODEL=
SUPABASE_URL=
SUPABASE_ANON_KEY=
AGENT6_API_BASE=
AGENT1_API_BASE=
AGENT_RESEARCH_API_BASE=
```

## 📦 Key Dependencies

```
@radix-ui/react-slot: ^1.3.3
@supabase/supabase-js: ^2.116.0
@tailwindcss/vite: ^4.1.14
class-variance-authority: ^0.7.1
clsx: ^2.1.1
framer-motion: ^13.2.0
lenis: ^1.3.26
lucide-react: ^0.468.0
next-themes: ^0.4.6
radix-ui: ^1.6.7
react: ^18.3.1
react-dom: ^18.3.1
react-router-dom: ^7.18.5
sonner: ^2.0.8
tailwind-merge: ^3.6.0
```

## 🚀 Available Scripts

- **dev** — `npm run dev`
- **build** — `npm run build`
- **preview** — `npm run preview`

## 📁 Project Structure

```
.
├── Agent-2
│   └── backend
│       ├── .env.example
│       ├── AGENT3_HANDOFF_GUIDE.md
│       ├── __init__.py
│       ├── app
│       │   ├── __init__.py
│       │   ├── api
│       │   │   ├── __init__.py
│       │   │   └── routes.py
│       │   └── main.py
│       ├── models
│       │   ├── input_schemas.py
│       │   └── output_schemas.py
│       ├── normalization
│       │   ├── __init__.py
│       │   ├── conflict_resolver.py
│       │   ├── data_validator.py
│       │   ├── duplicate_detector.py
│       │   ├── field_normalizer.py
│       │   └── provenance_tracker.py
│       ├── requirements.txt
│       ├── services
│       │   ├── __init__.py
│       │   ├── agent6_fetcher.py
│       │   ├── llm_harmonizer.py
│       │   ├── normalization_service.py
│       │   ├── storage_service.py
│       │   └── supabase_client.py
│       ├── storage
│       │   └── normalized_outputs
│       │       ├── eval_ecoverse_01_20261116_102436.json
│       │       ├── eval_mynt_seed_20261116_102425.json
│       │       ├── index.json
│       │       ├── latest.json
│       │       ├── latest_eval_ecoverse_01.json
│       │       ├── latest_eval_mynt_seed.json
│       │       ├── latest_test_analysis_101.json
│       │       ├── test_analysis_101_20261114_113617.json
│       │       ├── test_analysis_101_20261114_113646.json
│       │       └── test_analysis_101_20261116_102220.json
│       └── tests
│           ├── __init__.py
│           └── test_normalization.py
├── Agent-3
│   └── backend
│       ├── __init__.py
│       ├── app
│       │   ├── __init__.py
│       │   ├── api
│       │   │   ├── __init__.py
│       │   │   └── routes.py
│       │   └── main.py
│       ├── models
│       │   ├── __init__.py
│       │   └── scoring_models.py
│       ├── requirements.txt
│       ├── scoring
│       │   ├── __init__.py
│       │   ├── engine.py
│       │   ├── financial_scorer.py
│       │   ├── market_scorer.py
│       │   ├── product_scorer.py
│       │   ├── risk_scorer.py
│       │   ├── team_scorer.py
│       │   └── traction_scorer.py
│       ├── services
│       │   ├── __init__.py
│       │   ├── agent2_client.py
│       │   ├── storage_service.py
│       │   └── supabase_client.py
│       └── tests
│           └── test_scoring.py
├── Agent-4
│   └── backend
│       ├── __init__.py
│       ├── app
│       │   ├── __init__.py
│       │   ├── api
│       │   │   ├── __init__.py
│       │   │   └── routes.py
│       │   └── main.py
│       ├── generator
│       │   ├── __init__.py
│       │   ├── engine.py
│       │   ├── insights_generator.py
│       │   ├── questions_generator.py
│       │   └── thesis_generator.py
│       ├── models
│       │   ├── __init__.py
│       │   └── recommendation_models.py
│       ├── requirements.txt
│       ├── services
│       │   ├── __init__.py
│       │   ├── agent3_client.py
│       │   ├── storage_service.py
│       │   └── supabase_client.py
│       └── tests
│           └── test_recommendations.py
├── Agent-6
│   └── backend
│       ├── AGENT2_INTEGRATION_GUIDE.md
│       ├── Dockerfile
│       ├── Procfile
│       ├── app
│       │   └── main.py
│       ├── models
│       │   ├── analysis_model.py
│       │   └── github_model.py
│       ├── render.yaml
│       ├── requirements.txt
│       ├── routes
│       │   └── github.py
│       ├── services
│       │   ├── agent6
│       │   │   ├── analyzers.py
│       │   │   ├── chunker.py
│       │   │   ├── code_reader.py
│       │   │   ├── evidence_validator.py
│       │   │   ├── file_selector.py
│       │   │   ├── graph.py
│       │   │   ├── nodes.py
│       │   │   ├── state.py
│       │   │   └── storage.py
│       │   ├── agent6_service.py
│       │   ├── analysis_service.py
│       │   ├── codebase_service.py
│       │   ├── github_service.py
│       │   └── llm_service.py
│       ├── storage
│       │   └── agent6_outputs
│       │       ├── Shiv24angi_EcoVerse_20260905_202718.json
│       │       ├── Shiv24angi_EcoVerse_20260905_214323.json
│       │       ├── index.json
│       │       ├── latest.json
│       │       └── latest_Shiv24angi_EcoVerse.json
│       ├── test_agent2_consumer.py
│       ├── test_agent6.py
│       ├── test_chunker.py
│       └── test_models.py
├── Agent-Research
│   └── backend
│       ├── .env.example
│       ├── app
│       │   ├── __init__.py
│       │   ├── api
│       │   │   ├── __init__.py
│       │   │   └── routes.py
│       │   └── main.py
│       ├── crawler
│       │   ├── __init__.py
│       │   ├── crawler_engine.py
│       │   ├── fetcher.py
│       │   ├── parser.py
│       │   └── robots.py
│       ├── requirements.txt
│       ├── schemas
│       │   ├── __init__.py
│       │   ├── competitor_schemas.py
│       │   ├── diligence_schemas.py
│       │   ├── financial_schemas.py
│       │   ├── market_schemas.py
│       │   ├── news_schemas.py
│       │   └── research_schemas.py
│       ├── search
│       │   ├── __init__.py
│       │   └── search_provider.py
│       ├── services
│       │   ├── __init__.py
│       │   ├── competitor_service.py
│       │   ├── diligence_service.py
│       │   ├── evidence_validator.py
│       │   ├── financial_service.py
│       │   ├── llm_client.py
│       │   ├── market_research_service.py
│       │   ├── news_service.py
│       │   ├── research_service.py
│       │   └── supabase_client.py
│       └── tests
│           ├── conftest.py
│           ├── test_api.py
│           ├── test_competitor_research.py
│           ├── test_crawler.py
│           ├── test_financial_research.py
│           ├── test_full_diligence.py
│           ├── test_market_research.py
│           ├── test_news_research.py
│           └── test_validator.py
├── Agent1
│   └── Agent_1
│       └── backend
│           ├── app
│           │   ├── __init__.py
│           │   ├── api
│           │   │   └── ...
│           │   ├── chains
│           │   │   └── ...
│           │   ├── graph
│           │   │   └── ...
│           │   ├── llm
│           │   │   └── ...
│           │   ├── main.py
│           │   ├── parsers
│           │   │   └── ...
│           │   ├── prompts
│           │   │   └── ...
│           │   ├── schemas
│           │   │   └── ...
│           │   └── services
│           │       └── ...
│           ├── requirements.txt
│           └── tests
│               ├── __init__.py
│               ├── agent1_output.json
│               ├── test_agent.py
│               ├── test_chain.py
│               ├── test_graph.py
│               ├── test_llm.py
│               ├── test_multi_upload.py
│               ├── test_parsers.py
│               └── test_schema.py
├── FINAL_PROJECT_REPORT_SUMMARY.txt
├── Major_frontend
│   ├── .env.example
│   ├── assets
│   │   ├── index-BfREenjx.css
│   │   ├── index-DI5Ex74p.js
│   │   ├── index-DJ99s8vs.js
│   │   └── index-HzAAGy3C.css
│   ├── components.json
│   ├── index.html
│   ├── index.source.html
│   ├── package.json
│   ├── src
│   │   ├── App.tsx
│   │   ├── components
│   │   │   ├── Agent1DiligenceView.tsx
│   │   │   ├── Agent6DiligenceView.tsx
│   │   │   ├── AnalysisDimensionsSection.tsx
│   │   │   ├── BackedBySection.tsx
│   │   │   ├── BrandMarquee.tsx
│   │   │   ├── ComparisonSection.tsx
│   │   │   ├── CtaSection.tsx
│   │   │   ├── DashboardTourModal.tsx
│   │   │   ├── ErrorBoundary.tsx
│   │   │   ├── EvidenceRagSection.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── HeroSection.tsx
│   │   │   ├── HowItWorksSection.tsx
│   │   │   ├── InfoSection.tsx
│   │   │   ├── InputsSection.tsx
│   │   │   ├── InvestmentScoreSection.tsx
│   │   │   ├── InvestorWorkflowSection.tsx
│   │   │   ├── LogoIcon.tsx
│   │   │   ├── MultiAgentSection.tsx
│   │   │   ├── Navbar.tsx
│   │   │   ├── PillButton.tsx
│   │   │   ├── UseCasesSection.tsx
│   │   │   ├── WalletSection.tsx
│   │   │   └── ui
│   │   │       ├── alert-1.tsx
│   │   │       ├── animated-3d-card.tsx
│   │   │       ├── button-1.tsx
│   │   │       ├── button.tsx
│   │   │       ├── card-7.tsx
│   │   │       ├── demo.tsx
│   │   │       ├── sign-in-page.tsx
│   │   │       └── sonner.tsx
│   │   ├── constants.ts
│   │   ├── contexts
│   │   │   └── AuthContext.tsx
│   │   ├── index.css
│   │   ├── lib
│   │   │   ├── scroll.ts
│   │   │   └── utils.ts
│   │   ├── main.tsx
│   │   ├── pages
│   │   │   ├── AuthPage.tsx
│   │   │   ├── DashboardPage.tsx
│   │   │   ├── EcosystemPage.tsx
│   │   │   ├── HelpPage.tsx
│   │   │   ├── HomePage.tsx
│   │   │   ├── NetworkPage.tsx
│   │   │   ├── NewAnalysisModePage.tsx
│   │   │   ├── NewsPage.tsx
│   │   │   ├── ProcessingPage.tsx
│   │   │   ├── ProjectInputPage.tsx
│   │   │   ├── RewardsPage.tsx
│   │   │   ├── StartupInputPage.tsx
│   │   │   └── WalletPage.tsx
│   │   ├── services
│   │   │   ├── agent1Service.ts
│   │   │   ├── agent2Service.ts
│   │   │   ├── agent3Service.ts
│   │   │   ├── agent4Service.ts
│   │   │   ├── agent6Service.ts
│   │   │   ├── aiChatService.ts
│   │   │   ├── analysisStorage.ts
│   │   │   ├── exportReportService.ts
│   │   │   ├── normalizationEngine.ts
│   │   │   ├── recommendationEngine.ts
│   │   │   ├── researchService.ts
│   │   │   ├── scoringEngine.ts
│   │   │   ├── supabaseService.ts
│   │   │   └── tavilyService.ts
│   │   ├── shared
│   │   │   ├── components
│   │   │   │   ├── PresetHashRouter.tsx
│   │   │   │   └── PresetNavLink.tsx
│   │   │   └── preset-site-routing.ts
│   │   └── vite-env.d.ts
│   ├── tsconfig.json
│   ├── tsconfig.node.json
│   ├── vercel.json
│   └── vite.config.ts
├── dashboard
│   ├── app.js
│   ├── index.html
│   ├── mock_data.js
│   └── styles.css
└── supabase
    └── migrations
        ├── 20260913_init_venturelens.sql
        ├── 20260918_agent1_evaluations.sql
        ├── 20260925_external_research.sql
        ├── 20261001_agent2_normalized_profiles.sql
        ├── 20261015_agent3_evaluations.sql
        └── 20261020_agent4_recommendations.sql
```

## 🛠️ Development Setup

### Node.js / JavaScript
1. Install Node.js (v18+ recommended)
2. Install dependencies: `npm install` (or `yarn` / `pnpm install` / `bun install`)
3. Start the dev server: see the **Quick Start** above

### Python
1. Install Python (v3.10+ recommended)
2. `python -m venv venv && source venv/bin/activate`  (Windows: `venv\Scripts\activate`)
3. `pip install -r requirements.txt`

### Docker
1. `docker build -t my-app .`
2. `docker run -p 3000:3000 my-app`

## 🧪 Testing

This project uses **pytest** for testing.

```bash
pytest
```

## 🚢 Deployment

### Docker
```bash
docker build -t venturelense .
docker run -p 3000:3000 venturelense
```

### Vercel

This project is configured for [Vercel](https://vercel.com). Push to the connected branch or run `vercel` locally.

## 👥 Contributors

Thanks to everyone who has contributed to this project:

<p align="left">
<a href="https://github.com/vanshaggarwal27" title="vanshaggarwal27"><img src="https://avatars.githubusercontent.com/u/179246458?v=4&s=64" width="64" height="64" alt="vanshaggarwal27" style="border-radius:50%" /></a>
<a href="https://github.com/Shiv24angi" title="Shiv24angi"><img src="https://avatars.githubusercontent.com/u/138019914?v=4&s=64" width="64" height="64" alt="Shiv24angi" style="border-radius:50%" /></a>
</p>

[See the full list of contributors →](https://github.com/Shiv24angi/VentureLense/graphs/contributors)

## 👥 Contributing

Contributions are welcome! Here's the standard flow:

1. **Fork** the repository
2. **Clone** your fork: `git clone https://github.com/Shiv24angi/VentureLense.git`
3. **Branch**: `git checkout -b feature/your-feature`
4. **Commit**: `git commit -m 'feat: add some feature'`
5. **Push**: `git push origin feature/your-feature`
6. **Open** a pull request

Please follow the existing code style and include tests for new behavior where applicable.

---

<div align="center">

[![Made with ReadmeBuddy](https://img.shields.io/badge/Made%20with-ReadmeBuddy-8B5CFF?style=for-the-badge&logo=markdown&logoColor=white)](https://readmebuddy.com)

<sub>Generate beautiful READMEs in seconds → <a href="https://readmebuddy.com">readmebuddy.com</a></sub>

</div>
