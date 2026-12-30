# Hi, I'm Shihab 👋

Frontend engineer in Germany, growing into fullstack and applied AI engineering.

## What I'm building now

**[issue-triage](https://github.com/shihab-github/issue-triage)** is an LLM-powered GitHub issue triage service. It labels issues as bug, feature or question, suggests possible duplicates, and drafts replies. The AI proposes and a maintainer approves.

- **Go backend** with a signed webhook receiver. It verifies an HMAC-SHA256 signature in constant time and uses the delivery ID so a redelivered event is stored only once.
- **Postgres with pgvector** for storage and duplicate search, using embeddings from Amazon Bedrock (Titan Text Embeddings V2).
- **Evaluation first.** I wrote a labeled test set and measured the classifier: 79% accuracy on the dev set and 73% on a held-out test set. I also reviewed 50 issue pairs to choose a duplicate-suggestion threshold. Those pair labels were made by an LLM, not a human maintainer, and the repo says so.
- **React and TypeScript dashboard** for maintainers (my own work).

## What I'm learning, in this order

Redis queue and worker with retries and idempotency, then securing LLM apps (prompt injection), observability, Docker and Cloud Run on GCP, Kubernetes, cost reduction, and self-hosting a model.

## Tech

Go · TypeScript · React · Next.js · NestJS · PostgreSQL · pgvector · Docker · AWS Bedrock
  
### Enterprise Application Modernization

-   Worked on migrating DELMIA's legacy Quintiq workforce-planning
    application to a SaaS architecture.
-   Used React, TypeScript, and Dassault Systèmes' proprietary
    JavaScript libraries within the 3DEXPERIENCE ecosystem.

### Video Streaming & Platform Integrations

-   Developed a custom video player supporting HLS streams.
-   Integrated Widevine DRM, Google IMA SDK, and YouBORA video
    analytics.
-   Implemented caching strategies to support offline experiences.
-   Integrated payment providers including bKash, Nagad, Stripe,
    Etisalat, Digi, and Dhiraagu.
-   Developed a Samsung TV application using the Tizen SDK.

## Engineering Practices

-   Modular and maintainable frontend architecture
-   Reusable components and shared UI patterns
-   Test-Driven Development and unit testing
-   API integration and frontend/backend collaboration
-   Debugging, root-cause analysis, and production issue resolution
-   Performance, reliability, and application stability

## Professional Experience

| Role | Company | Technical Focus |
|---|---|---|
| **Product minded Software Engineer** | Innoscripta Group | React, TypeScript, Rsbuild, Module Federation |
| **Software Engineering Specialist** | Dassault Systèmes | React, TypeScript, GraphQL, JavaScript |
| **Frontend Engineer** | respond.io | Vue.js 2/3, JavaScript, Frontend Architecture, TDD |
| **Frontend Engineer** | SOCAR Malaysia | Next.js, React, TypeScript, Vue.js Migration, TDD |
| **Frontend Engineer** | Bongo | React, JavaScript, HLS, Widevine DRM, Payment Integrations, Tizen SDK |
| **Software Engineer** | Kaz Software | JavaScript, Configuration Management, Reporting Systems, Debugging |

## GitHub

I use GitHub to share technical work, experiments, and projects. Feel
free to explore my repositories.

------------------------------------------------------------------------

*Based in Munich, Germany.*
