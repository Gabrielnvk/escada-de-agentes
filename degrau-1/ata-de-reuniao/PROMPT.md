# Prompt para construir ao vivo — Degrau 1

Cole no Claude (claude.ai ou app). Funciona igual no ChatGPT e no Gemini; lá o resultado
vira as instruções de um GPT/Gem em vez de uma skill.

```
Quero uma skill que transforme anotações ou a transcrição de uma reunião numa ata de uma página.

Regras:
- Separe o que foi DECIDIDO do que foi só discutido.
- Próximos passos em tabela: o quê, quem, até quando. Se não foi dito, escreva "a definir". Nunca chute um nome.
- O que ficou em aberto vai numa lista separada.
- Se faltar data ou participantes, pergunte uma vez antes de escrever.
- Nunca envie a ata para ninguém: mostre e pergunte se quero ajustar.

Escreva a skill (SKILL.md) e depois teste com estas anotações: <cole uma reunião real, anonimizada>
```

**O que observar:** a regra "nunca chute um nome" é a diferença entre uma ata útil e uma ata
perigosa. Mostre o teste sem a regra e com a regra.

**Se travar ao vivo:** use o [`SKILL.md`](SKILL.md) pronto desta pasta.
