# Órbita do meio · Briefing das 8h

**Problema:** todo dia você abre agenda, e-mail e a planilha de leads para descobrir o que fazer.
São três ferramentas e vinte minutos antes de começar.

## Por que é órbita do meio

| Pergunta | Resposta | Órbita |
|---|---|---|
| Quem dispara? | Um horário: todo dia útil às 8h | do meio |
| Quem vê o resultado antes de valer? | Você, quando lê o briefing | do meio |
| Quanto custa um erro? | Médio: ele só lê. Um item errado no briefing você ignora | do meio |

O que muda em relação à órbita próxima: **você não aperta o botão.** O agente vai buscar sozinho,
então a pergunta passa a ser o que ele alcança. Aqui, só leitura: agenda e e-mail por conectores
prontos (MCP), leads numa planilha ou num banco. Veja [`conexoes.md`](../../conexoes.md).

## Passos

1. Ligue os conectores de agenda e e-mail na sua IA. Se tiver os leads numa planilha, ligue o Drive.
2. Cole o [`PROMPT.md`](PROMPT.md) e troque as fontes pelas suas.
3. Rode uma vez à mão e confira se cada linha veio de uma fonte real.
4. Só depois agende.

## Onde agendar

- **Claude:** no Cowork, crie uma tarefa agendada com o prompt. Roda na nuvem, sem o computador ligado. Planos pagos.
- **ChatGPT:** Tasks, com a frequência "todo dia útil às 8h".
- **Gemini:** Scheduled actions.

Nem todo agendador alcança todos os conectores. Se o seu não alcança, comece com as fontes que ele lê.

## O que quebra aqui

- **Conector com permissão demais.** Autorizou "enviar e-mail" quando só precisava ler? Tire.
- **Dado sensível passando pelo conector** (art. 11 da LGPD). Não entra.
- **Ninguém lê o briefing.** Se ninguém lê, o agente foi para a órbita distante sem você perceber.
