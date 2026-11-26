<p align="center">
  <img
    src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;size=23&amp;pause=1100&amp;color=38BDF8&amp;center=true&amp;vCenter=true&amp;width=950&amp;lines=Full-Stack+Software+Engineer+%7C+AI+Engineer;Python+%7C+Go+%7C+React+%26+TypeScript;RAG+%7C+LLM+Evaluation+%7C+Reliable+Software+Systems"
    alt="Typing animation showing Favour Ututu's software engineering and AI engineering focus"
  />
</p><h1 align="center">Hi, I'm Favour Ututu 👋</h1><p align="center">
  <strong>Full-Stack Software Engineer | AI Engineer</strong><br />
  Building software products, reliable backend systems, and AI applications with measurable quality.
</p><p align="center">
  <a href="https://favourututu.com">Portfolio</a>
  •
  <a href="https://linkedin.com/in/favour-ututu">LinkedIn</a>
  •
  <a href="mailto:ututufavour7@gmail.com">Email</a>
  •
  <a href="https://github.com/faelic?tab=repositories">Repositories</a>
</p>👨🏽‍💻 About Me
I'm a software engineer working across frontend development, backend systems, and AI applications. I started in frontend engineering, and that experience still shapes how I build: I think about what people see, what happens when a request fails, and how the underlying system handles it.

At Flamong, I've contributed to Policy.ng, building public-facing features and administrative workflows for a civic-tech platform. My independent projects have taken me into financial transaction systems, blockchain integrations, and retrieval-augmented generation (RAG).

More recently, I've been working with Python to build and evaluate AI systems. That includes document preprocessing, retrieval pipelines, conversation-aware query rewriting, benchmark datasets, and human evaluation of LLM responses. I'm interested in how we measure whether an AI application actually works, diagnose its failures, and make improvements without introducing regressions.
Professional Work
Policy.ng — Frontend Developer Intern at Flamong
A civic-tech platform for discovering and understanding Nigerian policies through a public website and an authenticated administrative dashboard.
- Developed and maintained more than 10 public-facing and administrative modules, including policy discovery, AI-assisted policy Q&A, content management, moderation, officials directories, and subscriber management.
- Integrated more than 40 REST API endpoints using TanStack Query for caching, search, filtering, pagination, and session-aware workflows.
- Built reusable interface and form patterns with React Hook Form, Zod, Radix UI, and Tailwind CSS.
- Implemented responsive layouts, loading and empty states, confirmation dialogs, dark-mode support, and integration tests for three critical administrative workflows.
Stack: React · TypeScript · Vite · TanStack Query · Tailwind CSS · React Hook Form · Zod · Radix UI · Vitest
Selected Engineering Projects
Portfolio AI Assistant & RAG Evaluation Framework
An AI assistant that answers questions about my engineering experience, backed by a reproducible retrieval and response evaluation framework.
- Built a Python and FastAPI RAG application using LangChain, OpenAI APIs, and ChromaDB, with document preprocessing, heading-aware chunking, metadata extraction, embeddings, and vector retrieval.
- Implemented conversation-aware query rewriting to improve retrieval for follow-up questions.
- Created a 94-case evaluation dataset covering factual, held-out, conversational, and adversarial queries, with reference answers, evidence annotations, and expected response behaviour. Ran 140 model attempts across five evaluation rounds.
- Evaluated retrieval using MRR@k, section-based evidence coverage, and normalized quote coverage; verified top-10 ranking parity against Chroma across 33 stored embedding queries.
- Reviewed 28 development-set responses using human evaluation criteria for factual correctness, completeness, relevance, and uncertainty handling. Improved the strict-pass rate from 78.6% (22/28) to 96.4% (27/28) through iterative fixes and regression testing.
Stack: Python · FastAPI · LangChain · OpenAI API · ChromaDB

Engineering focus: RAG · LLM evaluation · Information retrieval · Benchmark design · Rubric-based assessment · AI reliability · Adversarial testing

Source code · Live portfolio
Monierave
A Go backend for account and money-transfer workflows.

Monierave explores the engineering behind reliable financial transactions: keeping balances and ledger records consistent, preventing duplicate processing, and recovering from incomplete operations.
- Developed REST APIs for account, authentication, session, transfer, reversal, and reconciliation workflows.
- Implemented double-entry ledger records, database transactions, account locking, idempotency keys, and an outbox pattern to support reliable financial workflows.
- Built the data layer with PostgreSQL, SQLC, pgx, and database migrations.
- Implemented background jobs, rate limiting, session management, audit logs, health and metrics endpoints, and automated tests.
Stack: Go · Gin · PostgreSQL · SQLC · pgx · Redis · Asynq · Docker

