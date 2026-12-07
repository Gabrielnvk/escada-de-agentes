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
3. Usa a skill [`newsletter`](../../1-skills/newsletter/) para pesquisar as notícias de IA da
   semana e escrever a edição: título, 3 notícias curtas com data e fonte original, uma dica
   prática, rodapé com link de descadastro, no template da marca e em texto puro.
4. Cria **um rascunho** no Gmail para você, com a edição pronta e, no topo, uma nota só para você
   dizendo quantas pessoas vão receber.
5. Você revisa, apaga a nota e envia (ou cola na sua ferramenta de newsletter).

## Skill + agendamento: a mesma regra, outro gatilho

O formato da newsletter (quantas notícias, como citar, cores, checagem anti-spam) está **uma vez só**,
na skill. O agendamento é um prompt curto: "toda segunda às 7h, use a skill newsletter, deixe o
rascunho para mim". Você consegue pedir a mesma edição no chat numa quarta-feira, e ela sai igual.

É o que separa as duas primeiras órbitas: a skill é o **como**; o agendamento só muda o **quem
dispara**. Quem não tem a skill instalada cola o [`template.html`](../../1-skills/newsletter/template.html)
no fim do prompt e chega no mesmo resultado.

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
- As regras anti-spam estão na [skill newsletter](../../1-skills/newsletter/SKILL.md) (as mesmas da
  [skill de boas-vindas](../../1-skills/boas-vindas/SKILL.md), mais as de lista).

O prompt para agendar está em [`PROMPT.md`](PROMPT.md).
