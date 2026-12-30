<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Strategy Scrapbook Skills e a frase: Seis skills para conduzir o projeto de marca, do pedido inicial à aprovação da peça. À direita, a ursa Chocolat em cena">
</picture>

# Strategy Scrapbook Skills

**Conduza um projeto de marca do pedido inicial à aprovação da peça, com apoio da IA no diagnóstico, no insight, no briefing e na avaliação criativa.**

[English version](README.en.md)

O pacote reúne seis skills em português. Uma skill é um pacote de instruções que orienta um agente de IA na execução de um método. Aqui, a IA pergunta antes de responder, separa fatos de hipóteses e aguarda a sua decisão a cada etapa.

As skills atendem empresas que cuidam da própria marca e profissionais que trabalham com marcas de clientes. O uso dispensa conhecimento prévio de estratégia ou de IA.

## Por onde começar

| Situação | Pedido | Skill |
|---|---|---|
| O pedido já traz uma solução, e o problema pode ser outro | "O cliente pediu um app. É disso que ele precisa?" | [`strategy-defining-the-problem`](skills/strategy-defining-the-problem/SKILL.md) |
| Há dados, mas falta uma interpretação | "O que eu pergunto para os meus clientes?" | [`strategy-finding-insight`](skills/strategy-finding-insight/SKILL.md) |
| Você precisa orientar um designer, uma agência ou uma IA | "Me ajuda a escrever esse briefing?" | [`strategy-writing-the-brief`](skills/strategy-writing-the-brief/SKILL.md) |
| Chegaram várias opções ou opiniões divergentes | "Qual das três eu escolho?" | [`strategy-evaluating-creative`](skills/strategy-evaluating-creative/SKILL.md) |
| O projeto travou, a verba é curta ou há uma apresentação a fazer | "Não tenho verba para isso. E agora?" | [`strategy-templates`](skills/strategy-templates/SKILL.md) |
| A etapa atual do projeto não está clara | "Me ajuda nesse projeto do começo ao fim?" | [`strategy-scrapbook`](skills/strategy-scrapbook/SKILL.md) |

As cinco primeiras funcionam de forma independente. A última indica o percurso entre elas e funciona melhor com todas instaladas.

## Exemplo

![Chocolat marca com um ponto vermelho uma de três folhas penduradas](assets/chocolat-cena.jpg)

Uma rede de supermercados perde vendas para o atacarejo e pede um app de fidelidade. O caso é fictício.

> **Ela:** Pediram um app de fidelidade. Acho que não é isso, mas não sei explicar.
>
> **IA:** O fato é a perda de clientes, e o app é a solução que veio junto. Vamos guardar o app por enquanto. As pessoas sumiram ou continuam indo e levam menos?

Os clientes continuavam indo e levavam menos. As conversas no caixa mostraram que o cansaço do jantar está em decidir o que fazer. O app deu lugar a uma mesa com o jantar do dia, testada por uma semana em uma loja.

Leia o [caso completo em uma página](skills/strategy-scrapbook/exemplos/supermercado.md).

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code** e em **Download ZIP**. Descompacte o arquivo.
2. Abra a pasta `skills`, escolha uma das pastas e compacte-a.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin** e envie o arquivo compactado. Se o menu exibir **Customize**, acesse Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Repita o processo para as outras skills que quiser usar.
5. Inicie uma conversa e descreva a situação.

A execução de código precisa estar ativada nas configurações. Se o menu for diferente, consulte a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/strategy-scrapbook-skills
/plugin install strategy-scrapbook@strategy-scrapbook-skills
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/strategy-scrapbook-skills -g
```

Requer [Node.js](https://nodejs.org) 22.20 ou superior. A opção `-g` instala as skills para todos os projetos.

Depois da instalação, consulte os [pedidos prontos para copiar](docs/USAGE.md).

## Limites

- **Clientes, pesquisas e números vêm somente do seu material.** Se falta evidência, a skill informa.
- **As skills orientam o pedido e a avaliação.** A produção da peça não faz parte do pacote.
- **O resultado de vendas não é previsto.** As skills sugerem testes pequenos antes de um investimento maior.
- **As decisões são suas.**

Antes de enviar material de clientes, remova nomes, telefones e qualquer dado que identifique alguém.

## Relação com o Estratégia Skills

O [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) ajuda a definir o que a marca deve mostrar, com atenção às mudanças culturais. Este pacote acompanha o projeto do pedido à aprovação da peça. Os dois começam pelo problema. Escolha um para começar.

## Créditos

As skills nasceram das notas de estudo de Diego Isaac sobre *The Strategy & Planning Scrapbook*, de [Alex Morris](https://stratscraps.substack.com/about), que reúne ideias de muitos estrategistas. Alex Morris vende a coletânea como [livro impresso](https://blurb.co.uk/b/10849302-the-strategy-scrapbook-expanded-edition). Os textos, os testes e os exemplos deste repositório são próprios, e Alex Morris não tem ligação com o projeto. A contribuição de cada pessoa está em [CREDITOS.md](CREDITOS.md).

Para apontar um erro, [abra uma issue](https://github.com/diegodcisaac/strategy-scrapbook-skills/issues). As mudanças estão no [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

[Diego Isaac](https://diegoisaac.com.br) é estrategista de marcas e desenvolve skills de IA para estratégia, marca e comunicação. A Chocolat, sua assistente pessoal de IA, colaborou no projeto. O conto [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html) imagina como essa parceria começou.

## Licença

[MIT](LICENSE).
