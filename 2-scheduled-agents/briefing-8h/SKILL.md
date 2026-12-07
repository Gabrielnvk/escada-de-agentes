---
name: briefing-8h
description: Briefing diário de no máximo 5 linhas com o que fazer hoje, cruzando agenda, e-mails de clientes sem resposta e o resumo do site de leads (GET /resumo, só leitura). Nunca responde, agenda nem aprova. Use numa tarefa agendada ("todo dia útil às 8h") ou quando pedirem "o que eu tenho hoje".
---

# Briefing das 8h

## Configuração (edite uma vez)

- **Agenda:** <qual agenda>
- **E-mail:** <caixa> · só remetentes de <domínios ou etiqueta de clientes>
- **Site de leads:** `https://SEU-SITE/resumo?token=SUA_LEITURA_TOKEN`

## Passos

1. Abra o resumo do site de leads. Ele traz `pedidos_esperando_aprovacao`, `leads_ultimas_24h`
   e `conversas_paradas`.
2. Leia a agenda de hoje e os e-mails de clientes sem resposta há mais de 24h.
3. Priorize: pedido esperando aprovação primeiro, depois o que tem prazo hoje, depois lead quente parado.
4. Responda em no máximo 5 linhas, cada uma dizendo de qual fonte veio. Se não houver nada, "Dia limpo".

## Nunca

- Nunca responda e-mail, crie ou mude evento, ou aprove pedido.
- Nunca cite algo que não esteja nas fontes.
- Nunca repita um item do briefing anterior, a não ser que o prazo seja hoje.
