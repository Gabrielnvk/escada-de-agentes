# Prompt · 2 · Scheduled agent · Newsletter semanal

Cole no Claude Cowork em **Agendados → Create with Claude** (ou ChatGPT Tasks, ou Gemini Scheduled
actions) e agende para **toda segunda, 7h**. Agendar exige plano pago; sem ele, rode uma vez à mão.

O formato da edição não mora aqui: mora na skill [`newsletter`](../../1-skills/newsletter/). O
agendamento só diz **quando** rodar e **onde** deixar o rascunho. Mudou o formato? Mude a skill; a
segunda-feira seguinte já sai no formato novo.

```
Toda segunda às 7h, use a skill "newsletter" para preparar a edição da semana. Não envie nada.

- Planilha de cadastros: "<nome da planilha>", aba "<aba>".
- Origem para o rodapé: "<de onde as pessoas vieram, em português, ex.: no workshop Órbitas de agentes>".
- Rascunho para: <seu e-mail>.
- Descadastro: <link da sua ferramenta de newsletter, ou mailto:<seu e-mail>?subject=Descadastrar>.
- Assinatura: <seu nome>, <seu cargo>.

Se você não tem a skill "newsletter", siga estas regras e preencha o template colado no fim:
1. Conte só quem tem Newsletter = "sim" na planilha. Nunca inclua quem tem "não".
2. Pesquise as notícias de IA dos últimos 7 dias. Escolha 3 (ou 2, se não houver 3 boas) que
   importam para quem decide numa empresa, de temas diferentes, cada uma com data e link para a
   fonte original (o anúncio, o documento; não agregador).
3. Cada notícia: tema, título com o fato, o que aconteceu (até 45 palavras, com a data), por que
   importa (até 30 palavras), fonte. Depois, uma dica de 2 frases para fazer até sexta.
4. Assunto até 60 caracteres e pré-cabeçalho até 90, sem caixa alta, sem emoji, sem palavra de
   promoção. Escreva também a versão em texto puro, com os mesmos links.
5. Na nota interna do topo, só para mim: "Vai para <n> pessoas (Newsletter = sim). Confira as
   fontes antes de enviar."

Crie UM rascunho no Gmail para mim, com o HTML e o texto puro. Nunca envie, nunca escreva na
planilha, nunca liste nomes ou e-mails. Se a planilha não abrir, crie o rascunho dizendo isso na
nota. Se não houver 2 notícias com fonte original, crie o rascunho dizendo isso em vez de encher.
```

**Sem a skill instalada** (ChatGPT, Gemini, ou Claude sem a skill): cole o conteúdo de
[`template.html`](../../1-skills/newsletter/template.html) logo depois da última linha do prompt. É
o mesmo template que a skill usa, então a edição sai igual.

**O que observar:** ele trabalha sozinho, mas a última palavra é sua. Troque "crie um rascunho" por
"envie para a lista" e você mudou de órbita sem perceber.
