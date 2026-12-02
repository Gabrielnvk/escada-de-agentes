# Degrau 2 · Radar semanal de concorrentes

**Problema:** acompanhar concorrentes e o setor depende de alguém lembrar de olhar. Quando
olha, não sobra registro do que já foi visto e a mesma notícia volta toda semana.

## Por que é Degrau 2

| Pergunta | Resposta | Degrau |
|---|---|---|
| Quem dispara? | Um horário: toda segunda às 8h | **2** |
| Onde fica o estado? | Uma planilha com coluna de ID, para lembrar o que já foi visto | **2** |
| Quanto custa um erro? | Médio: uma linha errada se apaga, nada sai da empresa | 2 |

O que sobe do Degrau 1 para o 2 é **memória entre rodadas**. Sem a planilha, a rotina não
sabe o que já mostrou. As três regras da planilha (um único escritor, só acrescenta,
coluna de ID) são o que deixa uma planilha servir de memória sem virar bagunça.

## Passos

1. Crie uma planilha "Radar" com uma aba `itens` e as colunas do [`SKILL.md`](SKILL.md).
2. Edite a seção **Configuração** do `SKILL.md`: empresas, temas, link da planilha.
3. Rode uma vez à mão e confira a planilha.
4. Só depois agende.

## Claude

- **Skill:** envie a pasta como `.zip` (igual ao Degrau 1).
- **Agendar:** no Claude Cowork, crie uma tarefa agendada pedindo ao Claude
  ("toda segunda às 8h, rode o radar semanal"). Roda na nuvem, sem o computador ligado.
  Só nos planos pagos.
- A planilha precisa estar acessível ao Claude pelo conector do Google Drive.

## ChatGPT ou Gemini

Cole o texto do `SKILL.md` (a partir de `# Radar semanal`) como prompt de uma
**tarefa agendada** (ChatGPT) ou de uma **ação agendada** (Gemini), com a frequência
"toda segunda às 8h".

Limite atual: nem toda tarefa agendada consegue **escrever** numa planilha. Se a sua não
consegue, peça a saída como tabela no formato das colunas e cole na planilha. A coluna de
ID continua evitando duplicata, só que você é o escritor.
