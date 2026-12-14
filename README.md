# Luiz Paulo Antunes

I'm a **Senior QA Engineer** in João Pessoa, Brazil. I've spent 10+ years testing software, building automation and leading QA teams. I'm open to remote Senior QA and SDET roles, and to consulting on AI quality. [Connect on LinkedIn](https://www.linkedin.com/in/luiz-paulo-antunes-43116a23/)

![Light crossing a stack of etched glass plates](assets/quality-trace.webp)

## What I test

At **Maitha Tech**, I build Playwright and TypeScript tests for an enterprise AI agent platform. A response can sound right even when the agent calls the wrong tool. I check the tool call, its permissions and the result the user sees. Our API, contract and end-to-end tests run in GitLab CI and help the team decide when a release is ready.

Earlier, as **QA Test Lead at Hospital Israelita Albert Einstein**, I led large-scale performance tests and reported which hospital workflows were affected when systems slowed down.

## Selected work

These public labs use synthetic examples. The first two show how I approach a release decision and how I turn a user journey into a test.

- **Agent Release Gate Platform.** Eight scenarios exercise tool selection, grounding and access boundaries. The gate compares the run with a baseline using a deterministic agent. [Read the sample release report](https://github.com/luizpaulo-antunes/agent-release-gate-platform/blob/main/reports/example.md) · [Inspect the CI workflow](https://github.com/luizpaulo-antunes/agent-release-gate-platform/actions/workflows/quality-gate.yml)
- **MCP Agent Quality Lab.** Follow a support conversation through the browser and see what the Playwright test actually asserts. [Read the end-to-end test](https://github.com/luizpaulo-antunes/mcp-agent-quality-lab/blob/main/tests/e2e/support-chat.e2e.spec.ts)
- **LLM Agent Evaluation Lab.** Run versioned cases and inspect how the evaluator records behavior, latency and estimated cost. [Explore the evaluation lab](https://github.com/luizpaulo-antunes/llm-agent-evaluation-lab)
- **Secure MCP Gateway Lab.** See how an MCP client exercises tool permissions over HTTP. [Read the integration tests](https://github.com/luizpaulo-antunes/secure-mcp-gateway-lab/blob/main/tests/mcp.integration.spec.ts)

I also build tools I use myself. **Minhas Vagas** is a Portuguese-language PWA I built to track applications, compare job requirements with a résumé and plan follow-ups. [Open the app](https://luizpaulo-antunes.github.io/rastreador-de-vagas/) · [Explore the code](https://github.com/luizpaulo-antunes/rastreador-de-vagas)
