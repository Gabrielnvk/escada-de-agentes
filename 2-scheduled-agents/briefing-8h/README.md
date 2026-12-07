# 2 · Scheduled agent · Briefing das 8h

**Problema:** todo dia você abre a agenda, o e-mail e o painel de leads para descobrir o que fazer.
São três ferramentas e vinte minutos antes de começar.

## Por que é a órbita do meio

| Pergunta | Resposta | Órbita |
|---|---|---|
| Quem dispara? | Um horário: todo dia útil às 8h | do meio |
| Quem vê o resultado antes de valer? | Você, quando lê o briefing | do meio |
| Quanto custa um erro? | Médio: ele só lê. Um item errado no briefing você ignora | do meio |

O que muda em relação à órbita próxima: **você não aperta o botão.** O agente vai buscar sozinho,
então a pergunta passa a ser o que ele alcança. Aqui são três fontes, todas **só leitura**
(veja [`conexoes.md`](../../conexoes.md)):

| Fonte | Como ele alcança |
|---|---|
| Sua agenda | MCP pronto (conector do Google Agenda) |
| Seu e-mail | MCP pronto (conector do Gmail) |
| O site de leads da [órbita distante](../../3-autonomous-agents/lead-do-formulario/) | A **API** dele: `GET /resumo` devolve os leads das últimas 24h, os pedidos esperando aprovação no `/admin` e as conversas quentes paradas |

O briefing conversa com o agente autônomo, mas não mexe nele: tem uma senha só de leitura
(`LEITURA_TOKEN`), que não abre o `/admin` nem aprova nada.

## Passos

1. No site de leads, defina `LEITURA_TOKEN` (12 caracteres ou mais) e reinicie.
   Confira no navegador: `https://SEU-SITE/resumo?token=SUA_LEITURA_TOKEN` mostra um JSON.
2. Ligue os conectores de agenda e e-mail na sua IA.
3. Cole o [`PROMPT.md`](PROMPT.md) com o endereço do `/resumo`.
4. Rode uma vez à mão e confira se cada linha veio de uma fonte real. Só depois agende.

Não tem o site de leads no ar? Troque a terceira fonte por uma planilha de leads no Drive.

## Onde agendar

- **Claude:** no Cowork, crie uma tarefa agendada com o prompt. Roda na nuvem. Planos pagos.
- **ChatGPT:** Tasks, com a frequência "todo dia útil às 8h".
- **Gemini:** Scheduled actions.

Nem todo agendador alcança todos os conectores ou consegue abrir uma URL. Se o seu não alcança,
comece com as fontes que ele lê.

## Um passo além: a API como MCP

Aqui o agente lê a API por uma URL. O próximo passo é embrulhar o `/resumo` num servidor MCP com
uma ferramenta `resumo_de_leads()`: o agente passa a ver uma ferramenta com nome e descrição, em
vez de uma URL com senha no prompt. Veja [`conexoes.md`](../../conexoes.md).

## O que quebra aqui

- **Permissão demais.** Deu ao briefing a senha do `/admin` em vez da de leitura? Agora ele pode aprovar. Tire.
- **Dado sensível passando pelo conector** (art. 11 da LGPD). Não entra.
- **Ninguém lê o briefing.** Se ninguém lê, os pedidos pendentes ficam parados, e o agente foi para a órbita distante sem você perceber.
