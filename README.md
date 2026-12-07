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
Um briefing que roda todo dia (órbita do meio) mas responde e-mail de cliente sozinho é órbita distante.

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

Os quatro exemplos são **o mesmo negócio visto de distâncias diferentes**: a RotaCerta, uma empresa
fictícia de software de frota, e os leads que chegam pelo site dela. Você começa respondendo um lead
à mão com uma skill, passa a receber um briefing todo dia, entrega a conversa para um agente e,
por fim, põe um segundo agente para revisar o primeiro.

| Pasta | Exemplo | Dispara | Quem vê antes de valer | Custo do erro |
|---|---|---|---|---|
| [`1-skills`](1-skills/) | [Resposta a lead](1-skills/resposta-a-lead/): você cola o lead, ele classifica e rascunha | Você | Você, antes de mandar | Baixo |
| [`2-scheduled-agents`](2-scheduled-agents/) | [Briefing das 8h](2-scheduled-agents/briefing-8h/): agenda, e-mail e o resumo do site de leads | Todo dia útil às 8h | Você, quando lê o briefing | Médio: ele só lê, não age |
| [`3-autonomous-agents`](3-autonomous-agents/) | [Lead do formulário](3-autonomous-agents/lead-do-formulario/): o site conversa sozinho com o lead | O lead envia o formulário | Ninguém vê cada conversa. **Trava em código:** reunião e proposta só saem com aprovação no `/admin` | Alto: reunião marcada e proposta enviada não voltam |
| [`4-agent-system`](4-agent-system/) | [O revisor](4-agent-system/revisor/): lê as conversas e propõe mudança no prompt do agente | Toda segunda | Você aprova cada mudança no prompt | Um erro afeta todas as conversas seguintes |

Como eles se falam: as regras da skill (1) são as mesmas do prompt do agente (3). O briefing (2) lê
o resumo do site (3) por uma API só de leitura. O revisor (4) lê o banco do site (3) e propõe mudanças
nessas mesmas regras.

## Um aviso antes de começar

Dado sensível (saúde, biometria, religião, filiação sindical e os demais do art. 11 da LGPD)
não vai para planilha nem passa por conector genérico. Se a sua automação toca esse tipo de dado,
a conversa é outra.

---

Material do workshop **Órbitas de agentes** · Sistemio · [sistemio.ai](https://sistemio.ai)
