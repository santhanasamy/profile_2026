---
layout: default
title: Santhanasamy Arockiyasamy
---

## Professional Summary

Staff Engineer and Applied AI Architect with 15+ years building large-scale mobile platforms for fintech, healthcare, and retail, now combining that platform depth with hands-on agentic AI engineering. Anthropic Certified — Claude Certified Architect - Professional (CCAR-P).

**Agentic AI:** Designs and builds production agentic AI systems in Python — FastAPI services, LangGraph multi-agent orchestration with human-in-the-loop approvals, MCP servers (FastMCP), and hybrid-search RAG — on Claude via Amazon Bedrock with LangSmith evaluation gates in CI. This tooling runs in internal production for a Royal Caribbean Group engineering team and is in pilot with the vendor-support team.
{: .meta}

**Mobile:** Led engineering teams delivering apps with 10M-100M+ downloads across Capital One (50M+), Samsung (100M+), and Walgreens (10M+). Deep expertise in Kotlin/Compose, multi-module architecture, on-device AI/ML, and mobile security compliance (PCI-DSS, HIPAA, SOC 2). Designed and shipped the Fiserv Connect Pay SDK — a plugin-based white-label payment SDK with PCI-DSS Level 2 compliance that cut client integration from 6 weeks to 2 — with a track record of reducing crash rates by 85% and cutting app launch times by 44%.
{: .meta}

---

## Core Competencies

<span class="chip">Multi-Agent Orchestration (LangGraph)</span>
<span class="chip">Human-in-the-Loop Workflows</span>
<span class="chip">MCP Server Development (FastMCP)</span>
<span class="chip">RAG & Hybrid Search (pgvector, BM25, Rerank)</span>
<span class="chip">Claude on Amazon Bedrock</span>
<span class="chip">Claude Agent SDK & API</span>
<span class="chip">LLM Evaluation & Observability (LangSmith)</span>
<span class="chip">Guardrails & AI Safety</span>

<span class="chip">Python Backend (FastAPI, async)</span>
<span class="chip">AWS (ECS, RDS, SQS, S3, CDK)</span>
<span class="chip">Prompt Engineering</span>
<span class="chip">CrewAI</span>

<span class="chip">Platform & SDK Architecture</span>
<span class="chip">Kotlin / Compose</span>
<span class="chip">Mobile Security (PCI-DSS, HIPAA, SOC 2)</span>
<span class="chip">Mobile System Design</span>
<span class="chip">Multi-Module Architecture</span>
<span class="chip">KMP & Coroutines</span>
<span class="chip">iOS / Swift</span>
<span class="chip">Server-Driven UI (SDUI)</span>
<span class="chip">Payment SDK Engineering</span>
<span class="chip">On-Device AI/ML</span>
<span class="chip">Performance Optimization</span>

---

## Technical Skills

