## Fredrik Eriksson

Senior Software Engineer with acting Technical Lead experience in enterprise financial services —
led 7 engineers across two teams. I work across backend and API design in **Java 21 / Spring
Boot**, **React / TypeScript** front ends, **AWS** deployment, and ownership of a large
**Salesforce** platform.

Recognized with **"Exceptional Impact"** — the firm's highest performance designation — for three
consecutive years (2023–2025).

**In enterprise work:** led architecture and delivery of a greenfield three-service client
onboarding platform, including a passwordless authentication flow built to enterprise CIAM and
penetration-test requirements. Top contributor on an AI client-assist assistant that streamed
Salesforce records into Elasticsearch and answered business users' natural-language questions over
them with Spring AI on Amazon Bedrock — so client detail was reachable without consuming a
Salesforce read-only license.

**Outside work** I design and operate my own systems end to end on Cloudflare Workers and D1 — the
operational half of engineering that a large company's platform team usually owns for you: schema
migrations applied against live data, scheduled jobs, zero-trust access, CI/CD, and test suites that
run in the same runtime that serves production. Most of that lives in private repositories; happy to
walk through any of it.

### What's public here

- **[professional-portfolio](https://github.com/Eriksson008/professional-portfolio)** — my portfolio
  site (Vite + React + TypeScript, Dockerized behind nginx) and **Ask Fredrik**, a Cloudflare Worker
  assistant that answers recruiter questions. Its answers route through a five-stage pipeline — rate
  limiting, a sensitive-topic filter, a curated matcher, a Workers AI call, then a deterministic
  fallback — so an unavailable or off-topic model never produces an unsupported answer, and a guard
  discards any answer that echoes its own instructions. 400+ automated checks in CI.

  **Live: [eriksson008.github.io/professional-portfolio](https://eriksson008.github.io/professional-portfolio/)**

### Reach me

[LinkedIn](https://www.linkedin.com/in/eriksson-fredrik) · eriksson.fredrik08@gmail.com · Austin, TX
Metro Area
