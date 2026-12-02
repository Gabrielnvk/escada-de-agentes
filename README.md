# Escada de agentes

Um jeito simples de decidir **onde** cada automação com IA da sua empresa deve rodar,
antes de discutir **qual** ferramenta usar.

## A escada em 3 perguntas

| Pergunta | Degrau 1 | Degrau 2 | Degrau 3 |
|---|---|---|---|
| **Quem dispara?** | Uma pessoa, no chat | Um horário (toda segunda às 8h) | Um evento (formulário enviado, e-mail chegou, a cada poucos minutos) |
| **Onde fica o estado?** | Nas ferramentas que você já usa (Drive, e-mail, agenda) | Numa planilha simples: um único escritor, só acrescenta linhas, coluna de ID | Num banco de dados próprio |
| **Quanto custa um erro?** | Baixo: uma pessoa revisa antes de usar | Médio: dá para refazer | Irreversível: precisa de uma trava no código, não só no prompt |

**Regra:** a resposta mais à direita em qualquer linha define o degrau do sistema inteiro.
Uma automação que roda de hora em hora (D2) mas envia e-mail para cliente sem revisão (D3) é D3.

Antes de subir um degrau, pergunte: **dá para descer?** Quase sempre uma pessoa aprovando
o passo irreversível traz a automação de volta para um degrau abaixo, com muito menos custo.

## Como usar este repositório

1. Preencha o [`diagnostico.md`](diagnostico.md) com **uma** automação que você quer ter.
2. Abra o exemplo do degrau em que ela caiu e adapte o texto para o seu caso.
3. Funciona no Claude, no ChatGPT ou no Gemini. Os exemplos dos degraus 1 e 2 têm o arquivo para o Claude
   (`SKILL.md`) e uma seção com o texto portátil para os outros dois.

Cada exemplo tem um `PROMPT.md`: o pedido que você cola na IA para ela construir o exemplo
do zero. O arquivo pronto ao lado é a referência.

Os degraus 1 e 2 não precisam de programação. O Degrau 3 é código: o exemplo é um site
pequeno (formulário + conversa com o agente + página de aprovação), pronto para publicar numa VPS.

## Exemplos

| Degrau | Exemplo | Dispara | Estado | Custo do erro |
|---|---|---|---|---|
| 1 | [Ata de reunião](degrau-1/ata-de-reuniao/) | Você cola as anotações no chat | Nenhum (a ata volta para você) | Baixo: você lê antes de mandar |
| 2 | [Radar semanal de concorrentes](degrau-2/radar-semanal/) | Toda segunda às 8h | Planilha com coluna de ID | Médio: uma linha errada se apaga |
| 3 | [Lead do formulário → conversa com o agente](degrau-3/lead-do-formulario/) | Lead envia o formulário (evento) | Banco próprio (SQLite): leads, mensagens, ações pendentes | Alto: reunião marcada e proposta enviada não voltam. **Trava em código:** o agente só cria um pedido pendente; uma pessoa aprova na página `/admin` |

## Um aviso antes de começar

Dado sensível (saúde, biometria, religião, filiação sindical e os demais do art. 11 da LGPD)
não vai para planilha nem passa por ferramenta de integração genérica. Se a sua automação
toca esse tipo de dado, a conversa é outra.

---

Material do workshop **A escada dos degraus** · Sistemio · [sistemio.ai](https://sistemio.ai)
