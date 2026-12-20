# How to use the Strategy Scrapbook Skills

> Cinco skills de estratégia + uma orquestradora. Instale, cole um prompt,
> e seu agente para de resumir e começa a provocar.

Five phase skills plus an orchestrator, distilled from *The Strategy &
Planning Scrapbook — Expanded Edition*. This guide gets you from install to
your first real session in about a minute, then shows worked examples for
every skill — in English and Portuguese, because strategy happens in both.

The premise, in one line: **strategy is taking stuff away until one single
powerful thought remains** (Dave Trott). These skills make your agent work
that way — reframing problems instead of accepting them, hunting truths
instead of reciting facts, forcing a decision instead of surveying options.

---

## 60-second quickstart

**1. Install** (any host that supports the open
[Agent Skills](https://agentskills.io) standard):

```bash
npx skills add diegodcisaac/strategy-scrapbook-skills
```

Or manually:

```bash
git clone https://github.com/diegodcisaac/strategy-scrapbook-skills.git
cp -r strategy-scrapbook-skills/skills/* ~/.agents/skills/
```

| Host | Skills directory |
|---|---|
| Cross-agent root (Codex, Amp, OpenCode, OpenClaw default) | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |
| GitHub Copilot CLI | `~/.copilot/skills/` (also reads `~/.agents/skills/`) |
| OpenCode | `~/.agents/skills/` or `~/.config/opencode/skills/` |
| OpenClaw | `~/.openclaw/skills/` |

Install all six, or just the phase you need — each phase skill is fully
standalone. Only the orchestrator (`strategy-scrapbook`) needs the other
five alongside it.

**2. Paste your first prompt.** Don't describe the skills; just bring a real
problem:

```text
Use the strategy-scrapbook orchestrator. A regional supermarket chain is
losing share to discounters. The client asked for a loyalty app. I suspect
that's not the problem. Diagnose where we are and start.
```

**3. Watch it refuse the pre-solved brief.** The orchestrator routes you to
Phase 1, and Phase 1 makes you finish one sentence before anything else:
the business issue + **BECAUSE** + why it's happening. No BECAUSE, no
research, no brief. That refusal is the product.

---

## The mental model

Strategy, in this scrapbook, is a sequence of five moves — four phases in
order, plus a toolbox that plugs into all of them:

```
BECAUSE sentence ──► hidden truth + tension ──► DECISION + brief ──► choose & defend
   (Phase 1)              (Phase 2)                (Phase 3)            (Phase 4)
        ▲                                                              │
        └──────────── loop back when the artifact fails its test ──────┘
              Phase 5 templates plug into every step
```

Each phase ends in an **artifact**. If the artifact doesn't exist, the phase
isn't done:

| Phase | Skill | Artifact that ends it |
|---|---|---|
| 1. Defining the Problem | `strategy-defining-the-problem` | One BECAUSE sentence + problem type (Category / Product / Culture / Brand) + way-in |
| 2. Finding Insight | `strategy-finding-insight` | One insight: hidden human truth + tension + feeling, sayable in small words |
| 3. Writing the Brief | `strategy-writing-the-brief` | Kernel (Diagnosis → Guiding Policy → Coherent Actions) + the stated DECISION + one comms focus |
| 4. Evaluating the Creative | `strategy-evaluating-creative` | A judgment: choose and defend undiluted, kill, or loop back |
| 5. Templates | `strategy-templates` | The right stolen template, applied inside the phase you're in |
| — | `strategy-scrapbook` (orchestrator) | Entry diagnosis, routing, handoff checks between phases |

### Symptom → skill routing

You don't need to know which phase you're in. Describe the symptom; the
orchestrator routes. Or route yourself:

| You say… | You're in… |
|---|---|
| "The client asked for X" / "growth stalled, nobody agrees why" | Phase 1 — the brief arrived pre-solved |
| "We have tons of research and no idea" | Phase 2 — facts, observations, averages; no truth with tension |
| "The insight is good but the brief is a summary" | Phase 3 — no DECISION, no fertility |
| "Feedback rounds are sanding the idea down" | Phase 4 — or the Phase 3 brief was too vague to defend with |
| "I need a deck structure / ideation method / brand model" | Phase 5 — templates, any time |
| "We're stuck" | Wrong phase, usually. Stuck rarely means weak effort |

Two routing rules worth internalizing:

- **Never skip Phase 1.** If you can't finish "…BECAUSE…", you don't have a
  problem yet.
- **Templates are not a phase you graduate to.** Pull them into the phase
  you're in — the templates skill says which template serves which phase.

---

## Before / after: what changes

Same request, two agents. The request:

> "Help me write a brief for a supermarket chain losing share to discounters."

**Without the skills** — a competent summary:

> **Objective:** Increase market share and customer loyalty.
> **Target audience:** Families aged 25–54 who value quality and price.
> **Key message:** Fresh products, fair prices, close to home.
> **Deliverables:** Campaign across TV, social and in-store…

Nothing is wrong. Nothing is strategy. It restates the client's problem,
targets an average person who doesn't exist, and briefs all six comms focus
areas at once.

**With the skills** — the agent pushes back first:

> Before the brief: what's the BECAUSE? "Losing share to discounters" is a
> symptom. Three candidate frames:
> 1. …BECAUSE shoppers now plan the big shop around the discounter and only
>    top up here — you're the expensive convenience store. (Category)
> 2. …BECAUSE your fresh quality is real but invisible at the shelf edge,
>    where the decision happens. (Brand)
> 3. …BECAUSE "local and trusted" stopped meaning anything when the
>    discounter opened next door with the same claim. (Culture)
> Which one can communications actually move? My bet is #1 — and if so, a
> loyalty app treats the symptom.

That is the whole difference: **provoke, don't summarize** — judged by
clarity, brevity and *fertility* (does it generate work, or just describe?).

---

## Worked examples

Two per phase skill, then one full end-to-end run. Each shows the exact
prompt to paste, what the agent does with the skill, a sample of good
output (illustrative), and the handoff. Prompts are labeled **EN** or
**PT** — framework names stay in English either way; the work happens in
your language.

### Phase 1 — Defining the Problem

#### Example 1.1 (EN): The pre-solved brief

**Paste:**

```text
Use strategy-defining-the-problem. Client: regional supermarket chain,
14 stores, losing share to discounters for 2 years. Their ask: "build us
a loyalty app like the big chains." Reframe this before we accept it.
```

**What the agent does:** Refuses the assignment as stated ("the actual need
is rarely what's stated"). Runs **BECAUSE framing** — business issue +
BECAUSE + why — and classifies candidates against the **4 problem types**
(Category / Product / Culture / Brand). Checks the frame against Sharp's
**Seven Rules for Brand Growth** (are they reaching all category buyers?
easy to buy? distinctive assets? giving excuses not to buy?) and maps
**Category Entry Points** (why/when/where/with whom/with what people buy
groceries) to find where the chain actually enters the repertoire.

**Sample output:**

> The app is a Product answer to what looks like a Category problem.
> Candidate frame: "Despite the best fresh counters in the region, the
> chain keeps losing the weekly shop BECAUSE families now anchor on the
> discounter for the big shop and treat you as the expensive top-up."
> That's a repertoire problem (Sharp: reach all buyers, be easy to buy),
> not a loyalty-mechanics problem. An app rewards the already-loyal;
> growth comes from light and non-buyers. Way-in: win back one Category
> Entry Point — the Friday "what's for dinner" shop — where fresh quality
> is the decision, not price.

**Handoff:** BECAUSE sentence + problem type (Category) + way-in → Phase 2's
Discovery Brief validates or kills the BECAUSE.

#### Example 1.2 (PT): Crescimento travado, ninguém concorda por quê

**Cole:**

```text
Usa strategy-defining-the-problem. SaaS B2B de gestão financeira para
PMEs: produto bom, churn baixo, mas aquisição travou há 3 trimestres.
O time acha que é preço, o fundador acha que é marca, vendas acha que é
falta de feature. Me ajuda a definir o problema de verdade.
```

**O que o agente faz:** Roda o **Phoenix Checklist** (CIA) sobre as três
hipóteses concorrentes — especialmente "What *isn't* the problem?", "Can
the rules be changed?" e "Have you seen this in slightly different form?"
— e o teste de **survivorship bias**: o que os dados não conseguem mostrar
(os clientes que nunca chegaram não aparecem no CRM; blindar onde não há
buracos). Classifica: problema de Category, Product, Culture ou Brand?

**Saída típica:**

> As três hipóteses olham para quem já entrou. O dado que falta é quem
> nunca considerou vocês (survivorship bias). Frame candidato: "Apesar de
> reter quem entra, a aquisição travou BECAUSE vocês são descritos como
> 'software de gestão financeira' — a mesma frase de 40 concorrentes — e
> ninguém lembra de vocês no momento da dor." Isso é Brand (distintividade
> e disponibilidade mental, Sharp), não preço nem feature. Teste rápido:
> peçam a 10 PMEs "cite 3 softwares para organizar o caixa", sem dica —
> se vocês não aparecem, o problema é memória, não produto.

**Handoff:** BECAUSE + tipo (Brand) → Phase 2 caça a verdade humana por
trás da dor do caixa da PME.

---

### Phase 2 — Finding Insight

#### Example 2.1 (EN): The heritage brand nobody notices

**Paste:**

```text
Use strategy-finding-insight. Problem (Phase 1 output): a 90-year-old
soap brand with loyal older buyers is invisible to under-35s BECAUSE it
reads as "my grandmother's soap" — trusted, never chosen. Write the
Discovery Brief and tell me where you'd hunt that competitors aren't.
```

**What the agent does:** Writes the **Discovery Brief** first — the
questions research must answer before an informed brief can exist (what's
worked in the category, who non-buyers are, why they aren't buying,
category advertising conventions to follow or break, what the product says
about the buyer). Then designs the hunt with **research differently** (FCB)
and **intellectual mischief**: talk to people who understand the target
instead of only the target, adjacent disciplines, historical work,
least-connected sources. Applies **Define Who You Don't Want to Be**
(BBH/FDR: "judge me by my enemies") to sharpen who this brand refuses to
be.

**Sample output (excerpt):**

> Discovery questions that matter most: What does choosing this soap say
> about a 28-year-old — to herself, to a partner who sees the bathroom
> shelf? Which category conventions scream "young" (fragrance names,
> shower-gel theatre) and which could we break? Where I'd hunt: not soap
> buyers — perfumers, hotel housekeepers, people who buy "old" things on
> purpose (vinyl, film cameras). Enemy candidate: not another soap —
> the idea that care = novelty. If the insight survives, it should pass
> the reaction test: "Oh fuck, that's true!"

**Handoff:** insight + its primary source → Phase 3. Source matters: a
Category Convention insight routes to Disruption; a Tension insight to
Cultural Strategy.

#### Example 2.2 (PT): Auditoria Boring/Vivid da descrição de público

**Cole:**

```text
Usa strategy-finding-insight. Nossa descrição de público: "Mulheres
30–45, classe B, mães, valorizam praticidade e qualidade, buscam
equilíbrio entre vida pessoal e profissional." Audita isso e reescreve.
Produto: refeições prontas congeladas premium.
```

**O que o agente faz:** Aplica o teste **Boring vs Vivid** — cada linha da
descrição ganha o veredito; se é BORING, não há cena que a criação possa
dramatizar. Ataca o **danger of averages** (o agregado descreve ninguém) e
reescreve como cena específica, no espírito do exemplo Häagen-Dazs do
scrapbook (o sorvete escondido dos filhos, dividido com o marido depois
que eles dormem — segredo, ritual, culpa, prazer). Depois força o padrão
do Pollard: **"We thought X but it's really Y."**

**Saída típica:**

> Veredito: BORING em todas as linhas — é demografia, não pessoa.
> Reescrita vivid: "Ela compra a lasanha 'para a família', mas guarda uma
> porção escondida atrás do gelo para comer sozinha, em pé, na frente da
> geladeira aberta, nos 4 minutos em que ninguém pede nada dela."
> Pollard: "We thought she buys ready meals to save time, but really she
> buys four minutes in which she is not anyone's mother." Tem tensão?
> Tem. Dá para dizer em palavras pequenas? Dá. Passa no reaction test?

**Handoff:** insight com tensão + fonte (Consumer/Tension) → Phase 3 vira
proposição do brief.

---

### Phase 3 — Writing the Brief

#### Example 3.1 (EN): From insight to a brief with a DECISION

**Paste:**

```text
Use strategy-writing-the-brief. Problem: supermarket chain losing the
weekly shop BECAUSE families anchor on the discounter and treat us as the
expensive top-up. Insight: "We thought people plan dinner, but really
they decide at 6pm, tired, in front of an open fridge." Write the brief.
```

**What the agent does:** Builds Rumelt's **Kernel** — Diagnosis → Guiding
Policy → Coherent Actions — then answers Pollard's question out loud:
**"What DECISION have you made?"** Picks **one** of the **6 comms focus
areas** (Top of Mind / Attribute / Benefit / Territory / Value / Role)
instead of briefing all six. Runs **Truth, BUT Opposing Truth** for brand,
consumer and culture. Matches planning type to insight source (Consumer
insight → Classic Planning). Judges its own brief by **clarity, brevity
and fertility** — and rewrites the strategy line Pollard-style until it
sparks.

**Sample output (excerpt):**

> **Diagnosis:** We don't lose on price; we lose the 6pm decision. The
> discounter owns the planned shop; nobody owns the unplanned one.
> **Guiding Policy:** Stop competing for the weekly shop. Own "tonight."
> **DECISION:** We will be the answer to "what's for dinner?" within
> 10 minutes of home — fresh counter, three-ingredient ideas, no queue
> theatre. Focus area: **Role** (the brand's role in the evening), not
> Attribute. Truth: people love cooking. BUT opposing truth: at 6pm they
> love being rescued from cooking. Sparkplug word: **tonight**.

**Handoff:** Kernel + DECISION + one focus → Phase 4 judges creative
against this contract, not against taste.

#### Example 3.2 (PT): Posicionamento que não é genérico

**Cole:**

```text
Usa strategy-writing-the-brief. SaaS financeiro para PMEs, insight:
"We thought donos de PME querem controle financeiro, but really eles
querem dormir sem medo do dia 5." Escreve o posicionamento e testa o
brief nas 11 perguntas da FCB.
```

**O que o agente faz:** Usa o **Positioning Statement Template** (FOR /
IS A / WHICH PROVIDES / UNLIKE / WHICH PROVIDES — benefício contra
benefício, não feature contra feature). Depois interroga a estratégia
com as **11 perguntas da FCB**: Truth, Insight, Tension, Surprise,
Brevity, Simplicity (sua sobrinha de 10 anos entenderia?), Bulletproof,
Reconcile, Endgame, **Sparkplug** (a palavra única que acende tudo),
Metaphor. Reescreve a linha em vários padrões do Pollard ("People
believe X, but Y is actually true"; "Despite ____, you ____") e aplica os
dois contrapesos: **"SAY IT IN PLAIN ENGLISH (NOW SAY IT IN SPANISH)"** e
**"MAKE IT WEIRDER"**.

**Saída típica:**

> FOR donos de PME que fecham o mês no escuro, [produto] IS A vigia do
> caixa WHICH PROVIDES a certeza de que o dia 5 está pago, UNLIKE
> softwares de gestão WHICH PROVIDE relatórios que ninguém abre.
> FCB: Truth ✓ · Tension ✓ (controle × medo) · Sparkplug: **"dia 5"** ·
> Simplicity: "ele avisa antes de faltar dinheiro" — a sobrinha entende.
> Brevity: 3 frases ✓. Surprise: fraca — todo mundo promete "tranquilidade";
> o estranho aqui é nomear o dia. MAKE IT WEIRDER: e se a marca só
> falasse no dia 4?

**Handoff:** brief como contrato → Phase 4 defende o trabalho quando
bater o frio na barriga do cliente.

---

### Phase 4 — Evaluating the Creative

#### Example 4.1 (EN): Three routes walk into a review

**Paste:**

```text
Use strategy-evaluating-creative. Brief contract: own "tonight" for the
6pm dinner decision; focus = Role; sparkplug = tonight. Three routes:
A) price-comparison film vs discounter. B) "Dinner, decided" — 15-second
films, one per weekday, each ending at our fresh counter. C) celebrity
chef manifesto about local food. Judge them.
```

**What the agent does:** Applies **Present Ideas Like Netflix** first — can
each route be named + described in ~140 characters? Then Ogilvy's three
tests: **noticeable, memorable, irrefutable** (assuming the viewer knows
nothing about you). Checks **attention by contrast** (Barden: the eye goes
to the deviant) and **get to the chorus** (hook in the first 15 seconds).
Wears the strategy hat, not the client hat: on strategy, not on checklist
(FCB). Explains problems, doesn't prescribe solutions.

**Sample output:**

> **A** is on-checklist, off-strategy: it fights the discounter's war on
> price — the exact frame the brief decided to leave. Kill.
> **C** is lobster butter before the lobster: famous face, no 6pm
> decision in sight. Kill, or park for a brand campaign we didn't brief.
> **B** is the brief, alive: log line survives ("Dinner, decided — five
> weeknights, five rescues, one fresh counter"), chorus at second 2,
> noticeable by contrast with every price film in the category. Choose B.
> Then defend it undiluted (McTavish): the first feedback round will try
> to add a price endline. That's a different idea wearing B's clothes.

**Handoff:** judgment — choose and defend, kill, or loop. If B had no
tension, the loop goes back to Phase 2, not to more feedback.

#### Example 4.2 (PT): O feedback que está diluindo a ideia

**Cole:**

```text
Usa strategy-evaluating-creative. A ideia aprovada era simples, mas já
foram 4 rodadas de feedback: entrou um personagem, um jingle, uma
promoção e um disclaimer gigante. Cada pedido isolado parece razoável.
Me ajuda a avaliar e a defender.
```

**O que o agente faz:** Roda o **whole-dog check**: cabeça, 4 patas, rabo,
corpo — todas as caixas marcadas e o cachorro morre. Aplica a carta da
**McTavish** (choose-and-defend): ideia boa tem coração; se complicou,
mata; se os goalposts moveram, mata; escolher é compromisso — não diluir,
defender. E o diagnóstico do Trott: trabalho "right" — debatido,
pesquisado e re-briefado até ficar certo e invisível. Tédio é o pecado
capital; o recibo de leitura ("Read 3:06 AM") é o fracasso silencioso:
visto, não movido.

**Saída típica:**

> Cada rodada foi "razoável"; o conjunto não vive mais (whole-dog).
> Pergunta de contrato: qual linha do brief pede personagem, jingle ou
> promoção? Nenhuma — o brief é a primeira linha de defesa. Minha
> recomendação: voltar à versão aprovada, testar noticeable / memorable /
> irrefutable nela, e tratar cada adição como o que ela é — uma ideia
> nova disputando com a escolhida, não um "ajuste". Se a versão original
> não empolga nem assusta ninguém na sala, aí sim: murder it e recomeça.

**Handoff:** defender sem diluir — ou loop honesto para a fase que falhou.

---

### Phase 5 — Templates (the toolbox)

#### Example 5.1 (EN): A Beautiful Constraint on a tiny budget

**Paste:**

```text
Use strategy-templates. Constraint: heritage soap brand, media budget is
10% of the category leader's, no TV. Turn the constraint into fuel.
```

**What the agent does:** Runs **A Beautiful Constraint** (Morgan &
Barden): centre question — "How can we make this constraint beautiful?"
— through Mindset (Victim → Neutralizer → Transformer; break path
dependence), Method (propelling questions; the **"We Can If" wheel** with
its 9 sentence-starters; creating abundance) and Motivation (activating
emotions). Diagnoses stalled change with the **change equation**:
Pressure + Vision + Capacity + Workplan — name the missing element to
predict the failure mode (Slow Death / Anarchy / Nervous Breakdown /
Great Hype, No Results).

**Sample output (excerpt):**

> Victim framing: "we can't afford to be seen." Transformer framing:
> "we're the only soap that can't afford to shout — so we whisper where
> it counts." We Can If: *we substitute* bathrooms for billboards (hotels,
> gyms, guest bathrooms — the shelf where the choice is actually seen);
> *we use other people to* carry it (the grandmothers who already do —
> make them the medium, not the target); *we think of it as* a heirloom,
> not a consumable. Missing element check: you have Pressure and Vision;
> Capacity is the risk — one person can't run 200 bathroom partnerships.
> That's your Nervous Breakdown to design around.

**Handoff:** constraint reframed → back into whichever phase you're in;
templates serve phases, they don't replace them.

#### Example 5.2 (PT): Ideação travada + estrutura do deck

**Cole:**

```text
Usa strategy-templates. Duas coisas: (1) ideação travada para o SaaS do
"dia 5" — roda o Fast Idea Generator; (2) vou apresentar a estratégia
para um board cético que quer ver o trabalho — qual framework de
apresentação e com qual pacing?
```

**O que o agente faz:** (1) Aplica as **9 abordagens do Fast Idea
Generator** às "regras normais" da categoria — Inversion, Integration,
Extension, Differentiation, Addition, **Subtraction**, Translation,
Grafting, Exaggeration — quantidade primeiro, julgamento depois. (2)
Decide o quadrante antes dos slides: inspirar ou convencer? recomendação
firme ou suave? Board cético que quer ver o trabalho = Convince + Firm =
**Insight Synthesis** (Paragraph Project), pacing 20/20/20/20/20. Um
typology, compromisso total — misturar embaralha.

**Saída típica:**

> Fast Idea (recorte): **Subtraction** — e se o software não tivesse
> dashboard nenhum, só um aviso no dia 4? **Inversion** — em vez de o
> dono ir ao sistema, o sistema vai ao dono, no WhatsApp, com uma frase.
> **Exaggeration** — garantia pública: "se faltar no dia 5 e a gente não
> avisou, a mensalidade é nossa." Deck: Insight Synthesis — abertura/
> método 20%, verdade da categoria 20%, verdade do consumidor 20%,
> verdade da empresa/produto 20%, fechamento 20% montando o modelo peça
> por peça. Nada de Brand Journey aqui: board cético não quer arco de
> filme, quer ver a conta.

**Handoff:** ideias geradas → Phase 4 julga; deck estruturado → vende o
brief da Phase 3.

---

### End-to-end: one engagement, all five phases (PT)

The orchestrator's job: diagnose, route, guard the handoffs. One session,
one heritage brand, start to judgment.

**Cole:**

```text
Usa strategy-scrapbook (orquestradora). Marca de sabonete de 90 anos,
compradores fiéis mais velhos, invisível para menores de 35. O cliente
pediu "uma campanha jovem, com influenciadores". Conduz o processo
inteiro comigo, fase a fase, e não me deixa pular etapa.
```

**Como a sessão anda:**

**Diagnóstico de entrada.** Sintoma: brief pré-resolvido ("campanha jovem
com influenciadores" é a solução disfarçada de pedido). Rota: Phase 1.
Regra da casa: nunca pular a Phase 1.

**Phase 1 — Defining the Problem.** BECAUSE framing + 4 problem types +
Category Entry Points (quando/onde/com quem sabonete entra na vida de
alguém de 28 anos?).

> Frame: "Apesar de 90 anos de confiança, a marca é invisível para
> menores de 35 BECAUSE ela mora na categoria 'casa da avó' — respeitada,
> nunca escolhida." Tipo: Brand (com um pé em Culture). Way-in: o
> banheiro de hóspedes — onde a marca é vista, cheirada e julgada por
> quem nunca compraria.

*Gate:* BECAUSE em uma frase, alavanca que comunicação move. ✓

**Phase 2 — Finding Insight.** Discovery Brief antes da pesquisa;
intellectual mischief (perfumistas, camareiras de hotel, quem compra
coisas "velhas" de propósito); enemies definidos.

> Insight: "We thought jovens rejeitam o sabonete da avó, but really eles
> têm vergonha de admitir que o cheiro os acalma." Tensão: ironia ×
> conforto. Fonte primária: Tension → planejamento Cultural Strategy na
> próxima fase. Reaction test: passa.

*Gate:* verdade escondida + tensão + sentimento, em palavras pequenas;
descrição de público VIVID, não BORING. ✓

**Phase 3 — Writing the Brief.** Kernel + DECISION + um foco dos 6 +
Truth BUT Opposing Truth.

> Diagnosis: o problema não é idade, é permissão. Guiding Policy: parar
> de pedir desculpas pelos 90 anos; transformar herança em cumplicidade.
> DECISION: seremos o sabonete que você finge que comprou "para as
> visitas". Foco: **Territory** (o mundo ao redor da marca — a casa que
> recebe). Sparkplug: **visitas**. Brief julgado por clarity, brevity e
> fertility — e escrito como contrato para defender depois.

*Gate:* DECISION declarada, UM foco, história em ≤10 citações de
consumidor. ✓

**Phase 4 — Evaluating the Creative.** Netflix test (nome + ~140
caracteres), noticeable/memorable/irrefutable, whole-dog check.

> Rota apresentada: "Para as visitas" — filmes curtos de gente comprando
> o sabonete "para o banheiro de hóspedes" e usando escondido. Log line
> vive, contraste com a categoria (todo mundo grita juventude; nós
> sussurramos cumplicidade), coro nos primeiros segundos. Escolher e
> defender sem diluir: a primeira rodada de feedback vai pedir um
> influenciador jovem. Isso é outra ideia vestida com a roupa desta.

*Gate:* noticeable, memorable, irrefutable; cachorro inteiro vivo. ✓

**Phase 5 — Templates, plugados no caminho.** A Beautiful Constraint
(orçamento de mídia pequeno → banheiros como mídia), Idea Charter para
apresentar a rota, Insight Synthesis para vender ao board. Templates não
são uma fase final; entraram quando foram necessários.

**Loop, se precisar:** se a criação voltar sem tensão, o insight era
observação → volta à Phase 2. Se voltar fora da estratégia, o brief era
vago ("go north") → volta à Phase 3. Travado = fase errada, não esforço
fraco.

---

## Power moves

Small prompts that punch above their weight, once the skills are loaded:

- **Force the DECISION.** "What DECISION have you made? One sentence, no
  survey of options." (Pollard.) If the agent lists options, it hasn't
  decided; neither have you.
- **Anti-pattern check.** "Run the anti-patterns from the phase we're in
  against this draft and tell me which ones we're committing." Each skill
  names its own traps — shrink-wrapped people, observation dressed as
  insight, lone-wolf strategy, "right" work, blended frameworks.
- **Boring/Vivid audit.** Paste any audience description: "Label every
  line BORING or VIVID. Rewrite the boring ones as scenes." Works on
  personas, segments, even job descriptions.
- **Beautiful Constraint on a tiny budget.** "Budget is 10% of the
  leader's. How can we make this constraint beautiful? Run the We Can If
  wheel." Then ask which change-equation element is missing.
- **Chain phases in one session.** "Phase 1 output is locked. Move to
  Phase 2 and write the Discovery Brief from this BECAUSE." The artifacts
  are the handoffs; name them and the agent carries them.
- **Templates as plug-ins, mid-phase.** Stuck in Phase 2? "Pull the
  Question Ladder and Interview Guide from strategy-templates and design
  next week's interviews." Stuck in Phase 4? "Structure this review with
  Thinking Hats."
- **The rewrite drill.** "This strategy line is correct and dead. Rewrite
  it 10 ways, Pollard patterns." Then: "SAY IT IN PLAIN ENGLISH. NOW MAKE
  IT WEIRDER."
- **Phoenix when inherited.** "This problem was handed to me. Phoenix
  Checklist — especially: what *isn't* the problem, and can the rules be
  changed?"
- **Whole-dog before the next feedback round.** "Before we take round 5:
  whole-dog check. Does the assembled thing still live?"
- **Cascade the goals.** "Cascade Goals check: Business → Marketing →
  Communication → Campaign. 'How?' down, 'What for?' up. Where does the
  chain break?" Pairs with Profit Sources: sell more, or spend less —
  which one is this, honestly?

---

## FAQ

**The skill didn't trigger. What do I do?**
Invoke it by name: "Use strategy-finding-insight…" Hosts match skills by
description; naming the skill removes all doubt. The orchestrator is the
safest default when you're unsure: "Use strategy-scrapbook and diagnose
where we are."

**Can I use just one phase?**
Yes — each phase skill is standalone, with its own frameworks, patterns,
glossary slice and quick tests. Only the orchestrator depends on the five
siblings. Plenty of people will live in Phase 3 (briefs) or Phase 5
(templates) alone.

**Portuguese or English?**
Both. Framework names and quotes stay in English (precision matters —
"the Phoenix Checklist" is not "some questions"); the work happens in
your language. Prompt in Portuguese, get Portuguese back, with BECAUSE,
Kernel and Sparkplug intact.

**The agent summarized instead of provoking. Why?**
Probably no skill was loaded, or the prompt asked for a summary. Re-anchor:
"Provoke, don't summarize. Judge by clarity, brevity and fertility. What
DECISION have you made?" The skills carry that instruction; invoking by
name loads it.

**How do I update?**
Re-run the install command, or `git pull` and copy again. The skills are
plain Markdown — diff them, fork them, make them yours.

**Where does this material come from?**
*The Strategy & Planning Scrapbook — Expanded Edition*, a third-party
compilation of named practitioners' frameworks (Sharp, Rumelt, Ogilvy,
Trott, Pollard, Keller, Barden, Morgan & Barden, FCB, BBH…), distilled
image-aware — all 230 pages read visually, page citations preserved.
Full attribution and limits are in the [README](../README.md). Go read the
originals; they're better than any distillation, including this one.

---

*Built by **Diego Isaac** — brand strategist. Posicionamento. Narrativa.
Cultura. [diegoisaac.com.br](https://diegoisaac.com.br)*
