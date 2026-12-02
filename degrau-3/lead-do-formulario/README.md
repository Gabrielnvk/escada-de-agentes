# Degrau 3 · Lead do formulário → resposta qualificada

**Problema:** o lead preenche o formulário do site e espera um dia pela resposta. Quando a
resposta chega, é genérica. Quem responde rápido e com contexto fecha mais.

## Por que é Degrau 3

| Pergunta | Resposta | Degrau |
|---|---|---|
| Quem dispara? | Um evento: o formulário foi enviado | **3** |
| Onde fica o estado? | Planilha ou CRM no começo; banco próprio quando o volume e os escritores crescerem | 2 → 3 |
| Quanto custa um erro? | E-mail enviado não volta. Promessa errada para cliente vira problema comercial | **3** |

O gatilho já põe no Degrau 3. O custo do erro também. Por isso este exemplo tem **trava**.

## A trava: nada sai sem uma pessoa aprovar

"Não envie sem aprovação" escrito no prompt é um **pedido**. A IA pode não obedecer, e o
prompt pode ser manipulado pelo próprio texto do lead. A trava tem que ser uma **parede**:
no fluxo, o bloco que envia o e-mail só existe depois do bloco de aprovação. Se ninguém
aprovar, não há caminho até o envio.

```
Formulário enviado
  → Bloco de IA (prompt.md) devolve classificação + rascunho
  → Grava uma linha na planilha/CRM: id, data, lead, classificação, rascunho, status = "aguardando"
  → Manda o rascunho para uma pessoa (Slack, Teams ou e-mail) com [Aprovar] e [Descartar]
  → ESPERA a resposta
      Aprovar   → envia o e-mail ao lead → status = "enviado"
      Descartar → status = "descartado", nada é enviado
```

No n8n, a espera é o nó **Wait** com retomada por webhook, ou o envio com aprovação do
Slack/Gmail. No Make e no Zapier, existem etapas equivalentes de aprovação. O nome muda; a
regra é a mesma: **o envio fica atrás da aprovação, no desenho do fluxo.**

## Dá para descer um degrau?

Sim, se o volume for baixo: troque o gatilho por "uma vez por dia, leia os formulários
novos" (Degrau 2) e entregue os rascunhos numa planilha para alguém enviar à mão. Menos
peças, mesma qualidade de resposta. Suba para o Degrau 3 quando o tempo de resposta
passar a importar.

## Passos

1. Escolha a ferramenta de integração: n8n, Make ou Zapier.
2. Gatilho: o seu formulário (Google Forms, Typeform, RD Station, o site).
3. Bloco de IA: Anthropic (Claude), OpenAI (ChatGPT) ou Google (Gemini). Instrução = [`prompt.md`](prompt.md).
4. Bloco de planilha ou CRM: grave a linha com `status = aguardando`.
5. Bloco de aprovação e espera.
6. Bloco de envio, **somente** no ramo "Aprovar".
7. Teste com um lead falso, com o seu próprio e-mail, antes de ligar no formulário real.

## Dados

Este fluxo passa dados pessoais do lead pela ferramenta de integração e pela API de IA.
Informe isso na política de privacidade do formulário. Se o formulário colher dado sensível
(saúde, por exemplo), este desenho **não serve**: dado do art. 11 da LGPD não passa por
ferramenta de integração genérica nem fica em planilha.
