<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Strategy Scrapbook Skills and the line: Six skills to run a brand project, from the initial request to the approval of the work. On the right, Chocolat the bear at work">
</picture>

# Strategy Scrapbook Skills

**Run a brand project from the initial request to the approval of the work, with AI support in diagnosis, insight, briefing and creative evaluation.**

[Versão em português](README.md)

> **Language note.** The skills and their examples are written in Brazilian Portuguese. They reply in the language you write in.

The package brings together six skills in Portuguese. A skill is a package of instructions that guides an AI agent through a method. Here, the AI asks before answering, separates facts from hypotheses and waits for your decision at each stage.

The skills serve companies that manage their own brand and professionals who work on client brands. No prior knowledge of strategy or AI is required.

## Where to start

| Situation | Request | Skill |
|---|---|---|
| The request already carries a solution, and the problem may be another one | "The client asked for an app. Is that what they need?" | [`strategy-defining-the-problem`](skills/strategy-defining-the-problem/SKILL.md) |
| There is data, but no interpretation | "What should I ask my customers?" | [`strategy-finding-insight`](skills/strategy-finding-insight/SKILL.md) |
| You need to guide a designer, an agency or an AI | "Can you help me write this brief?" | [`strategy-writing-the-brief`](skills/strategy-writing-the-brief/SKILL.md) |
| Several options or conflicting opinions have come in | "Which of the three should I choose?" | [`strategy-evaluating-creative`](skills/strategy-evaluating-creative/SKILL.md) |
| The project is stuck, the budget is short or there is a presentation to give | "I don't have the budget for this. Now what?" | [`strategy-templates`](skills/strategy-templates/SKILL.md) |
| The current stage of the project is unclear | "Can you help me with this project from start to finish?" | [`strategy-scrapbook`](skills/strategy-scrapbook/SKILL.md) |

The first five work independently. The last one shows the path between them and works best with all of them installed.

## Example

![Chocolat marks one of three hanging sheets with a red dot](assets/chocolat-cena.jpg)

A supermarket chain is losing sales to cash-and-carry stores and asks for a loyalty app. The case is fictional.

> **Her:** They asked for a loyalty app. I don't think that's it, but I can't explain why.
>
> **AI:** The fact is the loss of customers, and the app is the solution that came along with it. Let's set the app aside for now. Have people disappeared, or do they keep coming and buy less?

Customers kept coming and bought less. Conversations at the checkout showed that the tiring part of dinner is deciding what to make. The app gave way to a table with the dinner of the day, tested for one week in one store.

Read the [full case on one page](skills/strategy-scrapbook/exemplos/supermercado.md) (in Portuguese).

## Installation

### In the Claude app, without a terminal

1. On the [main page of the repository](https://github.com/diegodcisaac/strategy-scrapbook-skills), click **Code**, then **Download ZIP**. Unzip the file.
2. Open the `skills` folder, choose one of the folders and compress it.
3. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the compressed file. If the menu shows **Customize**, go to Skills, click **+**, then **Create skill** and **Upload a skill**.
4. Repeat the process for the other skills you want to use.
5. Start a conversation and describe the situation.

Code execution must be enabled in the settings. If the menu differs, see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### In Claude Code

```
/plugin marketplace add diegodcisaac/strategy-scrapbook-skills
/plugin install strategy-scrapbook@strategy-scrapbook-skills
```

### In other agents, with a terminal

```bash
npx skills add diegodcisaac/strategy-scrapbook-skills -g
```

Requires [Node.js](https://nodejs.org) 22.20 or later. The `-g` option installs the skills for all projects.

After installing, see the [requests ready to copy](docs/USAGE.md) (in Portuguese).

## Limits

- **Clients, research and numbers come only from your material.** If evidence is missing, the skill says so.
- **The skills guide the request and the evaluation.** Producing the piece is not part of the package.
- **Sales results are not predicted.** The skills suggest small tests before a larger investment.
- **The decisions are yours.**

Before you send client material, remove names, phone numbers and any data that identifies someone.

## Relationship to Estratégia Skills

[Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) helps define what the brand should show, with attention to cultural shifts. This package follows the project from the request to the approval of the work. Both begin with the problem. Choose one to start.

## Credits

The skills grew out of Diego Isaac's study notes on *The Strategy & Planning Scrapbook*, by [Alex Morris](https://stratscraps.substack.com/about), which gathers ideas from many strategists. Alex Morris sells the collection as a [printed book](https://blurb.co.uk/b/10849302-the-strategy-scrapbook-expanded-edition). The texts, tests and examples in this repository are original, and Alex Morris has no connection with the project. Each person's contribution is in [CREDITOS.md](CREDITOS.md) (in Portuguese).

To report an error, [open an issue](https://github.com/diegodcisaac/strategy-scrapbook-skills/issues). Changes are in the [version history](CHANGELOG.md).

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by her ear">

[Diego Isaac](https://diegoisaac.com.br) is a brand strategist who develops AI skills for strategy, branding and communication. Chocolat, the author's personal AI assistant, collaborated on the project. The tale [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html), in Portuguese, imagines how that partnership began.

## License

[MIT](LICENSE).
