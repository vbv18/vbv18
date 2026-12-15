# Vaibhav Garg

AI Engineer building agentic, full-stack AI products. B.Tech in Electronics & Communication Engineering at LNMIIT Jaipur.

I work mostly on LLM applications and the backends behind them: multi-agent orchestration with LangGraph, retrieval pipelines, and the APIs, databases and cloud setup needed to run them in production.

[Portfolio](https://portfolio-vbv18.vercel.app) · [LinkedIn](https://linkedin.com/in/vbvgarg)

---

## Selected projects

### [Choreograph AI](https://github.com/vbv18/choreograph-ai)

Major project. An application driven by 8 cooperating agents orchestrated with LangGraph, deployed on AWS (ECS, S3, CloudFront) with Redis.

`LangGraph` `AWS` `Redis`

### [Forge AI](https://github.com/vbv18/Forge)

Turns a natural-language prompt into a multi-file React project with a live in-browser preview (Sandpack). Gemini output is streamed token by token, the current file tree is fed back into each request so follow-up edits stay in context, and workspaces persist in Postgres via Prisma. Clerk handles auth, Arcjet handles rate limiting, and a credit system is enforced server-side.

`Next.js` `TypeScript` `Gemini` `Prisma` `Supabase` `Clerk` `Arcjet`

### [AI Resume Evaluator](https://github.com/vbv18/ai-resume-evaluator)

FastAPI service that scores a resume against a job description in three LLM stages: parse, structured extraction, evaluation. Every model response is validated against Pydantic schemas before use. Includes retries with exponential backoff on Groq rate limits, token budgeting with tiktoken, and structured logs that record token usage per request.

`Python` `FastAPI` `Pydantic` `Groq` `React`

### [Flipkart Gridlock: Candidate Ranker](https://github.com/vbv18/flipkart_gridlock)

Offline, CPU-only pipeline that ranks 100K candidates against a job description and produces a reasoned top-100 shortlist in under 5 minutes.

`Python`

### Hardware and embedded

[8-bit ALU on reversible logic gates](https://github.com/vbv18/8bit-reversible-logic-gate-ALU) (VHDL)<br>
[Traffic light controller on the 8051](https://github.com/vbv18/trafficLightControllerUsing8051) (C)<br>
[Automated plant watering system](https://github.com/vbv18/automatedPlantWateringSystem) (Arduino)

---

## Experience

**Bharat Electronics Limited (BEL)**, Intern · May 2026 – June 2026<br>
Worked with ASTERIX CAT048, the EUROCONTROL standard format for monoradar target reports.

---

## Achievements

- **AIR 2217**, GATE 2026 (Electronics & Communication)
- **Finalist**, Odoo Hackathon 2026
- **Top 12**, ChipIN Design Hackathon 2025

---

## Skills

| Area | Tools |
| --- | --- |
| AI / LLM | LangGraph, RAG, Gemini, Groq, prompt engineering |
| Backend | Node.js, Express, FastAPI, REST APIs |
| Frontend | React, Next.js, TypeScript, Tailwind CSS |
| Data | PostgreSQL, MongoDB, Supabase, Redis, Qdrant |
| Cloud & DevOps | AWS (ECS, S3, CloudFront), Docker, CI/CD |
| Libraries & services | Prisma, Zod, Clerk, Firebase, Razorpay, Arcjet |

---

## Education

**The LNM Institute of Information Technology (LNMIIT), Jaipur**<br>
B.Tech, Electronics & Communication Engineering · CGPA 7.82
