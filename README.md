<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/header-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-wide-dark.svg">
  <img alt="Chawit Jindatummanusarn, Assistant Director, BI and customer insight team lead in Bangkok, passionate about AI engineering. From reporting at Lazada, Central and ShopeePay, to strategy at Lotus’s, platforms at Mastercard, leading BI in e-commerce, and building AI." src="assets/header-wide-light.svg" width="100%">
</picture>
</p>

I’ve spent most of my career in company data, where a wrong number leads to a wrong decision. I build AI tools with the
same care: I test what I can first, and this page says what is not measured yet.

- **Now:** Assistant Director in e-commerce in Bangkok, leading the business intelligence (BI) and customer insight team
- **Before:** Mastercard Asia Pacific, Lotus’s, ShopeePay, Central Group and Lazada
- **Studied:** MBA in business analytics, University of South Florida. Chemical engineering, Kasetsart University
- **Built so far:** a BI portal that is live at work, a voice assistant, a search over my 259 notes, and an AI gateway
  that is tested but not live
- **Next:** running the gateway on the live Claude and Gemini services
- **Contact:** [LinkedIn](https://www.linkedin.com/in/chawitj)

## How I work with AI

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/steps-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/steps-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/steps-wide-dark.svg">
  <img alt="Eight steps. I ask. AI writes a plan in small pieces. I approve it. AI writes a test that fails first, then builds. Checks run by themselves. A second AI reviews. I decide what goes live. Then I learn: each correction becomes a written rule, 34 so far." src="assets/steps-wide-light.svg" width="100%">
</picture>
</p>

Claude Code writes most of my code. I decide what to build, approve the plan and choose what goes live. Small changes skip
some steps: on one small job, the full process doubled the cost and gave nearly the same code.

The steps borrow from [mattpocock/skills](https://github.com/mattpocock/skills),
[superpowers](https://github.com/obra/superpowers), [spec-kit](https://github.com/github/spec-kit) and
[harness engineering](https://martinfowler.com/articles/harness-engineering.html).

## Tech stack

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stack-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/stack-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-wide-dark.svg">
  <img alt="Tech stack. AI: Claude, Gemini, Claude Code. Languages: Python, SQL, TypeScript, JavaScript. Data: BigQuery, PostgreSQL, DuckDB, SQLite, Tableau. Apps: Next.js, React, Tailwind CSS, FastAPI. Test and run: GitHub Actions, Docker, Vercel, pytest. Notes: Obsidian." src="assets/stack-wide-light.svg" width="100%">
</picture>
</p>

## What I have built

### 1. A BI portal, from the data to the people who use it

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/portal-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/portal-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/portal-wide-dark.svg">
  <img alt="The BI portal in four steps. Data: yesterday’s sales, users and campaigns, from BigQuery and Google Drive. Check: is yesterday complete, and do the parts add up? If not, the last good page stays and an email tells me why. Portal: one website with dashboards, meanings of the numbers, search and request forms. People: they sign in and see only the pages they are allowed to see. When they need something new they ask in the portal, and my team plans and builds it." src="assets/portal-wide-light.svg" width="100%">
</picture>
</p>

People at work open one website for their daily numbers. A late page is annoying, but a wrong one is worse, so the data is
checked before a page changes.

**Does it work?** It is live, and all 1,813 automatic tests of its code pass. The data has its own check every morning. That
check was once too strict and held back a good page for hours, so I turned the mistake into a written rule.

### 2. Jarviz, a voice assistant in Thai and English

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/jarviz-narrow.webp">
  <img alt="Jarviz on a computer and on a phone: a glowing blue ball above the spoken answer. On the computer someone asks in English what to test before releasing an AI feature. On the phone the same question is answered in Thai." src="assets/jarviz-wide.webp" width="100%">
</picture>
</p>

*Real screens with a sample conversation. The speed and cost labels are left out, because in a sample they would not be real.*

Hold the button, ask, and it answers out loud. It remembers earlier conversations, has a daily spending
limit, and says so when a service fails.

**Does it work?** I use it, but have not measured how often it is right.

### 3. My notes, in Obsidian

Obsidian is a notes app that links pages to each other, like a small private Wikipedia. AI keeps these notes, I set the
rules, and Jarviz answers from a copy of them.

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/vault-narrow-dark.webp">
  <source media="(max-width: 600px)" srcset="assets/vault-narrow-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="assets/vault-wide-dark.webp">
  <img alt="My notes in Obsidian, drawn as a graph: 259 dots joined by lines. 120 are sources, 56 ideas, 29 data and systems, 26 guides, 11 maps, 7 definitions of numbers, 10 answers and overviews. Five rules: sources stay as they arrived, one page holds one idea, each fact names its source, every page is linked, a script checks each change." src="assets/vault-wide-light.webp" width="100%">
</picture>
</p>

*A real picture of my notes on 24 December 2026, with the page names switched off.*

Reading every note would be slow and expensive, so a search hands the AI only the part that answers the question: about
8,500 characters instead of 125,000.

**Does it work?** For 23 of 27 questions it had never seen, the right page was in the first five results.

### 4. An AI gateway, for when one AI is down

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/gateway-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/gateway-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/gateway-wide-dark.svg">
  <img alt="Three apps, a chatbot, a report writer and a voice assistant, all send their questions to one AI gateway. The gateway hides phone and ID numbers, checks the budget and picks an AI that is working. Claude is down, so Gemini answers." src="assets/gateway-wide-light.svg" width="100%">
</picture>
</p>

An app that uses only one AI stops when that AI stops. The gateway sits between the apps and the AI companies, so each app
connects once, has a backup and a daily spending limit, and sends out fewer private details. The apps in the picture are
examples.

**Does it work?** In tests, yes. With 40 requests at once and budget for 8, exactly 8 went through. It hid 39 of 41 private
details in messages it had never seen. Its tests catch all 33 mistakes planted on purpose; the first round caught 23 of 30.
It has only met simulated AI services so far, not the live ones.

<details>
<summary><b>For engineers: how it works</b></summary>
<br>

- **Works with existing code.** It speaks the OpenAI format, so an app changes one address.
- **Budgets hold under load.** The most a call can cost is reserved in the same transaction that checks the budget,
  then replaced by the real cost.
- **It switches only when switching helps.** An outage or a timeout moves on. A malformed request or a model’s refusal
  does not.
- **You can see why.** Each request leaves an OpenTelemetry trace with its cost and the reason for a switch, never the text.
- **Known gaps.** It does not recognise names or addresses, and SQLite keeps it on one machine. The risks are checked
  against the OWASP list for language models, and the unsolved ones are named.
- **Built with** Python, FastAPI, SQLite and Docker.

</details>

## My AI agents, skills and guides

- **An agent** is an AI with a job: it gets a goal and decides which steps to take.
- **A skill** is a written instruction for one kind of job, so I explain it once and not every time.
- **A guide** is a long page on one subject, such as SQL or presentations. The AI looks things up in it.

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/toolbox-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/toolbox-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/toolbox-wide-dark.svg">
  <img alt="What my AI works with: 7 agents, 97 skills and 26 guides. By subject: Data and SQL 33 skills, 6 guides; Cloud and security 12 skills, 0 guides; Insight and research 10 skills, 6 guides; Slides and writing 10 skills, 4 guides; Strategy and finance 10 skills, 4 guides; Dashboards 8 skills, 3 guides; AI and prompts 8 skills, 2 guides; Keeping the notes 6 skills, 1 guide. 63 skills are written for my own work, 34 come from Google and other open projects." src="assets/toolbox-wide-light.svg" width="100%">
</picture>
</p>

Of the 97 skills, 63 are written for my own work. The other 34 come unchanged from Google and other open projects.

### The seven agents

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/agents-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/agents-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/agents-wide-dark.svg">
  <img alt="7 AI agents by type. Check the work: 3, Code reviewer, Fact checker, Design critic. Remind me: 3, Meeting prep, Unfinished work, Priority board. Talk with me: 1, Jarviz. Jarviz is my own app, the other six run in Claude. All of them report to me, and I decide." src="assets/agents-wide-light.svg" width="100%">
</picture>
</p>

The three that check never wrote the work they read, and they cannot change it.

**Do they work?** The code reviewer once found nine real problems after 115 tests had passed. The fact checker found
mistakes in 2 of 6 new pages. The other five are not measured.

<details>
<summary><b>For engineers: how they are set up</b></summary>
<br>

- **Jarviz** is a web app. The model decides when to search my notes, and answers from what it finds.
- **The three checkers** are Claude Code subagents: each has its own instructions and context, and only the tools to read
  and search.
- **The three reminders** are scheduled Claude sessions. They read, then write me a summary. They send nothing to other people.
- Not counted: Claude Code itself, which writes most of my code, and tools that follow fixed steps, such as the gateway above.

</details>

## What I bring to a team

- **AI designed for a bad day.** I plan for backups, time limits and spending limits from the start.
- **Business and tech in one conversation.** I have worked on long-term strategy with a group’s leadership, and on making
  an API faster.

The project code is private for now. I’m happy to walk you through it.

**[Message me on LinkedIn](https://www.linkedin.com/in/chawitj)**
