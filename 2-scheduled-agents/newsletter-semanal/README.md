# 2 · Scheduled agent · Newsletter semanal de IA

**Problema:** você prometeu uma newsletter para quem se cadastrou e, na terceira semana, ela já não saiu.

## Por que é a órbita do meio, e não a distante

| Pergunta | Resposta | Órbita |
|---|---|---|
| Quem dispara? | O relógio: toda segunda às 7h | meio |
| Quem vê o resultado antes de valer? | Você, na segunda de manhã: ele deixa **um rascunho pronto**, você revisa e envia | meio |
| Quanto custa um erro? | Médio: até você enviar, nada saiu | meio |

**A pegadinha:** se o agente agendado envia sozinho para a lista, a resposta da segunda linha vira
"ninguém", e e-mail enviado não volta. Pela regra das 3 perguntas, isso é **órbita distante**,
mesmo rodando no relógio. Para enviar sozinho ele precisaria de trava: quem aprova, e onde.

## O que ele faz

1. **Segunda, 7h** (agendado no Claude Cowork, ChatGPT Tasks ou Gemini Scheduled actions).
2. Lê a planilha de cadastros e conta quem tem `Newsletter = sim`. **Só essas pessoas.**
   Quem marcou `não` nunca entra, nem "só dessa vez" (LGPD: consentimento).
3. Pesquisa as notícias de IA da semana, escolhe 3 que importam para quem decide numa empresa e
   escreve a edição: título, 3 blocos curtos com a fonte de cada um, uma dica prática, rodapé com
   link de descadastro.
4. Cria **um rascunho** no Gmail para você, com a edição pronta e, no topo, quantas pessoas vão receber.
5. Você revisa e envia (ou cola na sua ferramenta de newsletter).

## Conexões

| Fonte | Para quê | Permissão |
|---|---|---|
| Planilha de cadastros (Drive) | Quem aceitou newsletter | leitura |
| Busca na web | Notícias da semana | leitura |
| Gmail | Deixar o rascunho | **só rascunho** |

Veja [`conexoes.md`](../../conexoes.md): conexão não define órbita; permissão define.

## Antes de mandar para dezenas de pessoas

- Do Gmail pessoal, lista grande em cópia oculta cai no spam e esbarra no limite diário.
  Acima de algumas dezenas, use uma ferramenta de newsletter (Mailchimp, Brevo, Resend, Substack):
  o agente gera o texto; a ferramenta cuida de descadastro, entrega e reputação do domínio.
- Todo envio tem link de descadastro. Quem pede para sair sai da planilha (mude para `não`).
- As mesmas regras anti-spam da [skill de boas-vindas](../../1-skills/boas-vindas/SKILL.md).

O prompt para agendar está em [`PROMPT.md`](PROMPT.md).
