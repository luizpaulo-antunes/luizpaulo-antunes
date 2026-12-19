# Luiz Paulo Antunes

I'm a **Senior QA Engineer** in João Pessoa, Brazil. I have 10+ years of experience testing software and leading QA teams. Today I use Playwright and TypeScript to test how AI agents behave in enterprise workflows. I'm open to remote Senior QA and SDET roles, and to consulting on AI quality. [Connect on LinkedIn](https://www.linkedin.com/in/luiz-paulo-antunes-43116a23/)

![Light crossing a stack of etched glass plates](assets/quality-trace.webp)

## What I test

At **Maitha Tech**, I build Playwright and TypeScript tests for an enterprise AI agent platform. A response can sound right even when the agent calls the wrong tool. I check the tool call, its permissions and the result the user sees. Our API, contract and end-to-end tests run in GitLab CI and help the team decide when a release is ready.

Earlier, as **QA Test Lead at Hospital Israelita Albert Einstein**, I led large-scale performance tests and reported which hospital workflows were affected when systems slowed down.

## Open source contributions

**SQLFluff · Merged.** I fixed three cases where SQLFluff rejected valid SQL and added regression tests for each dialect.

- **Databricks.** An `AUTO CDC` flow could sequence changes by one column, but parsing failed when the sequence used `STRUCT(...)` to combine columns. [Databricks fix #9548](https://github.com/sqlfluff/sqlfluff/pull/9548)
- **DuckDB.** I added support for `RESET VARIABLE`, including quoted variable names, while preserving how the parser handles configuration resets. [DuckDB fix #9549](https://github.com/sqlfluff/sqlfluff/pull/9549)
- **ClickHouse.** I added support for `SYSTEM FLUSH LOGS` and covered variants that specify a cluster or multiple log tables. [ClickHouse fix #9550](https://github.com/sqlfluff/sqlfluff/pull/9550)

**Mermaid Live Editor · Open pull requests.** I wrote Playwright tests for two recovery paths: restoring a deleted diagram from a downloaded backup and getting the preview back after fixing a syntax error without reloading the editor. [Backup and restore #2161](https://github.com/mermaid-js/mermaid-live-editor/pull/2161) · [Preview recovery #2162](https://github.com/mermaid-js/mermaid-live-editor/pull/2162)

## Selected projects

I use synthetic scenarios in these public labs to show the tests I write and the evidence I use to make release decisions.

- **Agent Release Gate Platform.** Eight scenarios exercise tool selection, grounding and access boundaries. The gate compares the run with a baseline using a deterministic agent. [Read the sample release report](https://github.com/luizpaulo-antunes/agent-release-gate-platform/blob/main/reports/example.md) · [Inspect the CI workflow](https://github.com/luizpaulo-antunes/agent-release-gate-platform/actions/workflows/quality-gate.yml)
- **MCP Agent Quality Lab.** Follow a support conversation through the browser and see what the Playwright test actually asserts. [Read the end-to-end test](https://github.com/luizpaulo-antunes/mcp-agent-quality-lab/blob/main/tests/e2e/support-chat.e2e.spec.ts)
- **LLM Agent Evaluation Lab.** Run versioned cases and inspect how the evaluator records behavior, latency and estimated cost. [Explore the evaluation lab](https://github.com/luizpaulo-antunes/llm-agent-evaluation-lab)
- **Secure MCP Gateway Lab.** See how an MCP client exercises tool permissions over HTTP. [Read the integration tests](https://github.com/luizpaulo-antunes/secure-mcp-gateway-lab/blob/main/tests/mcp.integration.spec.ts)

I also build tools I use myself. **Minhas Vagas** is a Portuguese-language PWA I built to track applications, compare job requirements with a résumé and plan follow-ups. [Open the app](https://luizpaulo-antunes.github.io/rastreador-de-vagas/) · [Explore the code](https://github.com/luizpaulo-antunes/rastreador-de-vagas)
