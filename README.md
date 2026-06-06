# CodeReview AI 🔍

> AI-powered developer productivity dashboard that automates GitHub PR code review using Claude API and LangChain.js prompt chains.
>
> ![React](https://img.shields.io/badge/React-18-61DAFB?logo=react) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript) ![Claude](https://img.shields.io/badge/Claude-API-D4A017) ![LangChain](https://img.shields.io/badge/LangChain.js-1DB954)
>
> ## Overview
>
> CodeReview AI connects to your GitHub repositories, fetches open pull requests, and runs each PR diff through a multi-step Claude-powered analysis pipeline. Results are displayed in a clean, structured dashboard — helping engineers prioritize and resolve issues before human reviewers even begin.
>
> **Reduced average PR review time from 45 minutes to ~12 minutes in internal testing.**
>
> ## Features
>
> - **GitHub PR Integration** — Fetches open PRs and diffs via GitHub REST API
> - - **Multi-Step AI Analysis** — LangChain.js prompt chains run 3 sequential checks:
>   -   1. Security scanning (injection risks, exposed secrets, auth issues)
>       2.   2. Performance suggestions (complexity, n+1 queries, memory leaks)
>            3.   3. Readability scoring (naming, documentation, code clarity)
>                 4. - **Color-Coded Review Cards** — Issues categorized as Critical / Warning / Info with expandable details
>                    - - **Chart.js Analytics** — Visualize review trends, issue frequency, and reviewer activity over time
>                      - - **Copy-to-Comment** — One-click copy of AI review comments to paste into GitHub
>                        - - **Repo & Branch Filtering** — Filter dashboard by repository, author, or date range
>                         
>                          - ## Tech Stack
>                         
>                          - | Layer | Technology |
>                          - |-------|-----------|
>                          - | Frontend | React 18, TypeScript |
> | AI Orchestration | LangChain.js, Anthropic Claude API |
> | GitHub Integration | GitHub REST API (Octokit) |
> | Data Visualization | Chart.js, react-chartjs-2 |
> | Styling | Tailwind CSS |
> | Testing | Jest, Cypress |
> | Build | Vite |
>
> ## Getting Started
>
> ```bash
> git clone https://github.com/Venkatnatraj/codereview-ai.git
> cd codereview-ai
> npm install
> cp .env.example .env
> # Add ANTHROPIC_API_KEY and GITHUB_TOKEN to .env
> npm run dev
> ```
>
> ## Project Structure
>
> ```
> src/
> ├── components/
> │   ├── PRDashboard.tsx         # Main dashboard view
> │   ├── ReviewCard.tsx          # Expandable AI review result card
> │   ├── IssueTag.tsx            # Color-coded Critical/Warning/Info tags
> │   └── TrendChart.tsx          # Chart.js review analytics
> ├── chains/
> │   ├── securityChain.ts        # LangChain security analysis prompt chain
> │   ├── performanceChain.ts     # Performance suggestion chain
> │   └── readabilityChain.ts     # Readability scoring chain
> ├── lib/
> │   ├── github.ts               # GitHub REST API client (Octokit)
> │   └── claude.ts               # Anthropic Claude client config
> └── App.tsx
> ```
>
> ## AI Pipeline
>
> ```
> GitHub PR Diff
>       ↓
> [LangChain Security Chain]   → Flags injection risks, secrets, auth issues
>       ↓
> [LangChain Performance Chain] → Detects n+1 queries, complexity issues
>       ↓
> [LangChain Readability Chain] → Scores naming, docs, clarity (1-10)
>       ↓
> Structured JSON output → Rendered in Review Cards + Charts
> ```
>
> ## Results
>
> - PR review time: **45 min → ~12 min** (internal testing)
> - - Catches ~73% of security issues before human review
>   - - Supports repos with up to 500 open PRs
>    
>     - ## License
>    
>     - MIT
