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

| Órbita | Exemplo | Dispara | Quem vê antes de valer | Custo do erro |
|---|---|---|---|---|
| Próxima · Skill | [Ata de reunião](orbita-1-proxima/ata-de-reuniao/) | Você cola as anotações | Você, antes de mandar | Baixo |
| Do meio · Scheduled agent | [Briefing das 8h](orbita-2-meio/briefing-8h/) | Todo dia útil às 8h | Você, quando lê o briefing | Médio: ele só lê, não age |
| Distante · Autonomous agent | [Lead do formulário](orbita-3-distante/lead-do-formulario/) | O lead envia o formulário | Ninguém vê cada conversa. **Trava em código:** reunião e proposta só saem com aprovação no `/admin` | Alto: reunião marcada e proposta enviada não voltam |
| Além das órbitas | [O revisor](alem-das-orbitas/revisor/) | Toda segunda | Você aprova cada mudança no prompt | Um erro afeta todas as conversas seguintes |

## Um aviso antes de começar

Dado sensível (saúde, biometria, religião, filiação sindical e os demais do art. 11 da LGPD)
não vai para planilha nem passa por conector genérico. Se a sua automação toca esse tipo de dado,
a conversa é outra.

---

Material do workshop **Órbitas de agentes** · Sistemio · [sistemio.ai](https://sistemio.ai)
