<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img alt="Akshayaram Swaminathan, AI engineer in Bengaluru. An agent's DELETE hidden inside a CTE gets blocked; the read-only SELECT is allowed." src="./assets/header-light.svg" width="100%">
</picture>

<br>

I'm Akshay, an AI engineer in Bengaluru. I build LLM systems that people rely on at work: agents that operate inside enterprise software, document Q&A that cites its sources, and natural-language-to-SQL over large Postgres databases. I lead a 5-developer team at a US company, remote.

Most of that code is private, so this profile is the part I can share.

### Open source

<a href="https://github.com/akshayyswami/postgres-schema-mcp">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/postgres-schema-mcp-dark.svg">
    <img alt="postgres-schema-mcp: an MCP server that uses 6.0x less schema context than a full dump, blocks 21 of 21 unsafe queries and allows 12 of 12 safe ones." src="./assets/postgres-schema-mcp-light.svg" width="100%">
  </picture>
</a>

An MCP server that hands an agent only the tables relevant to its question instead of dumping the whole schema. Read-only is enforced below the prompt: a SQL AST policy that catches a DELETE hidden inside a CTE and a SELECT-only database role, with read-only transactions and a statement timeout behind them. CI runs a planted-fault matrix that has to block every unsafe query and let every safe one through.

<a href="https://github.com/akshayyswami/ats-resume-tailor">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/ats-resume-tailor-dark.svg">
    <img alt="ats-resume-tailor: a Claude Code plugin and CLI for tailoring a resume. 41 of 41 planted faults caught, 12 of 12 clean inputs allowed, across 26 of 26 rules." src="./assets/ats-resume-tailor-light.svg" width="100%">
  </picture>
</a>

A resume tailor for Claude Code, Codex and Cursor. The agent drafts; the CLI checks every claim against an evidence file you verified, so a resume cannot say a number or a skill you cannot back up. CI plants 41 faults (an inflated number, a skill the ledger marks not claimable, a PDF whose columns read out of order) next to 12 clean inputs: all 41 are caught and all 12 pass. I also asked a model to tailor a resume to 24 invented job descriptions. It claimed none of the 48 skills it was missing, so the gate had nothing to block there, and the README says so.

<a href="https://github.com/akshayyswami/agent-capability-scanner">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/agent-capability-scanner-dark.svg">
    <img alt="agent-capability-scanner: a Claude Code plugin, CLI and GitHub Action. On 40 programs no rule had been written for, the first run had precision 0.73 and recall 0.62, and missed 10 of 26 faults. agent-audit 0.20.0 had 0.31 and 0.19, OrthoSec 0.14.0 had 1.00 and 0.08." src="./assets/agent-capability-scanner-light.svg" width="100%">
  </picture>
</a>

A static scanner for Python agents. It reads the code without running it and prints each path from text the agent reads (a mail, a web page) to a side effect (a send call, a shell), with the file and line of every step and whether a check in the code stands in the way. It also finds keys, personal data and internal addresses that reach a prompt or a log. On 40 programs no rule had been written for, the first run had precision 0.73 and recall 0.62: it missed 10 of 26 faults, 7 of them in silence. Two other scanners ran once on the same programs. The programs and labels were written by language model agents, and what the scanner cannot follow it lists as not checked.

<a href="https://github.com/akshayyswami/aws-diagram-generator">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/aws-diagram-generator-dark.svg">
    <img alt="aws-diagram-generator: a Claude Code skill and command line tool. On 5 held-out public stacks, 59 of 59 labelled resources are in the right frame, and a model alone also scored 59 of 59. Crossing arrows: 0 for the tool, 3 for a model alone, 99 for cfn-diagram 1.1.40." src="./assets/aws-diagram-generator-light.svg" width="100%">
  </picture>
</a>

A tool that draws a CloudFormation, SAM or synthesized CDK template as an editable draw.io file, with VPC, availability zone and subnet frames. It makes no model call, so one template gives the same file every time on one machine, and what it cannot resolve it lists in the file as not checked. On 5 held-out public stacks, 59 of 59 labelled resources land in the right frame. A model given the same written rule also scored 59 of 59, so that figure does not show the tool beating a model. The difference is in the arrows: 0 cross for the tool, 3 for the model and 99 for cfn-diagram. The labels were written by agent sessions from a written rule, and the tool has changed since that first run, so those stacks are no longer a blind test.

### What I've built at work

- **An agent inside enterprise software.** It walks people through IBM TRIRIGA by driving the real web UI, live with a customer's team. Save, Submit and Delete are blocked in the tool layer, so the model can't change customer data whatever it decides.
- **AI drafting with a human at every gate.** An RFP response tool where a person approves every AI stage and every AI claim has to quote the source document or it's marked not found. Proposal turnaround went from weeks to days.
- **Plain English in, SQL out.** A natural-language-to-SQL agent that lets facilities teams ask what used to need a data scientist writing SQL.
- **Document Q&A that shows its sources.** Multi-tenant, isolated per organisation, with every answer citing where it came from.

### How I work

- Guardrails go in code, not in the prompt.
- I measure before I change things: planted-fault test matrices, CI gates, and one trace line per request so a failure can be read from the log.
- If the model can't point to the source, the answer is "not found".

### Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg">
  <img alt="Python, TypeScript, LangGraph, Claude on Amazon Bedrock, Vertex AI, MCP, PostgreSQL, Neo4j, OpenSearch, DynamoDB, AWS CDK, Lambda, Step Functions, ECS Fargate, Docker, Next.js, React, Tailwind CSS, Playwright, GitHub Actions" src="./assets/stack-light.svg" width="100%">
</picture>

<br>

<p align="center">
  <a href="https://akshayswami.dev"><b>akshayswami.dev</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/akshay-swami"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:akshayram.swami@gmail.com"><b>akshayram.swami@gmail.com</b></a>
</p>
