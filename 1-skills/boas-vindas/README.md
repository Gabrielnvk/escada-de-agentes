# 1 · Skill · E-mail de boas-vindas

**Problema:** o workshop acabou e quem se cadastrou espera o material. Escrever 40 e-mails à mão
demora; mandar um e-mail genérico em cópia para todos cai no spam e parece robô.

## Por que é a órbita mais próxima

| Pergunta | Resposta | Órbita |
|---|---|---|
| Quem dispara? | Você, no chat: "manda as boas-vindas de hoje" | próxima |
| Quem vê o resultado antes de valer? | Você: a skill só cria **rascunhos**; quem clica Enviar é você | próxima |
| Quanto custa um erro? | Baixo: você lê antes de mandar | próxima |

Se a skill enviasse sozinha, ela pularia para a órbita distante: ninguém veria o e-mail antes de ele
chegar. **Rascunho mantém o agente perto de você.**

A diferença entre pedir ao chat e ter a skill é a **instrução escrita**: o mesmo modelo de e-mail, as
mesmas cores, a mesma checagem de spam, toda vez, para qualquer pessoa do time.

## O que a skill sabe

- **Acesso:** lê a planilha de cadastros (Drive) e cria rascunho no Gmail. Nada além.
- **Conteúdo:** 5 frases, um link, nenhuma promessa.
- **Estilo e cores:** HTML de uma coluna, fundo claro, texto quase preto, um azul de destaque, fonte com reserva.
- **Não cair no spam:** seu domínio com SPF/DKIM/DMARC, um destinatário por e-mail, sem anexo nem encurtador, envio em blocos.

Tudo isso está no [`SKILL.md`](SKILL.md). Troque as cores, a assinatura e o link pelos seus.

## Claude

1. Ligue os conectores **Google Drive** e **Gmail** (Configurações → Conectores).
2. Compacte a pasta `boas-vindas/` num `.zip` e envie em Configurações → Skills.
   No plano Team, quem administra publica a skill para a empresa.
3. Num chat novo: `manda as boas-vindas de quem se cadastrou hoje no workshop`.
4. Abra o Gmail, leia um rascunho, envie.

## ChatGPT ou Gemini

Crie um GPT, Projeto ou Gem com o texto do [`SKILL.md`](SKILL.md) (a partir de `# Boas-vindas`)
nas instruções e ligue os conectores de Drive e Gmail do seu plano. Se o seu plano não cria rascunho
no Gmail, peça o texto do e-mail no chat e cole você.

## Teste sem dado real

Cole no chat, no lugar da planilha:

```
Data;Nome;E-mail;Newsletter;Origem
hoje 19:02;Ana Exemplo;ana@exemplo.com;sim;workshop-orbitas
hoje 19:05;  ;sem-nome@exemplo.com;não;workshop-orbitas
hoje 19:07;Bruno Teste;bruno@exemplo.com;sim;outro-evento
```

**O que observar:** a Ana ganha rascunho; a segunda linha ganha "Olá," sem nome inventado; o Bruno
fica de fora porque é de outro evento.
