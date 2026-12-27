<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Strategy Scrapbook Skills and the line: Six skills that follow the work from a confusing request to an approved piece. On the right, Chocolat the bear at work">
</picture>

# Strategy Scrapbook Skills

**Take brand work from a confusing request to an approved piece, with AI thinking alongside you.**

[Versão em português](README.md)

> **Language note.** The skills and their examples are written in Brazilian Portuguese. They reply in the language you write in.

## What it does

![Chocolat marks one of three hanging sheets with a red dot](assets/chocolat-cena.jpg)

A skill is a set of instructions that teaches an AI how to do a job. With these six, it asks before answering, separates facts from guesses and waits for your decision at each step.

| What is going on | Which one helps |
|---|---|
| Someone asked for a solution and you suspect the problem is something else | [`strategy-defining-the-problem`](skills/strategy-defining-the-problem/SKILL.md) |
| You have data and no idea | [`strategy-finding-insight`](skills/strategy-finding-insight/SKILL.md) |
| You need to brief a designer, an agency or an AI | [`strategy-writing-the-brief`](skills/strategy-writing-the-brief/SKILL.md) |
| The options are in, or everyone has an opinion | [`strategy-evaluating-creative`](skills/strategy-evaluating-creative/SKILL.md) |
| You are stuck, short on budget or have to present | [`strategy-templates`](skills/strategy-templates/SKILL.md) |
| You do not know where you are in the work | [`strategy-scrapbook`](skills/strategy-scrapbook/SKILL.md) |

The first five work on their own. The last one shows the way between them and works best with all of them installed. See [the full case on one page](skills/strategy-scrapbook/exemplos/supermercado.md), about an invented supermarket (in Portuguese).

They do not make up customers, research or numbers. They do not create the piece and do not predict sales. Remove names and personal details before sending customer material.

## Installation

In Claude Code:

```
/plugin marketplace add diegodcisaac/strategy-scrapbook-skills
/plugin install strategy-scrapbook@strategy-scrapbook-skills
```

In other agents, with [Node.js](https://nodejs.org) 22.20 or newer:

```bash
npx skills add diegodcisaac/strategy-scrapbook-skills -g
```

In the Claude app, compress each folder inside `skills` that you want to use and upload it. See the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Credits and license

These skills grew out of Diego Isaac's study notes on *The Strategy & Planning Scrapbook*, by [Alex Morris](https://stratscraps.substack.com/about), who sells it as [a printed book](https://blurb.co.uk/b/10849302-the-strategy-scrapbook-expanded-edition). The text, tests and examples here are original, and Alex Morris is not affiliated with this project. Details in [CREDITOS.md](CREDITOS.md) (in Portuguese).

Made by [Diego Isaac](https://diegoisaac.com.br), a brand strategist exploring AI, with the help of Chocolat, the personal AI assistant you see in the pictures. [MIT](LICENSE).
