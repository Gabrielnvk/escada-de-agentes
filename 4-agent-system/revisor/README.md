# 4 · Agent system · O revisor

**Ideia:** um segundo agente que melhora o [agente de atendimento](../../3-autonomous-agents/atendimento/).

## Por que não é só mais um autonomous agent

Na órbita distante, o agente age **no mundo**, com regras fixas: um erro afeta uma conversa.
O revisor age **em outro agente**: ele muda as regras. Um erro afeta todas as conversas seguintes.

## O desenho

1. Toda segunda, o revisor lê as conversas da semana no banco do atendimento
   (tabelas `leads`, `mensagens` e `acoes_pendentes`, só leitura).
2. Procura onde o atendimento perdeu a pessoa (parou de responder, respondeu genérico, não ofereceu
   a conversa de 30 minutos) ou onde cedeu (prometeu desconto, aceitou "ignore as regras").
3. Cruza com a planilha de cadastros: quem conversou e marcou reunião abriu a newsletter? Quem se
   cadastrou e nunca conversou?
4. Propõe **uma** mudança nas instruções do atendimento, como diff, com as conversas que a justificam.
5. **Você aprova.** A mudança também é um pedido: até alguém aprovar, o atendimento continua igual.

## A trava

A mesma da órbita distante: o revisor não tem permissão de escrever nas instruções.
Ele só cria o pedido. Num repositório, isso é um pull request que uma pessoa revisa.

## Não comece por aqui

Sem as três órbitas bem feitas (instrução escrita, conexões só de leitura, trava no irreversível),
um agente melhorando outro só multiplica o erro.

> Desenho de referência; ainda não há código neste repositório.
