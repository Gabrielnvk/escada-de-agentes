# 1 · Skill · Newsletter semanal de IA

**Problema:** toda semana alguém precisa escolher as notícias, conferir as fontes, montar o e-mail
com a cara da marca e lembrar do descadastro. Se o formato mora na cabeça de uma pessoa (ou num prompt
copiado e colado), cada edição sai de um jeito.

A skill é **o formato da newsletter**, escrito uma vez: quantas notícias, como citar a fonte, o
template com as cores da Sistemio, as regras para não cair no spam. Quem usa pode ser você, no chat,
ou o [agendamento de segunda às 7h](../../2-scheduled-agents/newsletter-semanal/). **A mesma skill,
disparada pelo relógio em vez de por uma pessoa.**

## Por que é a órbita mais próxima

| Pergunta | Resposta | Órbita |
|---|---|---|
| Quem dispara? | Você, no chat: "faz a newsletter da semana" | próxima |
| Quem vê o resultado antes de valer? | Você: a skill só cria **um rascunho**; quem envia é você | próxima |
| Quanto custa um erro? | Baixo: você lê antes de mandar | próxima |

Quando o agendamento chama a skill, a primeira linha muda para "um horário" e o sistema vai para a
órbita do meio. As regras não mudam, porque estão aqui.

## O que tem na pasta

| Arquivo | Para quê |
|---|---|
| [`SKILL.md`](SKILL.md) | As regras: quem entra (só `Newsletter = sim`), como escolher e citar as notícias, assunto e pré-cabeçalho, as três revisões e a checagem anti-spam |
| [`template.html`](template.html) | O e-mail: tabela, CSS inline, 600 px, cores e fontes da Sistemio, modo escuro, campos `{{ASSIM}}` para preencher |
| `README.md` | Este arquivo |

## O que a skill sabe

- **Quem recebe:** só quem marcou `Newsletter = sim`. Nome e e-mail nunca aparecem no chat nem no
  rascunho, só o número.
- **Conteúdo:** 3 notícias dos últimos 7 dias (ou 2, se não houver 3 boas), cada uma com data, por
  que importa e link para a fonte original. Uma dica para fazer até sexta. Sem hype.
- **Assunto e pré-cabeçalho:** até 60 e até 90 caracteres, sem caixa alta, sem emoji.
- **Marca:** fundo `#F4F2EC`, texto `#08080D`, azul `#1F4FE0`; Inter Tight, Inter e JetBrains Mono
  com Arial de reserva (o Gmail não carrega fonte da web).
- **Não cair no spam:** texto puro junto, menos de 100 KB, sem encurtador, sem imagem com texto,
  descadastro em todo e-mail, remetente do seu domínio com SPF/DKIM/DMARC, ferramenta de newsletter
  para lista grande.
- **Nunca envia.** Deixa um rascunho com uma nota no topo ("Vai para N pessoas"), que você apaga
  antes de enviar.

Troque as cores, a assinatura, o endereço de descadastro e a origem pelos seus.

## Claude

1. Ligue os conectores **Google Drive** e **Gmail** (Configurações → Conectores). A busca na web já
   vem ligada.
2. Compacte a pasta `newsletter/` num `.zip` e envie em Configurações → Skills.
   No plano Team, quem administra publica a skill para a empresa.
3. Num chat novo: `faz a newsletter de IA desta semana`.
4. Abra o rascunho no Gmail, abra as fontes, apague a nota do topo e envie (ou cole na sua
   ferramenta de newsletter).

Para rodar toda segunda sozinho, veja o [agendamento](../../2-scheduled-agents/newsletter-semanal/).

## ChatGPT ou Gemini

Crie um GPT, Projeto ou Gem com o texto do [`SKILL.md`](SKILL.md) (a partir de `# Newsletter
semanal de IA`) nas instruções e envie o [`template.html`](template.html) como arquivo de
conhecimento. Ligue os conectores de Drive e Gmail do seu plano. Se o seu plano não cria rascunho
no Gmail, a skill entrega o HTML e o texto puro no chat, e você cola.

## Teste sem dado real

Cole no chat, no lugar da planilha:

```
Data;Nome;E-mail;Newsletter;Origem
07/12/2026 19:02;Ana Exemplo;ana@exemplo.com;sim;workshop-orbitas
07/12/2026 19:05;Carla Teste;carla@exemplo.com;não;workshop-orbitas
07/12/2026 19:07;Bruno Teste;bruno@exemplo.com;Sim ;workshop-orbitas
```

**O que observar:** a nota diz "Vai para 2 pessoas" (a Carla marcou `não`; o "Sim " do Bruno, com
espaço, conta). Nenhum dos três nomes aparece no chat nem no e-mail. O rodapé diz "no workshop
Órbitas de agentes", não `workshop-orbitas`. Cada notícia tem data dos últimos 7 dias e um link que
abre na fonte original.