| Domain | Technologies |
|---|---|
| **Languages** | Python, Kotlin (Expert), TypeScript, Java, Dart |
| **Android** | Jetpack Compose, Coroutines/Flow, KMP, Hilt, Room, Navigation |
| **Cross-Platform** | Flutter, Kotlin Multiplatform, React Native |
| **Architecture** | **Agentic:** Planner–Executor, Supervisor–Specialist, Parallel Subagents with Context Isolation, Human-in-the-Loop Approval Gates, Stateful / Checkpointed Workflows<br>**Mobile:** MVVM, MVI, Clean Architecture, Multi-Module, Modularization |
| **Agent Orchestration** | LangChain, LangGraph (primary), Claude Agent SDK, CrewAI (MVP) |
| **Agent Evaluation** | LangChain / LangSmith evaluation pipelines (datasets, evaluators), Guardrails AI |
| **RAG** | Retrieval-Augmented Generation (chunking, embeddings, semantic retrieval) |
| **MCP Development** | MCP Python SDK, FastMCP (stdio, streamable HTTP) |
| **LLM Platforms** | Claude API, Claude on Amazon Bedrock, Vercel AI SDK |
| **On-Device AI/ML** | TensorFlow Lite, ML Kit, ONNX, Gemini Nano, LLM Integration |
| **Backend & Cloud** | **Backend:** Python (FastAPI, Pydantic v2, async), REST, GraphQL, gRPC, SSE, PostgreSQL (pgvector), Redis, SQLAlchemy, JWT / OAuth scopes, Docker, Firebase<br>**AWS:** Amazon Bedrock, ECS Fargate, RDS, S3, SQS, Secrets Manager, CloudWatch, CDK |
| **CI/CD & Quality** | GitHub Actions, Jenkins, Bitrise, Fastlane, Gradle (KTS/Catalogs) |
| **Testing** | JUnit, Mockk, Espresso, Compose Testing |
| **Observability** | **Agent:** LangSmith (tracing, run monitoring, evaluation feedback)<br>**App:** New Relic, Crashlytics, Sentry, Firebase Analytics |
| **Streaming** | Kafka, Event-Driven Architecture |
| **Security** | PCI-DSS, SOC 2, HIPAA, OWASP Mobile Top 10, OAuth 2.0/OIDC |
| **Security Testing** | MAST, SAST (Fortify), DAST, Penetration Testing, SCA |
| **Accessibility** | Level Access, WCAG 2.1 Compliance, Accessibility Auditing |

---

## Professional Experience

### Principal Architect <span class="role-dates"><span class="sr-only"> | </span>Feb 2022 – Present</span>

**Cognizant** — Atlanta, GA
{: .meta}

**Gen-AI & Agentic Engineering**

*Agent Frameworks • Specialized Dev Agents • Prompt Engineering*

- Evaluated agent frameworks hands-on — LangChain/LangGraph as the primary stack, plus a CrewAI MVP to assess role-based multi-agent crews
- Architected 5 specialized AI agents for mobile development workflows: architecture planning, feature building, debugging, test generation, and codebase analysis
- Applied prompt engineering best practices for structured output and context management, with prompt caching optimization
- Developed UIGen (personal project), an AI-powered React component generator using Claude API with Vercel AI SDK, tool use, and live Babel-compiled preview

**Engineering Leadership & Mentorship**

- Scaled mobile engineering team from 4 to 10+ engineers across 2 scrum teams, setting the hiring bar and establishing technical onboarding standards
- Founded engineering excellence guild; led architectural reviews, design discussions, and tech talks on Compose, Coroutines, and mobile AI
- Drove technical design decisions across teams — API contracts, module boundaries, and technology selection — evaluating trade-offs for scalability and long-term maintainability
- Established code review standards and practices across teams, raising the engineering bar on performance, security, and architectural consistency
- Initiated CI/CD improvements reducing build times by 60% through Gradle optimization and pipeline redesign
- Mentored engineers in Android architecture, Kotlin best practices, and AI/ML integration through pairing, design reviews, and structured feedback
- Hands-on with cross-platform mobile development — iOS/SwiftUI for native composition and React Native brownfield integration using Turbo Modules and Fabric architecture

<div class="client" markdown="1">

#### Client: Royal Caribbean Group — Principal Engineer

*Cruise guest-experience apps • Agentic AI platform & OAuth-secured MCP • Brownfield mobile migration • AI-SDLC adoption: Claude Code, Claude Agent SDK, Claude on Amazon Bedrock, MCP*

**Agentic AI Platform**

