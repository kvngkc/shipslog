# Ship's Log

**A free ops kit for solo founders and small software teams.**
Keep your project's memory in a few plain files, so the work survives handovers, holidays, new teammates and every AI chat that forgets what you did yesterday.

> Built from the system the author uses to run their own businesses: every session, human or AI, starts by reading state from files and ends by writing it back.

## What's inside

| File | What it does | How often you touch it |
| --- | --- | --- |
| [`templates/PROJECT.md`](templates/PROJECT.md) | What the product is, who owns it, how you'll know it worked | Once, then rarely |
| [`templates/STATE.md`](templates/STATE.md) | Where things stand right now | Rewritten every session |
| [`templates/DECISIONS.md`](templates/DECISIONS.md) | One line per decision, with the reason, kept forever | Each time you decide something |
| [`templates/PRD.md`](templates/PRD.md) | One-page product requirements for a feature | Before you build something new |
| [`checklists/PESTEL.md`](checklists/PESTEL.md) | The outside forces (law, money, people, tech) that can sink a software product | Before launch, then every quarter |
| [`pestel/`](pestel/) | Country notes for PESTEL, written by the community | When you sell somewhere new |
| [`RULES.md`](RULES.md) | Five working rules that keep the files true | Read once, follow always |
| [`examples/`](examples/) | A filled-in STATE file, so you can see what good looks like | When you're stuck |

## Start in 10 minutes

1. Click **Use this template** (or copy the `templates/` folder into a `docs/` folder in your own repo).
2. Fill `PROJECT.md` once. Fill `STATE.md` now.
3. Add a line to `DECISIONS.md` the next time someone says "let's do X".
4. Start every work session by reading `STATE.md`. End it by rewriting `STATE.md`.
5. Run the PESTEL checklist before launch, and again every quarter.

### Using an AI coding assistant?

Add this to its instruction file (`CLAUDE.md`, `AGENTS.md`, `.cursorrules` or similar):

```
At the start of every session, read docs/STATE.md and docs/PROJECT.md.
At the end, rewrite docs/STATE.md and add any decisions to docs/DECISIONS.md.
Never say something is done without proof (a commit, a test result or a link).
```

## Join in

Ship's Log grows with the people who use it. Improve a template, add one, add your country's PESTEL notes, or post what you shipped this week in **Discussions**. See [CONTRIBUTING.md](CONTRIBUTING.md).

Where this is heading, and how you pick the next step: [ROADMAP.md](ROADMAP.md). Vote in the **Ideas** category in Discussions.

Everything here is free, and always will be.

## Licence

[MIT](LICENSE). Use it, change it, ship it.
