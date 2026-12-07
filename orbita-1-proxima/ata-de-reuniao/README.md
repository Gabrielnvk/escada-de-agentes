# Órbita próxima · Ata de reunião

**Problema:** depois de toda reunião alguém gasta 30 a 40 minutos escrevendo a ata, e os
próximos passos saem sem dono ou sem prazo.

## Por que é órbita próxima

| Pergunta | Resposta | Órbita |
|---|---|---|
| Quem dispara? | Você, colando as anotações no chat | 1 |
| Onde fica o estado? | Em lugar nenhum: a ata volta para você | 1 |
| Quanto custa um erro? | Baixo: você lê antes de enviar | 1 |

A diferença entre "pedir uma ata ao chat" e ter esta automação é a **instrução escrita**:
o mesmo formato toda vez, decisões separadas de discussão, nenhum dono inventado. Quando
quem fazia a ata sai da empresa, o jeito de fazer fica.

## Claude

1. Compacte a pasta `ata-de-reuniao/` num `.zip` (o `SKILL.md` precisa estar dentro).
2. No Claude, na área de **Skills** das configurações, envie o `.zip`.
   No plano Team, quem administra pode publicar a skill para a empresa inteira.
3. Num chat novo, cole as anotações e escreva "faz a ata".

## ChatGPT ou Gemini

Crie um **GPT personalizado** ou um **Projeto** (ChatGPT), ou um **Gem** (Gemini), e cole
nas instruções o texto do [`SKILL.md`](SKILL.md) a partir de `# Ata de reunião`
(sem o bloco entre `---`). Depois é igual: cole as anotações e peça a ata.

## Teste rápido

Cole isto e veja se a ata separa decisão de discussão e marca `a definir` onde falta dono:

```
Reunião de diretoria 02/12. Ana, Bruno, Carla.
Ana: precisamos rever o preço do plano básico, talvez subir 10%.
Bruno: concordo, mas só em janeiro. Fechado: reajuste de 10% em janeiro.
Carla vai levantar quantos clientes estão no plano básico até sexta.
Alguém precisa avisar o comercial. Falamos também do evento de março, sem decisão.
```