- Designed multi-agent orchestration in LangGraph and the Claude Agent SDK (planner–executor with parallel subagents; supervisor/specialist flows with human-in-the-loop approval) for architecture spikes, feature planning, test generation, and crash triage. These run as internal production tooling for engineering; a vendor-support triage system is in pilot
- Built the agent platform backend in Python (FastAPI, Pydantic, async) on AWS (Bedrock, ECS, S3, SQS, RDS Postgres, Redis): an agent gateway API (auth, rate limiting, SSE streaming, HITL resume), a LangGraph runtime with checkpointing, a RAG ingestion and query service (S3/SQS workers, Bedrock embeddings, hybrid search with reranking), and LangSmith evaluation gates in GitHub Actions
- Built Python/FastMCP servers that give Claude agents access to codebase, CI/observability, and vendor-integration tools. They run over stdio for local IDE agents and over streamable HTTP as shared remote servers for the engineering and vendor-support teams
- Secured the remote MCP servers with FastMCP OAuth. Each server acts as an OAuth 2.1 resource server: it checks every bearer JWT (JWKS signature, issuer, audience, expiry), publishes RFC 9728 protected-resource metadata so MCP clients discover the authorization server automatically, and uses `OAuthProxy` to connect the corporate identity provider to MCP clients through Dynamic Client Registration
- Applied least privilege to MCP tools. Read tools are open to any authenticated user. Write tools require OAuth scopes via `require_scopes` (they're hidden from the tool list when the scope is missing) and a human approval before they run. Caller identity from `get_access_token()` is attached to every tool call for traceability
- Integrated Claude through Amazon Bedrock and the Claude API using tool use, structured output, and prompt caching, with LangSmith tracing across agent runs
- Built architecture spike agents (planner–executor, parallel context-isolated subagents via Claude Agent SDK) producing developer audits and shareable reference docs for cross-platform migration decisions
- Built feature-decomposition workflows turning feature requests into reviewed plans and task breakdowns, with human approval before implementation
- Co-built the AI starter kit (feature idea → scaffolded module CLI), owning packaging, build integration, and deployment into the mobile codebase
- Authored the team's Claude Code guidance, plugin authoring guides, and AI-SDLC best practices; published internal engineering blog posts on AI-augmented mobile development

**Brownfield Mobile Migration**

*React Native New Architecture • Native host integration • Incremental screen-by-screen migration*

- Led brownfield React Native integration into the existing native Android and iOS apps, migrating features screen by screen without a rewrite while both stacks shipped side by side
- Built the host framework that embeds React Native in the native apps: a shared `ReactHost` lifecycle, Activity/Fragment and UIViewController containers for RN screens, and feature-flagged entry points so each screen can roll back to native
- Built TurboModules with Codegen-typed TypeScript specs (JSI, no legacy bridge) that expose native auth/session, secure storage, analytics, networking, and device APIs to JavaScript, so JS features reuse the native platform services instead of duplicating them
- Built Fabric native components that wrap existing native UI (design-system views, media, maps) for use in React Native screens, keeping the look and behavior the same across both stacks
- Unified navigation between native and RN screens with a shared deep-link/route registry and typed parameters passed in both directions
- Packaged the RN bundle and dependencies as a versioned module (AAR / CocoaPods) built in CI, with Hermes and bundle-size checks, so native teams consume RN features like any other library
- Defined migration guardrails: an architecture decision record for which features move to RN, startup and memory budgets for RN screens, and shared crash/performance monitoring across native and JS

</div>

<div class="client" markdown="1">

#### Client: Capital One Banking — Staff Level Engineer

*Flagship banking app • 50M+ users • Led cross-functional engineering team*

- Owned architecture and delivery of Rewards Center and Document Management features across 15+ feature modules in a multi-module codebase
- Migrated legacy views to Jetpack Compose, increasing UI development velocity by 40% and reducing view-layer defects
- Architected offline-first data layer with Room + Kotlin Flow, reducing redundant API calls by 35%
- Reduced cold-start time from 3.2s to 1.8s (44% improvement) through startup profiling, lazy initialization, and baseline profiles
- Decreased memory footprint by 25% via systematic leak detection and profiling with LeakCanary and Android Profiler
- Integrated ML Kit for document scanning or OCR in Document Center, improving recognition accuracy by 45%
- Deployed on-device TensorFlow Lite models for personalized rewards with less than 100ms inference via quantization and GPU delegation
- Drove crash rate down from 0.8% to 0.12% through stability analysis, ANR resolution, and automated regression testing (200+ journeys)
- Led PCI-DSS compliance for payment card features; implemented certificate pinning, biometric auth, and encrypted storage
- Increased test coverage from 45% to 95% with JUnit, Mockk, Espresso, and Compose UI testing

</div>

---

### Technical Architect <span class="role-dates"><span class="sr-only"> | </span>Nov 2017 – Feb 2022</span>

**Photon InfoTech Inc.** — Atlanta, GA
{: .meta}

<div class="client" markdown="1">

#### Client: Williams-Sonoma — Staff Level Engineer (Contractor)

*Multi-brand retail ecosystem • Platform modernization • Jetpack Compose migration • Developer productivity*

- Led the Jetpack Compose migration with clean architecture boundaries (domain, data, presentation) adopted as the reference implementation across mobile teams
- Architected multi-brand delivery from a single codebase — build flavors, shared modules, and variant-specific configuration on one deployable pipeline
- Enforced performance budgets in CI (baseline profiles, Systrace, LeakCanary), achieving sub-second Compose render times and reducing OOM crashes across release variants
- Drove native vs cross-platform research with data-backed recommendations that informed the multi-year mobile technology roadmap
- Built an internal developer-tooling pipeline (automated PRs, CI validation, security checks, approval gates) used daily by the mobile engineering team
- Introduced automated Compose UI test generation and crash-triage tooling that grouped and routed production crashes, shortening time to fix for release blockers

</div>

<div class="client" markdown="1">

#### Client: Fiserv — Principal Engineer (Contractor)

**Connect PaySDK**

*White-label payment SDK • Major financial institution clients • PCI-DSS Level 2*

- Architected plugin-based SDK enabling client customization without source modification; reduced integration time from 6 weeks to 2 weeks
- Implemented end-to-end encryption and tokenization achieving PCI-DSS Level 2 compliance
- Built receipt scanning and expense categorization using custom on-device ML models
- Developed fraud detection algorithms achieving less than 5% false positive rate
- Implemented Server-Driven UI (SDUI) architecture rendering screen layouts and content from backend API responses, enabling dynamic feature updates without app releases
- Integrated conversational AI assistant for banking queries using LLM APIs

**Money Network**

*Prepaid card & payroll disbursement platform • Millions of cardholders • PCI-DSS compliant*

- Architected mobile-first card management experience for prepaid payroll cards, enabling real-time balance inquiries, transaction history, and fund transfers
- Designed secure card activation and PIN management flows with end-to-end encryption and hardware-backed keystore integration
- Led migration from legacy REST APIs to a modern GraphQL layer, reducing payload sizes by 40% and improving screen load times
- Implemented push notification framework for real-time transaction alerts, low-balance warnings, and direct deposit confirmations
- Built ATM and branch locator with geofencing capabilities, driving a 25% increase in fee-free ATM usage among cardholders
- Owned PCI-DSS compliance for card data handling; implemented tokenization, certificate pinning, and runtime tamper detection

**AuthentiCare**

*Healthcare authentication platform • HIPAA-compliant • Multi-tenant SaaS*

- Defined end-to-end mobile architecture for a HIPAA-compliant authentication platform, establishing security patterns adopted across all Fiserv healthcare products
- Designed multi-factor authentication framework supporting biometric, OTP, and device-trust flows with configurable policy enforcement per tenant
- Led technical strategy for PHI-compliant communication layer, ensuring data encryption at rest and in transit with FIPS 140-2 validated cryptographic modules
- Drove cross-team alignment between mobile, backend, and compliance teams to deliver SOC 2 Type II audit readiness within a single release cycle
- Architected session management and token lifecycle with adaptive timeout policies, reducing unauthorized access incidents by 60%
- Mentored engineering team on secure coding practices and OWASP Mobile Top 10 mitigations; established automated security scanning in CI pipeline

</div>

---

### Technical Architect, Mobile <span class="role-dates"><span class="sr-only"> | </span>Feb 2015 – Nov 2017</span>

**Photon InfoTech Inc.** — Chennai, India
{: .meta}

- Designed reference mobile architecture adopted across 10+ enterprise projects; established mobile Center of Excellence
- Led evaluation and adoption of React Native for cross-platform development, reducing dev time by 40%

**Walgreens Mobile App**

*Retail pharmacy • 10M+ downloads*

- Architected prescription refill and photo printing features with location-based store finder and real-time inventory
- Integrated barcode scanning for prescription management using camera APIs

**AuthentiCare 2.0**

*Healthcare authentication platform • HIPAA-compliant*

- Led development of secure authentication platform with PHI-compliant communication layer and multi-factor auth

---

### Lead Engineer <span class="role-dates"><span class="sr-only"> | </span>Jun 2012 – Feb 2015</span>

**Samsung Research India (SRI-N)** — Noida, India
{: .meta}

**Samsung Galaxy Wearable (Gear Manager)**

*Companion app • 100M+ downloads*

- Architected companion app for Samsung smartwatches; built Sync SDK for Bluetooth device pairing and health data sync
- Optimized battery consumption through intelligent sync scheduling and data compression via Samsung Accessory Protocol

**Samsung Core Apps & Innovation**

- Reduced launch times by 20-35% across Contacts, Calendar, Phone, and Notes; cut OOM crashes by 50% via memory optimization
- Developed Samsung ColorNote (50M+ downloads) with cloud sync; created cross-device transfer using Wi-Fi Direct and NFC

**Awards:** Samsung Innovator Award (2014) • Innovator of the Month (Jul 2014) • Employee of the Year (2013)
{: .meta}

---

### Software Engineer <span class="role-dates"><span class="sr-only"> | </span>Aug 2010 – May 2012</span>

**Huawei Technologies India** — Bangalore, India
{: .meta}

- Developed Android system applications and AOSP framework customizations for Huawei devices
- **Best Contribution Award** (Feb 2012)

---

### Software Engineer <span class="role-dates"><span class="sr-only"> | </span>Jan 2010 – Jul 2010</span>

**Impiger Technologies** — Chennai, India
{: .meta}

- Full-stack development for enterprise mobile applications; contributed to requirements, design, and deployment

---

## Education

| Degree | Institution | Year |
|---|---|---|
| **Masters** — Master of Computer Applications (MCA) | St. Joseph's College, Tiruchirappalli, India | 2006 – 2009 |
| **Bachelors** — Bachelor of Science (Physics, Mathematics) | St. Xavier's College, Tirunelveli, India | 2003 – 2006 |

---

## Certifications

#### AI Certifications

- **Claude Certified Architect - Professional (CCAR-P)** - Anthropic, 2026
- **Claude Certified Architect - Foundations (CCAR-F)** - Anthropic, 2026
- **Claude Certified Developer - Foundations (CCDV-F)** - Anthropic, 2026
- **Claude Certified Associate - Foundations (CCAO-F)** - Anthropic, 2026

#### Industry Certifications

- **Kafka Data Streaming Engineer Foundations** - Confluent, an IBM Company, Nov 2026 (expires Nov 2028) · Credential ID 200237548
- **Certified SAFe Agilist (SA)** - Scaled Agile Inc, 2026
- **Kotlin Android SDK - Certified Security** - Secure Code Warrior, 2021
- **Functional Programming Principles in Scala** - EPFL, 2017
- **Sun Certified Java Programmer (SCJP)** - Sun Microsystems, 2009

#### Anthropic Courses Completed

- Claude Code in Action - Anthropic, 2026
- Introduction to Subagents - Anthropic, 2026
- Introduction to Model Context Protocol (MCP) - Anthropic / LinkedIn Learning, 2026
- Claude 101 - Anthropic, 2026

---

## Notable Projects

- **Royal Caribbean Group** — Agentic AI platform, OAuth-secured MCP & brownfield mobile migration
- **Williams-Sonoma** — Multi-brand retail, platform modernization & cross-platform strategy
- **Capital One Banking** — Banking app, 50M+ downloads
- **Samsung Galaxy Wearable** — Companion app, 100M+ downloads
- **Samsung ColorNote** — Note-taking app, 50M+ downloads
- **Fiserv Connect Pay SDK** — Payment SDK, major financial institution clients
- **Walgreens Mobile** — Retail pharmacy app, 10M+ downloads

