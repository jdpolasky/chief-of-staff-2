# Chief of Staff, v2

An AI chief of staff that lives in an Obsidian vault as plain markdown. It keeps track of your calendar, your open commitments, and your rules for how you like to work, and it hands you a morning brief. Built as an ADHD prosthetic by a non-coder with ADHD, for anyone whose reasoning is fine but whose working memory and follow-through aren't.

## Start here

- [`SETUP-HUMANS.md`](SETUP-HUMANS.md): the install, step by step, in plain English. You can also paste it into any AI assistant and say "walk me through this."
- [`SETUP-AI.md`](SETUP-AI.md): the same install, written for your AI to run while you watch.
- [`obsidian-setup.md`](obsidian-setup.md): connect your vault to your AI over MCP. Optional, since your AI can also read the vault as plain files.
- [`docs/notion-vs-obsidian.md`](docs/notion-vs-obsidian.md): why this runs on Obsidian and whether Notion could do the same job.

The install takes about ten minutes and ends with a real morning brief built from your own answers.

## What a brief looks like

A made-up brief for a fictional freelance designer, Maya. With your calendar and mail connected, the brief reads them too; without them, it works from your vault notes.

```
Morning, Maya.

Today
- 10:00 call with the bakery client about the menu redesign.
- Your quarterly tax payment is due. The amount is in your Money notes.

This week
- Thursday: logo drafts due to the bike shop.
- You wanted the dentist booked by Friday. No appointment yet.

The big picture
- Both client jobs build toward the steady retainer work you want by spring.

One next action
- Open the tax payment page and pay it before the 10:00 call.
```

## What it runs on

Any current-generation AI that can read and write files on your computer. Claude Code is the reference case; the other harnesses are wired up but haven't been run in full. The system itself is a folder of plain text files you could open in Notepad. Nothing lives in the AI's own memory, so if you switch models tomorrow, you lose nothing.

It costs a paid subscription to that AI, and nothing else. Whatever your AI reads from your vault goes to the AI company, the same as anything you type to it.

## Why there's a version two

[Version one](https://github.com/jdpolasky/ai-chief-of-staff) went public in spring 2026 and still works. My own private build behind it kept growing until it was a five-thousand-file engine, with jobs that broke quietly and stayed broken until I happened to look. I was spending far too much time maintaining it. In July 2026 I tore it down to the studs.

Version two is built by subtraction. Everything that matters is a markdown file you can open and read. Routine work is done with code, and the model makes the judgment calls. When something breaks and nobody misses it, it moves to an archive folder. The full story is in [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Going deeper

[`OVERVIEW.md`](OVERVIEW.md) is the whole system on one page, written for an AI to read in one pass. [`ARCHITECTURE.md`](ARCHITECTURE.md) and [`docs/laws.md`](docs/laws.md) explain the design and the mistakes behind it. The starter vault, the five example chairs and the adapter files for each AI tool are in [`vault-template/`](vault-template), [`c-suite/`](c-suite) and [`bindings/`](bindings).

**Companion tools, in their own repos.** I designed both of these tools specifically to keep Chief of Staff v2 lean and functional. [BloatBot](https://github.com/jdpolasky/bloatbot) audits your AI workspace: finds the bloat, proposes the cuts, touches nothing without your go. [BuildBot](https://github.com/jdpolasky/buildbot) builds the agents, skills, and tools your setup grows by: interviews you, blueprints on one page, builds only what you approved, proves it while you watch. Neither is required to run the chief of staff.

## Who made this

Built by Joshua Polasky, a strategy and operations consultant. Business first, then AI. If you're an owner or leader who wants help figuring out where AI fits in your business, get in touch: joshua.polasky@gmail.com or [LinkedIn](https://linkedin.com/in/joshuapolasky).

## License

MIT. Take it, fork it, gut it.
