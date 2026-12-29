# Athrun Jin

AI engineer in Melbourne. I build LLM agents and workflow automation, with permission checks in code and a person's approval before the agent does anything other people can see.

## Projects

| Project | What it is | Start here |
|---|---|---|
| [phone-agent](https://github.com/athrunjin/phone-agent-showcase) | An assistant that does errands on a spare Android phone. Every step the model chooses is checked in code first. An action that other people could see stops at a draft, and a reply is sent only after I have confirmed it. | [The four kinds of action](https://github.com/athrunjin/phone-agent-showcase/blob/main/docs/approval-gates.md) |
| [Hold'em Knight](https://github.com/athrunjin/holdem-knight) | A live, open-source web app for organisers of live poker games: a buy-in ledger with settlement, a regular player list and reports. | [The app](https://holdem-knight.pages.dev/) |
| [Agents_Manager](https://github.com/athrunjin/agents-manager-showcase) | The system I use to assign, review and approve work done by AI coding agents across my own software projects. Three roles: a lead, an executor that works from a written brief, and a reviewer that did not write the code. Git hooks stop a few costly slips; the other rules are text that the agents read. | [Which rules are enforced by code](https://github.com/athrunjin/agents-manager-showcase/blob/main/docs/guardrails.md) |
| [finance-lab](https://github.com/athrunjin/finance-lab-showcase) | A personal quantitative research system for US equities. No LLM is in the trading path: indicators, risk checks and order generation are deterministic code. LLMs work in a separate research panel, and code checks every reply. | [What keeps the research panel off the order path](https://github.com/athrunjin/finance-lab-showcase/blob/main/docs/architecture.md) |
| [Mini-game factory](https://github.com/athrunjin/minigame-factory-showcase) | A private project to make small, original web games with AI agents, from market data to a finished game. I set the direction and have the final say. As of December 2026, market data is collected and analysed every day, and production has begun. | [How the team is organised](https://github.com/athrunjin/minigame-factory-showcase#how-the-team-is-organised) |

## How these are built

AI coding agents write most of the code of these projects. I decide what gets built, and I approve every push and every pull-request merge. Before I approve, I read the agent's summary and the test results, and I read the diff when a change touches security or core rules.

Hold'em Knight's code, pull requests and decision records are public. On 25 December 2026 the repository held 67 architecture decision records and more than 140 merged pull requests.

The rules the AI coding agents work under are public in the repository, in [AGENTS.md](https://github.com/athrunjin/holdem-knight/blob/main/AGENTS.md).

What went wrong along the way is written down as well. One example from phone-agent: a safety check that times out could let the action through, because the AI client goes ahead when a check takes too long. The check now has its own, shorter deadline and refuses when it is reached.

## Background

- Master of Artificial Intelligence, Monash University
- Master of Cyber Security, Edith Cowan University

## Contact

LinkedIn: [linkedin.com/in/athrun-jin-b005433b8](https://www.linkedin.com/in/athrun-jin-b005433b8/)
