# Agentic Prototyping Learning Lab

A two-day ETM learning lab about LLMs, agents, skills, Open Design, Claude Code, and Codex. The deck is built with Slidev and published as an interactive website.

## View the Deck

[Open the published slides](https://castgryff.github.io/etm-agentic-prototyping-lab/)

## Structure

`slides.md` contains two separated decks in one source file:

- Slides 1-54: two-day overview, room check, Day 1 tool foundations, concrete examples, command walkthroughs, access, safety, and readiness.
- Slides 55-98: Day 2 build lab, team cooperation, object selection, product brief, step-by-step Open Design and coding-agent workflow, QA, and showcase.

## Run

```bash
npm install
npm run dev
```

Open the local URL printed by Slidev, usually `http://localhost:3030`.

## Build HTML

```bash
npm run build
```

The static HTML output is generated in `dist/`. GitHub Actions rebuilds and publishes the deck after every push to `main`.
