<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Strategy Scrapbook Skills e a frase: Seis skills que acompanham o trabalho do pedido confuso até a peça aprovada. À direita, a ursa Chocolat em cena">
</picture>

# Strategy Scrapbook Skills

**Leve um trabalho de marca do pedido confuso até a peça aprovada, com a IA pensando junto com você.**

[English version](README.en.md)

São seis skills em português. Uma skill é um conjunto de instruções que ensina a IA a fazer um trabalho. Com estas, ela pergunta antes de responder, separa fato de palpite e espera a sua decisão em cada passo.

Servem para quem cuida do próprio negócio e para quem trabalha com marcas de outras pessoas. Não é preciso conhecer estratégia nem saber usar IA.

## Por onde começar

| O que está acontecendo | O que pedir | Quem ajuda |
|---|---|---|
| Pediram uma solução, e você desconfia que o problema é outro | "O cliente pediu um app. É disso que ele precisa?" | [`strategy-defining-the-problem`](skills/strategy-defining-the-problem/SKILL.md) |
| Você tem dados e nenhuma ideia | "O que eu pergunto para os meus clientes?" | [`strategy-finding-insight`](skills/strategy-finding-insight/SKILL.md) |
| Você precisa pedir algo a um designer, uma agência ou uma IA | "Me ajuda a escrever esse briefing?" | [`strategy-writing-the-brief`](skills/strategy-writing-the-brief/SKILL.md) |
| As opções chegaram, ou todo mundo deu palpite | "Qual das três eu escolho?" | [`strategy-evaluating-creative`](skills/strategy-evaluating-creative/SKILL.md) |
| Você travou, tem pouca verba ou precisa apresentar | "Não tenho verba para isso. E agora?" | [`strategy-templates`](skills/strategy-templates/SKILL.md) |
| Você não sabe em que ponto está | "Me ajuda nesse projeto do começo ao fim?" | [`strategy-scrapbook`](skills/strategy-scrapbook/SKILL.md) |

As cinco primeiras funcionam sozinhas. A última indica o caminho entre elas e funciona melhor com todas instaladas.

## Veja funcionando

![Chocolat marca com um ponto vermelho uma de três folhas penduradas](assets/chocolat-cena.jpg)

Uma rede de supermercados perde vendas para o atacarejo e pede um app de fidelidade. O caso é inventado.

> **Ela:** Pediram um app de fidelidade. Acho que não é isso, mas não sei explicar.
>
> **IA:** O fato é a perda de clientes, e o app é a solução que veio junto. Vamos guardar o app por enquanto. As pessoas sumiram ou continuam indo e levam menos?

Elas continuavam indo e levavam menos. As conversas no caixa mostraram que o que cansa no jantar não é cozinhar, é decidir. O app virou uma mesa com o jantar de hoje, testada por uma semana em uma loja.

Leia [o caso inteiro em uma página](skills/strategy-scrapbook/exemplos/supermercado.md).

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code**, depois em **Download ZIP**, e descompacte o arquivo.
2. Abra a pasta `skills`. Escolha uma das pastas que estão dentro dela e compacte.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin**, e envie o arquivo. Se o seu menu mostrar **Customize**, vá em Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Repita com as outras que quiser usar.
5. Abra uma conversa e conte o que está acontecendo.

A execução de código precisa estar ligada nas configurações. Se o menu estiver diferente, veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/strategy-scrapbook-skills
/plugin install strategy-scrapbook@strategy-scrapbook-skills
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/strategy-scrapbook-skills -g
```

Precisa do [Node.js](https://nodejs.org) 22.20 ou mais novo. O `-g` instala para todos os seus projetos.

Depois de instalar, veja [pedidos prontos para copiar](docs/USAGE.md).

## O que elas não fazem

- **Não inventam cliente, pesquisa nem número.** Se falta prova, elas dizem o que falta.
- **Não criam a peça.** Elas ajudam a pedir e a avaliar.
- **Não preveem venda.** Sugerem testes pequenos antes de gastar mais.
- **Não decidem por você.**

Antes de enviar material de clientes, tire nomes, telefones e o que possa identificar alguém.

## E o Estratégia Skills?

O [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) ajuda a decidir o que a marca deve mostrar, com atenção ao que está mudando na cultura. Este aqui acompanha o trabalho do pedido até a aprovação da peça. Os dois começam pelo problema. Escolha um para começar.

## Créditos

As skills nasceram das notas de estudo de Diego Isaac sobre *The Strategy & Planning Scrapbook*, de [Alex Morris](https://stratscraps.substack.com/about), que reúne ideias de muitos estrategistas. Ele vende a coletânea como [livro impresso](https://blurb.co.uk/b/10849302-the-strategy-scrapbook-expanded-edition). Os textos, os testes e os exemplos daqui são próprios, e Alex Morris não tem ligação com este projeto. O que é de cada pessoa está em [CREDITOS.md](CREDITOS.md).

Encontrou um erro? [Abra uma issue](https://github.com/diegodcisaac/strategy-scrapbook-skills/issues). As mudanças estão no [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

Feito por [Diego Isaac](https://diegoisaac.com.br), estrategista de marcas explorando a IA, com a ajuda da Chocolat, a assistente pessoal de IA que aparece nas imagens desta página.

## Licença

[MIT](LICENSE).
