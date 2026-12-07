# Diagnóstico: em que órbita está a sua automação?

Uma automação por folha. Leva 10 minutos.

## 1. A tarefa

**O que se repete, em uma frase** (ex.: "toda reunião de diretoria alguém passa 40 minutos escrevendo a ata"):

> 

**Quem faz hoje, quantas vezes por semana e quanto tempo leva:**

> 

## 2. As três perguntas

Marque uma opção por linha.

| Pergunta | Próxima · Skill | Do meio · Scheduled agent | Distante · Autonomous agent |
|---|---|---|---|
| **Quem dispara?** | [ ] Eu, quando preciso | [ ] Um horário fixo | [ ] Um evento (formulário, e-mail, mudança num sistema) |
| **Quem vê o resultado antes de valer?** | [ ] Eu, toda vez | [ ] Eu, depois | [ ] Ninguém vê cada rodada |
| **Quanto custa um erro?** | [ ] Baixo, eu reviso | [ ] Médio, dá para refazer | [ ] Não volta (dinheiro, cliente, dado pessoal, reputação) |

**Minha órbita** (a marcação mais à direita em qualquer linha): ____

## 3. O que ele precisa alcançar?

Marque o que a automação precisa ler ou escrever (veja [`conexoes.md`](conexoes.md)).

| Fonte | Qual | Só ler ou escrever? |
|---|---|---|
| [ ] MCP pronto (Gmail, Agenda, Drive, Slack…) |  |  |
| [ ] API da empresa, como MCP |  |  |
| [ ] Banco de dados da empresa |  |  |

Toda linha marcada como **escrever** é candidata a trava.

## 4. Dá para trazer para mais perto?

- Qual é a ação irreversível, se houver?

  > 

- Uma pessoa pode aprovar só esse passo? Se sim, a órbita fica: ____
- O gatilho precisa mesmo ser um evento, ou uma rodada por dia resolve? Se resolve: ____

## 5. A trava (só se continuou na órbita distante)

Escreva a regra em uma frase, no formato **"bloquear X até Y aprovar"**
(ex.: "bloquear o envio da proposta até o gerente comercial aprovar"):

> 

## 6. Dados

- [ ] A automação **não** toca dado sensível (saúde, biometria, religião etc., art. 11 da LGPD).
- [ ] Sei quem pode ver os dados que o agente lê e escreve.

## 7. Próximo passo

| O quê | Dono | Até quando |
|---|---|---|
|  |  |  |
