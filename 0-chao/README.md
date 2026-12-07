# 0 · O chão · Perguntar ao chat

Antes das órbitas existe o chão: você pergunta ao chat, sem nada conectado.

## O teste

Num chat novo, **sem conectores**, pergunte:

```
Quantas pessoas se cadastraram hoje no formulário do workshop?
```

O chat não tem como saber. Ou diz que não tem acesso, ou, pior, chuta um número com segurança.
Nada aqui é automação: cada vez você explica de novo, e o resultado depende do que você lembrou de colar.

## A mesma pergunta, conectada

Ligue a planilha de cadastros (Claude: Configurações → Conectores → Google Drive) e pergunte de novo,
apontando a planilha:

```
Na planilha "<nome da sua planilha de cadastros>", aba "<aba>", conte quantas linhas têm
Data de hoje. Responda só com números: total de hoje, total geral e quantos aceitaram newsletter.
Não liste nomes nem e-mails.
```

Agora a resposta vem do dado. Ainda é você quem pergunta e quem lê: o chão com uma conexão.
Quando você se pega fazendo a mesma pergunta pela terceira vez, é hora da primeira órbita.

## A planilha deste exemplo

Todos os exemplos deste repositório usam a mesma tabela de cadastros de um workshop:

| Data | Nome | E-mail | Newsletter | Origem |
|---|---|---|---|---|
| 2026-12-07 19:02 | Ana Exemplo | ana@exemplo.com | sim | workshop-orbitas |

`Newsletter` é a caixa de consentimento do formulário ("quero receber a newsletter"). Só quem marcou
`sim` recebe a newsletter da [órbita do meio](../2-scheduled-agents/newsletter-semanal/).

> **Dado pessoal na tela:** se você for mostrar isso ao vivo ou gravar, peça só números.
> Nome e e-mail de quem se cadastrou não aparecem em slide, print nem gravação (LGPD).
