# Hi, I'm Fernando 👋

AI Automation Engineer in Florianópolis, Brazil. I build agents that answer only what they can cite and hand off to a human when they can't, plus the integrations that connect them to real CRMs and support stacks. Before writing them in code I shipped these flows on n8n, Make, Zapier and Albato, and I still use those when they're the right tool.

Dual degree in progress: Software Development at BYU-Idaho and Software Engineering at UniCesumar.

## 🚀 Featured projects

**[rdstation-crm-mcp](https://github.com/fernandoludvig/rdstation-crm-mcp)**
Open source MCP server for the RD Station CRM, published on npm and the official MCP registry. Any MCP-compatible agent can read and manage contacts, deals and tasks in a real CRM. TypeScript, Zod, Vitest, CI on GitHub Actions.

**[fauna-publica](https://fauna-publica.vercel.app)** 
Two read-only text-to-SQL agents over Brazilian federal open data in Portuguese and English: **Tuca** queries 3.1M federal spending rows (Portal da Transparência/CGU, 2023–2026) and **Pinta** investigates 856 stalled federal public works (Obrasgov). Every model-generated query passes an AST allowlist gate (`sqlglot`) and runs on read-only DuckDB with a 3-attempt bound, atomic daily spend cap, per-visitor quota, Langfuse traces, and 39/40 execution-accuracy evals. LangGraph, Claude Haiku, DuckDB, FastAPI, Next.js.

**[doc-pipeline](https://github.com/fernandoludvig/doc-pipeline)**
Serverless invoice pipeline on AWS: a PDF lands in S3, Claude on Amazon Bedrock extracts the fields, deterministic rules validate them (line math, CNPJ check digits, duplicates), and the invoice is delivered to a webhook or sent to a human review queue. A grounding check requires every money value to be printed in the PDF's own text, which took false approvals from 4 to 0 on a 40-invoice eval (98% routing accuracy, US$0.0047/document). Step Functions, Lambda, DynamoDB, Terraform, live demo.

**[cite-or-escalate](https://github.com/fernandoludvig/cite-or-escalate)**
Support RAG agent whose answers pass three deterministic checks instead of an LLM judge: every claim and number must appear in the cited passage, the citation must be a document the retriever actually returned, and the answer may never promise an action. Any failure escalates to a human. 39 evaluated cases, a per-case report, and CI that fails the PR when grounding or escalation recall drops. Runs without an API key. Python.

**[support-triage-agent](https://github.com/fernandoludvig/support-triage-agent)**
Ticket triage service on the Anthropic API that answers only when it can point at the documentation line behind the answer. A grounding verifier downgrades ungrounded drafts to human escalation, including the ones the model was confident about. FastAPI, BM25 retrieval, tests.

**[pr-code-reviewer](https://github.com/fernandoludvig/pr-code-reviewer)**
Bot that receives pull request webhooks, sends the diff to an LLM and posts review comments on the PR, with severity filtering, deduplication and an anti-reprocessing cache.

**[comparador-cotacoes-geradores](https://github.com/fernandoludvig/comparador-cotacoes-geradores)**
Compares supplier quotes with traceable extraction: every value carries a `file:line` reference, duplicates and gaps are flagged, and only comparable items are compared. Fictional case. Python, tests.

**[fernandoludvig-dev.vercel.app](https://fernandoludvig-dev.vercel.app)** · [source](https://github.com/fernandoludvig/fernandoludvig.dev)
Case studies of the work above, with the decisions and the numbers. Next.js 16, typed TypeScript content, no CMS.

## 🛠️ Stack

**LLMs & agents:** Anthropic (Claude API, structured outputs, prompt caching), OpenAI API, LangGraph, LangChain, MCP (Model Context Protocol), RAG, text-to-SQL agents with bounded retry loops, multi-agent routing

**Evals & observability:** execution-accuracy and deterministic evals (golden sets, CI gates), LLM-as-judge, Langfuse (tracing, scores, datasets)

**Data:** DuckDB, SQL, sqlglot (SQL validation), Parquet, Pydantic

**Integrations & automation:** REST APIs and webhooks, RD Station CRM, Gmail API, Telegram, n8n, Make, Zapier, Albato

**Development:** Python, TypeScript, JavaScript, FastAPI, Next.js, React, Tailwind, Google Apps Script

**Tools:** AWS (Bedrock, Lambda, Step Functions, DynamoDB, S3, Terraform), Git, GitHub Actions, Docker, Vercel, Render, Vitest, pytest. I use Claude Code and Cursor daily for AI-assisted development.

## 📫 Contact

- Email: fernandoludvig0804@gmail.com
- LinkedIn: [fernando-ludvig-06664a230](https://linkedin.com/in/fernando-ludvig-06664a230)
- Site: [fernandoludvig-dev.vercel.app](https://fernandoludvig-dev.vercel.app)

Open to remote roles.
