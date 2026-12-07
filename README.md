# Órbitas de agentes

Um jeito simples de decidir **onde** cada automação com IA da sua empresa deve rodar,
antes de discutir **qual** ferramenta usar.

No centro está **você**. Cada órbita é a distância entre você e cada rodada do agente.
Quanto mais longe de você o agente roda, mais trava ele precisa.

## As três órbitas em 3 perguntas

| Pergunta | Órbita próxima · Skill | Órbita do meio · Scheduled agent | Órbita distante · Autonomous agent |
|---|---|---|---|
| **Quem dispara?** | Você, no chat | Um horário (todo dia às 8h) | Um evento (formulário enviado, e-mail chegou) |
| **Quem vê o resultado antes de valer?** | Você, toda vez | Você, depois | Ninguém: só a trava |
| **Quanto custa um erro?** | Baixo | Médio: dá para refazer | Não volta: precisa de trava no código, não só no prompt |

**Regra:** a resposta mais à direita em qualquer linha define a órbita do sistema inteiro.
Uma newsletter que roda toda segunda (órbita do meio) mas envia sozinha para a lista é órbita distante.

**Ferramenta não define órbita.** Skill, MCP, API e banco de dados aparecem em qualquer uma.
O que muda é a distância entre você e o agente. Veja [`conexoes.md`](conexoes.md).

Antes de afastar um agente, pergunte: **dá para trazer para mais perto?** Quase sempre uma pessoa
aprovando o passo irreversível traz a automação uma órbita para dentro, com muito menos custo.

## Como usar este repositório

1. Preencha o [`diagnostico.md`](diagnostico.md) com **uma** automação que você quer ter.
2. Abra o exemplo da órbita em que ela caiu e adapte o texto para o seu caso.
3. Funciona no Claude, no ChatGPT ou no Gemini.

Cada exemplo tem um `PROMPT.md`: o pedido que você cola na IA. A órbita próxima e a do meio não
precisam de programação. A órbita distante é código: um site pequeno (formulário + conversa com o
agente + página de aprovação), pronto para publicar.

## Exemplos

Todos os exemplos usam **o mesmo sistema de verdade**: a tabela de cadastros de um workshop
(`Data | Nome | E-mail | Newsletter | Origem`) e as pessoas que estão nela. Você vê a mesma tabela
de distâncias cada vez maiores.

| Pasta | Exemplo | Dispara | Quem vê antes de valer | Custo do erro |
|---|---|---|---|---|
| [`0-chao`](0-chao/) | [Perguntar ao chat](0-chao/): "quantas pessoas se cadastraram hoje?" | Você | Você | Sem conexão, ele chuta |
| [`1-skills`](1-skills/) | [Boas-vindas](1-skills/boas-vindas/): um rascunho de e-mail por pessoa, revisado e sem cara de spam | Você | Você, antes de enviar | Baixo |
| [`1-skills`](1-skills/) | [Newsletter](1-skills/newsletter/): o formato da edição de IA da semana (notícias com fonte, template da marca, checagem anti-spam) num rascunho | Você | Você, antes de enviar | Baixo |
| [`2-scheduled-agents`](2-scheduled-agents/) | [Newsletter semanal](2-scheduled-agents/newsletter-semanal/): toda segunda, a mesma skill de newsletter disparada pelo relógio, só para quem aceitou | Toda segunda, 7h | Você, antes de enviar | Médio: até você enviar, nada saiu |
| [`3-autonomous-agents`](3-autonomous-agents/) | [Atendimento](3-autonomous-agents/atendimento/): um site onde quem saiu do workshop conversa com um agente | A pessoa envia o formulário | Ninguém vê cada conversa. **Trava em código:** reunião e proposta só saem com aprovação no `/admin` | Alto: reunião marcada e proposta enviada não voltam |
| [`4-agent-system`](4-agent-system/) | [O revisor](4-agent-system/revisor/): lê as conversas e propõe mudança nas regras do atendimento | Toda segunda | Você aprova cada mudança | Um erro afeta todas as conversas seguintes |

Repare na newsletter: se ela **enviasse** sozinha, ninguém veria antes de valer, e ela pularia para
a órbita distante mesmo rodando no relógio.

## Um aviso antes de começar

Dado sensível (saúde, biometria, religião, filiação sindical e os demais do art. 11 da LGPD)
não vai para planilha nem passa por conector genérico. Se a sua automação toca esse tipo de dado,
a conversa é outra.

---

Material do workshop **Órbitas de agentes** · Sistemio · [sistemio.ai](https://sistemio.ai)
