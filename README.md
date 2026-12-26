![strategy-scrapbook-skills](assets/banner.png)

# Strategy Scrapbook Skills

> Cinco skills de estratégia de marca + uma orquestradora, destiladas de *The Strategy & Planning Scrapbook* — para agentes de IA que trabalham como estrategistas, não como resumidores.

Five brand-strategy skills plus an orchestrator, distilled from *The Strategy
& Planning Scrapbook — Expanded Edition* (230 slides), for AI agents that work
like strategists, not summarizers.

Built by **Diego Isaac** — brand strategist (*Posicionamento. Narrativa.
Cultura.*) with more than a decade in brand strategy, customer experience,
research and insights, product and business strategy, and data.
More at [diegoisaac.com.br](https://diegoisaac.com.br).

## Why

Most "strategy" prompts produce summaries. The scrapbook's premise is the
opposite: **strategy is taking stuff away until one single powerful thought
remains** (Dave Trott), and the strategist's job is to **provoke, not
summarize** — judged by clarity, brevity and *fertility*.

These skills turn a beloved practitioner scrapbook into structured,
on-demand knowledge an agent can actually apply mid-engagement: frameworks
with their authors' names kept, decision rules, anti-patterns, quick tests —
extracted from the full document, including its image-carried diagrams,
handwriting and worked examples (all 230 pages read visually; page citations
preserved).

## The skills

| Skill | Phase | What it does | Reach for it when… |
|---|---|---|---|
| [`strategy-defining-the-problem`](skills/strategy-defining-the-problem/SKILL.md) | 1 | Finds what is holding a brand back and whether communications can fix it. In Portuguese, with a worked example | a brief arrives pre-solved, growth stalls, nobody agrees why |
| [`strategy-finding-insight`](skills/strategy-finding-insight/SKILL.md) | 2 | Prepares customer conversations, suggests where to look and tests whether a line is an insight or just an observation. In Portuguese, with a worked example | you have data and no idea, or the audience is just an age range |
| [`strategy-writing-the-brief`](skills/strategy-writing-the-brief/SKILL.md) | 3 | Writes a one-page brief that gives direction and leaves room to create, or reviews one you already have. In Portuguese, with templates and a worked example | you need to brief a designer, an agency, a team or an AI |
| [`strategy-evaluating-creative`](skills/strategy-evaluating-creative/SKILL.md) | 4 | Helps you judge a piece, choose between options and give feedback a creator can use. In Portuguese, with a message template and a worked example | you have work to approve, or too many opinions are watering an idea down |
| [`strategy-templates`](skills/strategy-templates/SKILL.md) | 5 | Paragraph presentation frameworks, A Beautiful Constraint, Fast Idea Generator, Question Ladder, Interview Guide, Journey Map, Censydiam, Benefit Ladder, Keller Resonance, Strategy Deck cards | structuring a deck, ideation, research, brand mapping, constraint as fuel |
| [`strategy-scrapbook`](skills/strategy-scrapbook/SKILL.md) | Orchestrator | Entry diagnosis, routing between phases, phase handoffs and gates | starting end-to-end, or stuck and unsure which phase you're in |

Each phase skill is **fully standalone** — its own frameworks, patterns,
glossary slice and quick tests, with handoffs to its siblings named at the
natural transition points. Install one, or all six.

## How the orchestrator routes

```
BECAUSE sentence ──► hidden truth + tension ──► DECISION + brief ──► choose & defend
   (Phase 1)              (Phase 2)                (Phase 3)            (Phase 4)
        ▲                                                              │
        └──────────── loop back when the artifact fails its test ──────┘
              Phase 5 templates plug into every step
```

The orchestrator (`strategy-scrapbook`) diagnoses where you are from the
symptom — pre-solved brief, dead insight lines, circular creative reviews —
loads the right phase skill instead of duplicating it, and guards the
handoffs: the BECAUSE aims the insight hunt, the insight's source picks the
planning type, the brief becomes the contract creative is judged against.
Stuck usually means wrong phase, not weak effort.

**Note:** the orchestrator depends on the five phase skills being installed
alongside it. The phase skills have no dependencies.

## Install

These follow the open [Agent Skills](https://agentskills.io) standard
(`SKILL.md` per skill), so they work in any compatible host — Claude Code,
Codex, GitHub Copilot CLI, Amp, OpenCode, OpenClaw, and others.

```bash
# All six skills, via the cross-agent skills CLI:
npx skills add diegodcisaac/strategy-scrapbook-skills
```

Or manually — copy the skill folders you want into your host's skills
directory, e.g.:

```bash
git clone https://github.com/diegodcisaac/strategy-scrapbook-skills.git
cp -r strategy-scrapbook-skills/skills/* ~/.agents/skills/   # cross-agent root
# Claude Code: ~/.claude/skills/ · Copilot CLI: ~/.copilot/skills/
```

Works in Portuguese or English; framework names and quotes stay in English,
applied in your language.

## How to use

Don't describe the skills. Bring a real problem and let the orchestrator
route:

```text
Use the strategy-scrapbook orchestrator. A regional supermarket chain is
losing share to discounters. The client asked for a loyalty app. I suspect
that's not the problem. Diagnose where we are and start.
```

It will refuse the pre-solved brief and make you finish one sentence first
— the business issue + **BECAUSE** + why it's happening. No BECAUSE, no
research, no brief. That refusal is the product.

Or go straight to a phase. A few prompts that show the range (full worked
examples, EN + PT, in **[docs/USAGE.md](docs/USAGE.md)**):

**Reframe a stuck business (Phase 1, PT):**

```text
Usa strategy-defining-the-problem. SaaS B2B: produto bom, churn baixo,
aquisição travada há 3 trimestres. O time acha que é preço, o fundador
acha que é marca. Define o problema de verdade — Phoenix Checklist e
survivorship bias incluídos.
```

**Audit a dead audience description (Phase 2, PT):**

```text
Usa strategy-finding-insight. Público atual: "Mulheres 30–45, classe B,
mães, valorizam praticidade e qualidade." Audita Boring vs Vivid e
reescreve como cena. Depois força: "We thought X but it's really Y."
```

**Force a brief to decide (Phase 3, EN):**

```text
Use strategy-writing-the-brief. Insight: "We thought people plan dinner,
but really they decide at 6pm, tired, in front of an open fridge."
Kernel, one comms focus, and answer out loud: What DECISION have you made?
```

**Defend creative from dilution (Phase 4, EN):**

```text
Use strategy-evaluating-creative. Four feedback rounds added a mascot, a
jingle and a promo to a simple idea. Whole-dog check, then tell me what
to defend and what to kill.
```

**Turn a constraint into fuel (Phase 5, EN):**

```text
Use strategy-templates. Media budget is 10% of the category leader's, no
TV. How can we make this constraint beautiful? Run the We Can If wheel.
```

The pattern: name the skill (or the orchestrator), bring the real
situation, and let the frameworks do the pushing — BECAUSE framing,
Discovery Brief, Kernel + DECISION, noticeable/memorable/irrefutable,
A Beautiful Constraint. Stuck usually means wrong phase, not weak effort;
the orchestrator's symptom table in [docs/USAGE.md](docs/USAGE.md) routes
you in seconds.

## Attribution & honesty

*The Strategy & Planning Scrapbook* is a compilation by
[Alex Morris](https://stratscraps.substack.com/about), who collects frameworks
from named practitioners and sells it as
[a printed book](https://blurb.co.uk/b/10849302-the-strategy-scrapbook-expanded-edition). Those frameworks belong to their authors: Byron Sharp,
Richard Rumelt, David Ogilvy, Dave Trott, Mark Pollard, Kevin Lane Keller,
Phil Barden, Adam Morgan & Mark Barden, FCB, BBH, and many others, credited
inline throughout.

This repository is **structured study notes / extraction** — frameworks,
decision rules and tests reorganized for agent use — not the source text.
Quotes are short and attributed. No affiliation with or endorsement by the
scrapbook's compiler or any framework author is claimed. If you love this
material, start with Alex Morris's book and then the originals: *How Brands Grow*, *Good Strategy, Bad
Strategy*, *Ogilvy on Advertising*, *Creative Mischief*, *A Beautiful
Constraint*, *Decoded*.

Known limits: a handwritten strategy wall in the source is largely illegible
beyond fragments; some tiny-print annotations are paraphrased (percentages
and labels exact); a few uncaptioned image-only pages are recorded without
interpretation; source typos are preserved and flagged.

## License

MIT for the structuring/extraction work in this repository — see
[LICENSE](LICENSE). The source material and the frameworks themselves remain
their respective authors'.

---

*Diego Isaac · [diegoisaac.com.br](https://diegoisaac.com.br) —
Posicionamento. Narrativa. Cultura.*
