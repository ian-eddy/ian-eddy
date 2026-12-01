# Ian Eddy

**AI Engineer & Full-Stack Application Developer** · Founder, Nexus Dynamics LLC · Missouri, United States

I design and ship AI-enabled business software: a live e-commerce platform with payments, tax and order operations, and a conversational AI concierge that books appointments under server-checked rules. I work as a human-directed, AI-assisted engineer: I set the requirements, architecture and security policies; AI coding agents do most of the implementation; independent AI review agents check the work; and I validate and approve production releases.

## Selected work

| Project | What it is | Status |
|---|---|---|
| [Nexus AI Shop](https://github.com/ian-eddy/nexus-ai-shop-case-study) | Full-stack e-commerce for AI smart glasses: Next.js, TypeScript, PostgreSQL, Stripe Checkout and Tax, signed webhooks, order admin, transactional email | Live in production since Nov 2026 |
| [Sarah, AI Concierge](https://github.com/ian-eddy/sarah-ai-concierge-case-study) | Conversational booking assistant: Flask, OpenAI, speech, Google Calendar, server-run booking tools, a grounding pass and claim checks for dates, times and prices | Live; real-time voice in development |
| [Purity Beauty](https://github.com/ian-eddy/purity-beauty-case-study) | International skincare storefront built for another business owner: Next.js, TypeScript, Shopify Storefront API behind a provider-neutral commerce package, private staging, 163 automated tests | Pre-launch |
| [Nexus Guardian](https://github.com/ian-eddy/nexus-guardian-research) | Defensive security research prototype: deterministic, role-separated agent contracts, synthetic telemetry, recommend-only authority boundaries | Research prototype |
| [Guarded LLM Tool Calling](https://github.com/ian-eddy/guarded-llm-tool-calling) | Demo: an LLM proposes tool calls and server-side policy decides what runs, whatever the model outputs | Educational demonstration (complete; tested and reviewed) |
| [Idempotent Payment Webhooks](https://github.com/ian-eddy/idempotent-payment-webhooks) | Demo: signed webhook handling with tests for duplicate and out-of-order delivery, and documented concurrency limits | Educational demonstration (complete; tested and reviewed) |
| [Coursework: IBM Generative AI Engineering](#education) | Speech assistants, image captioning, meeting summarisation | Educational |

## How I work

- **Requirements and architecture first.** Features start with a written plan, acceptance criteria and explicit boundaries on what the system may do.
- **Implementation by AI coding agents.** Claude Code and OpenAI Codex write most of the code under those plans.
- **Independent review.** Significant changes go through separate AI review agents for correctness and security, usually in repeated rounds; exceptions, such as one self-reviewed research milestone, are stated in the case studies. I decide which findings must be fixed before a release.
- **Evidence over claims.** Automated test suites, browser checks and live verification before release. Production releases need my explicit approval.
- **Security as policy.** AI agents work under a written policy that forbids outputting secret values, backed by command-blocking checks, and I handle credentials myself. The live store's database uses a least-privilege role. Since November 2026, store releases go through a private staging environment first; emergency fixes are the exception and still need my approval.

## Technical focus

- **AI engineering:** LLM applications, tool calling with server-side validation, response grounding, speech-to-text and text-to-speech, real-time voice (in development)
- **Full stack:** TypeScript, Next.js, React, Python, Flask, REST APIs and webhooks
- **Data:** PostgreSQL (Neon), SQLAlchemy, migrations, backup and restore verification
- **Payments and commerce:** Stripe Checkout, Stripe Tax, webhooks, Shopify Storefront API
- **Cloud and delivery:** Vercel, Heroku, GitHub Actions CI, private staging, controlled releases
- **Security:** authentication, rate limiting, least-privilege database roles, dependency vulnerability remediation, threat modeling

## Education

- **IBM Generative AI Engineering Professional Certificate**, February 2026. Coursework included retrieval-augmented generation (RAG) with watsonx, LangChain and Chroma, embeddings, document ingestion and retrieval, PyTorch, Keras and Hugging Face.
- **Google Cybersecurity Professional Certificate:** In Progress (6 of 9 courses completed).

## Contact

- Website: [nexusdynamics.vip](https://nexusdynamics.vip)