Engineering focus: API design · Transaction integrity · Data modelling · Authentication · Concurrency · Background processing · Reliability
BucketFlow
A stablecoin income-allocation product for freelancers and independent workers.

BucketFlow distributes incoming USDC payments across configurable financial buckets such as rent, savings, tax, family support, and cash-out.
- Built deposit, withdrawal, balance, allocation-rule, and transaction-history workflows.
- Connected a Next.js and TypeScript interface to Solidity smart contracts using wagmi and viem.
- Synchronized transaction receipts and blockchain events with bucket balances, payment history, and allocation rules.
- Implemented allocation validation, savings cooldown rules, and event-based payment receipts on Sepolia.
Stack: Next.js · React · TypeScript · Tailwind CSS · TanStack Query · wagmi · viem · Solidity · Foundry

Engineering focus: Financial rules · Smart-contract integration · Transaction lifecycle · State synchronization · Typed frontend architecture
BlockScan Explorer
A blockchain explorer for the Ethereum Sepolia test network.
- Built interfaces for exploring blocks, transactions, wallet addresses, and NFT metadata using the Alchemy SDK.
- Implemented global search, detailed transaction and block views, and a watchlist for tracking addresses.
- Designed data-driven interfaces around blockchain API responses and network state.
Stack: React · JavaScript · Alchemy SDK

Engineering focus: API integration · Blockchain data · Search · Data presentation
Tech Stack
<p align="left">
  <img
    src="https://skillicons.dev/icons?i=python,go,ts,js,html,css,react,nextjs,tailwind,vite,solidity"
    alt="Programming languages and frontend technologies"
  />
  <br />
  <img
    src="https://skillicons.dev/icons?i=fastapi,postgres,redis,pytorch,sklearn,docker,git,github,vscode"
    alt="Backend, data, machine learning, and developer tools"
  />
</p>Area	Technologies & skills
AI Engineering	Python, FastAPI, LangChain, OpenAI API, ChromaDB, RAG, embeddings, vector search, document preprocessing, chunking, query rewriting, prompt engineering
AI Evaluation	LLM evaluation, human evaluation, rubric design, model benchmarking, benchmark datasets, reference answers, MRR@k, evidence coverage, regression testing, prompt injection testing
Machine Learning (hands-on experiments)	PyTorch, scikit-learn, text vectorization, regression, training and validation datasets, model evaluation
Backend Engineering	Go, Gin, REST APIs, PostgreSQL, SQLC, pgx, Redis, Asynq, authentication, database transactions
Frontend Engineering	React, Next.js, TypeScript, JavaScript, Tailwind CSS, TanStack Query, React Hook Form, Zod
Testing & Infrastructure	Vitest, Playwright, automated testing, Docker, GitHub Actions, Git
Blockchain	Solidity, Foundry, wagmi, viem, Alchemy SDK, Ethereum, smart-contract integration


Current Focus
- Building and evaluating AI applications, particularly RAG systems.
- Deepening my understanding of agentic AI engineering, reranking, nDCG@k, and model fine-tuning techniques.
- Experimenting with machine learning in Python, including regression models, text vectorization, neural networks, and model validation.
- Designing reliable backend services with attention to data integrity, security, observability, and testing.
📊 GitHub Stats
<p align="center">
  <a href="https://github.com/faelic">
    <img
      height="170"
      src="https://github-stats-extended.vercel.app/api?username=faelic&amp;show_icons=true&amp;theme=transparent&amp;hide_border=true&amp;rank_icon=github"
      alt="Favour Ututu's GitHub statistics"
    />
  </a>
  <a href="https://github.com/faelic?tab=repositories">
    <img
      height="170"
      src="https://github-stats-extended.vercel.app/api/top-langs/?username=faelic&amp;layout=compact&amp;theme=transparent&amp;hide_border=true&amp;langs_count=8&amp;card_width=320"
      alt="Languages used across Favour Ututu's public repositories"
    />
  </a>
</p>🤝 Connect With Me
I'm open to opportunities worldwide in full-stack software engineering, AI engineering, and AI evaluation, including work on backend systems, LLM-powered applications, and model benchmarking.
<p align="left">
  <a href="https://github.com/faelic">
    <img
      src="https://img.shields.io/badge/GitHub-faelic-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white"
      alt="Favour Ututu on GitHub"
    />
  </a>
  <a href="https://linkedin.com/in/favour-ututu">
    <img
      src="https://img.shields.io/badge/LinkedIn-Favour%20Ututu-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white"
      alt="Favour Ututu on LinkedIn"
    />
  </a>
  <a href="mailto:ututufavour7@gmail.com">
    <img
      src="https://img.shields.io/badge/Email-ututufavour7%40gmail.com-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white"
      alt="Email Favour Ututu"
    />
  </a>
</p>
