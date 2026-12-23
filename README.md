<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Chawit Jindatummanusarn, AI engineer in Bangkok. I build around language models, and measure the result before anyone has to trust it." src="assets/header-light.svg">
</picture>

I build services on Claude and Gemini. My background is business intelligence leadership in e-commerce, payments and
retail, so I start from what a wrong answer would cost, and end with a number someone can check.

### Projects

| Project | What it does | How I know it works |
|---|---|---|
| **AI gateway**<br>Python, FastAPI | One API in front of Claude and Gemini. Switches provider when one is down, keeps each app inside a daily budget, hides emails, Thai IDs, card and mobile numbers before anything leaves | 123 tests, which notice all 33 bugs planted to test them. Finds 39 of 41 personal details in held-out messages. Tested against simulated providers, not yet the live ones |
| **Knowledge search for AI agents**<br>Python | Gives an agent the one section that answers its question instead of whole files | The right page is in the top five for 23 of 27 held-out questions, with about 15 times less text to read |
| **Jarviz**<br>JavaScript, Vercel Edge Functions | A push-to-talk voice assistant in English and Thai | Not scored yet. It has daily spending limits, and says so in plain words when a service fails |

Claude Code writes most of my code, to goals I set and inside checks it has to pass. The repositories are private for now;
I'm happy to walk through them.

### If you are hiring

| You need someone who can | Where I did it |
|---|---|
| Build the service around a language model | Gateway: fallback, streaming, time limits, budgets that hold when 40 requests arrive at once |
| Prove that it works | Dev and held-out sets, planted bugs, and first scores reported next to the final ones |
| Build search over documents (RAG) | Knowledge search; the gateway's example answers with checked sources |
| Keep it safe and affordable | Worst-case cost reserved before each call, identifiers hidden, risks checked against the OWASP list for language models, with the unsolved ones named |
| Make it possible to run | Traces that show cost and the reason for a switch, never the text; container tested in CI |
| Explain it to people who don't code | I lead a business intelligence team; before that, Mastercard, Lotus's, ShopeePay and Lazada |

### How I work with coding agents

```mermaid
flowchart LR
  P([Request]) --> S[Spec with<br/>'done when' lines] --> T[Failing test] --> G[Least code<br/>that passes] --> C{{Checks run<br/>by themselves}} --> R[Fresh reviewer] --> H([A person decides])
  C -->|fail| G
  R -->|problem| T
```

Rules that must always hold are hooks and tests, not sentences in a prompt. On a small change this cost twice as much and
produced the same code. On a large one, the fresh reviewer found nine problems that 115 passing tests had missed. I
learned from [mattpocock/skills](https://github.com/mattpocock/skills),
[superpowers](https://github.com/obra/superpowers), [spec-kit](https://github.com/github/spec-kit) and
[harness engineering](https://martinfowler.com/articles/harness-engineering.html), and kept the parts that caught mistakes.

### Tools

Python, TypeScript, SQL · FastAPI, Next.js · Claude and Gemini APIs · BigQuery, Postgres, SQLite · pytest, Docker, GitHub
Actions, OpenTelemetry · Claude Code

[LinkedIn](https://www.linkedin.com/in/chawitj)
