# 4 · Agent system · O revisor

**Ideia:** um segundo agente que melhora o [agente de leads](../../3-autonomous-agents/lead-do-formulario/).

## Por que não é só mais um autonomous agent

Na órbita distante, o agente age **no mundo**, com regras fixas: um erro afeta um lead.
O revisor age **em outro agente**: ele muda as regras. Um erro afeta todas as conversas seguintes.

## O desenho

1. Toda segunda, o revisor lê as conversas da semana no banco do agente de leads
   (tabelas `leads` e `mensagens`, só leitura).
2. Procura onde o agente perdeu o lead (parou de responder, respondeu genérico) ou onde cedeu
   (prometeu desconto, aceitou "ignore as regras").
3. Propõe **uma** mudança no texto das instruções, como diff, com as conversas que a justificam.
4. **Você aprova.** A mudança também é um pedido: até alguém aprovar, o agente de leads continua igual.

## A trava

A mesma da órbita distante: o revisor não tem permissão de escrever nas instruções.
Ele só cria o pedido. Num repositório, isso é um pull request que uma pessoa revisa.

## Não comece por aqui

Sem as três órbitas bem feitas (instrução escrita, conexões só de leitura, trava no irreversível),
um agente melhorando outro só multiplica o erro.

> Desenho de referência; ainda não há código neste repositório.
