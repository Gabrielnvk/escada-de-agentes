---
name: newsletter
description: Escreve a edição semanal da newsletter de IA da Sistemio no formato da casa (2 ou 3 notícias dos últimos 7 dias, cada uma com data e fonte original, uma dica prática, rodapé com descadastro), no template HTML da marca e em texto puro, e deixa UM rascunho no Gmail contando só quem marcou Newsletter = sim. Nunca envia. Use quando alguém pedir "faz a newsletter da semana", "rascunha a edição de IA", e quando o agendamento de segunda às 7h pedir a edição.
---

# Newsletter semanal de IA

Esta skill é o formato da newsletter, e só existe aqui. Serve igual para uma pessoa que pede no chat
(órbita próxima) e para o agendamento de segunda às 7h (órbita do meio): muda quem chama, não o que sai.

## Acesso

- **Planilha de cadastros** (conector Drive/Sheets): colunas `Data | Nome | E-mail | Newsletter | Origem`.
  Só leitura. Nunca escreva nela.
- **Busca na web:** só leitura.
- **Gmail:** só **criar rascunho**. Nunca enviar, nunca apagar, nunca responder.
- Se a planilha não abrir, crie o rascunho mesmo assim e diga isso na nota interna
  ("planilha não abriu; não sei para quantas pessoas vai"). Não invente cadastro nem número.
- Sem Gmail (ex.: ChatGPT ou Gemini sem conector), entregue o HTML e o texto puro no chat, em dois
  blocos de código, e diga "cole no seu e-mail ou na sua ferramenta de newsletter".

## Privacidade

- Quem entra: só `Newsletter = sim` (aceite "Sim", "SIM", "sim " com espaço). Vazio, "não", "talvez"
  ou qualquer outra coisa é não. Quem marcou `não` nunca entra, nem "só dessa vez" (LGPD: consentimento).
- Nome e e-mail de quem se cadastrou **nunca aparecem** no chat, no rascunho ou na edição. Só o número.
  (A conversa pode estar sendo gravada ou projetada.)
- A edição é a mesma para todos: sem nome, sem campo personalizado.

## Passos

1. Leia a planilha e conte quem tem `Newsletter = sim`. Guarde só o número.
2. Pesquise as notícias de IA dos **últimos 7 dias**, contados de hoje para trás. Escreva o período
   (ex.: `30 nov – 6 dez 2026`).
3. Escolha **3** notícias (ou 2, se não houver 3 boas; nunca encha com uma fraca). Critérios:
   - importa para quem decide numa empresa brasileira (C-level, produto, tecnologia);
   - tem **fonte original**: o anúncio da empresa, o documento do governo, o estudo. Agregador e
     newsletter de terceiros servem para achar a notícia, não para citar;
   - **temas diferentes** quando possível (não duas de Segurança se houver uma boa de outro tema);
   - fato, não rumor. Lançamento sem uso prático fica de fora.
4. Abra cada fonte e confira data, números e nomes. O que você não conseguiu conferir na fonte, não
   escreve.
5. Preencha o [`template.html`](template.html) e escreva o texto puro (formatos abaixo).
6. Passe pelas três revisões.
7. Crie **um** rascunho no Gmail, endereçado a quem pediu (não à lista), com o HTML e o texto puro.
8. Responda no chat no formato de "Saída no chat".

## A edição

| Campo | Regra |
|---|---|
| `ASSUNTO` | até 60 caracteres, diz a notícia principal. Caixa normal, sem emoji, sem "!", sem palavra de promoção. Ex.: `IA na semana: Claude dentro do seu data center` |
| `PREHEADER` | 40 a 90 caracteres, complementa o assunto com as outras notícias. Não repete o assunto. |
| `PERIODO` | `30 nov – 6 dez 2026` |
| `TITULO` | uma frase, até 70 caracteres, sem caixa alta |
| `ABERTURA` | até 2 frases, até 40 palavras: o fio que liga as notícias |
| `ITEM_TEMA` | uma palavra: Segurança, Infraestrutura, Modelos, Regulação, Mercado, Trabalho… |
| `ITEM_TITULO` | o fato, com sujeito e verbo, sem adjetivo. Até 80 caracteres. |
| `ITEM_FATO` | o que aconteceu, com a data. Até 2 frases e **45 palavras**. |
| `ITEM_IMPORTA` | por que importa para quem decide numa empresa brasileira. 1 frase, até **30 palavras**. |
| `ITEM_FONTE_NOME` | quem publicou, curto (até 25 caracteres): `Amazon`, `Casa Branca`, `Cloudflare` |
| `ITEM_FONTE_DATA` | data da publicação: `2 dez 2026` |
| `ITEM_FONTE_URL` | link completo da fonte original, `https://`, sem encurtador e sem parâmetro de rastreio |
| `DICA` | 2 frases, algo que dá para fazer até sexta, ligado a uma das notícias |
| `REMETENTE_NOME` / `REMETENTE_CARGO` | pessoa real e cargo: `Gabriel Novak` / `Fundador, Sistemio` |
| `ORIGEM_LEGIVEL` | de onde a pessoa veio, **em português legível**, nunca o código da coluna: `no workshop Órbitas de agentes`, não `workshop-orbitas`. Se houver mais de uma origem: `num evento ou no site da Sistemio`. |
| `LINK_DESCADASTRO` | o link da ferramenta de newsletter; sem ferramenta, `mailto:<endereço de resposta>?subject=Descadastrar` |
| `NOTA_INTERNA` | `Vai para <n> pessoas (Newsletter = sim). Confira as <k> fontes antes de enviar.` |

### Tom

- Datado e verificável: toda notícia tem data e fonte original.
- Sem hype: nada de "revolucionário", "mudou tudo", "você precisa ver", "imperdível". O fato e por
  que importa. Número só com fonte. Se a própria fonte diz que algo é incerto, diga também.
- Português do Brasil, frases curtas, termo técnico explicado na primeira vez.

### O texto puro

Mesmo conteúdo do HTML, na mesma ordem, linhas quebradas em até 72 caracteres (link fica inteiro,
sozinho na linha). Começa com a nota interna e uma linha `----- apague até aqui -----`. Modelo:

```
Nota para você: Vai para 2 pessoas (Newsletter = sim). Confira as 3
fontes antes de enviar.
----- apague até aqui -----

<TITULO>
IA na semana · <PERIODO>

<ABERTURA>

01 · <TEMA> · <data>
<TITULO DA NOTÍCIA>
<FATO>
Por que importa: <IMPORTA>
Fonte: <NOME>
https://...

(02 e 03 iguais)

Dica da semana
<DICA>

Alguma dessas mexe com a sua empresa? Responda este e-mail: eu leio
todas as respostas.

<REMETENTE_NOME>
<REMETENTE_CARGO>

--
Você recebe porque se cadastrou <ORIGEM_LEGIVEL> e marcou que queria
a newsletter.
Descadastrar: <LINK_DESCADASTRO>
https://sistemio.ai
```

## Revisão 1 · Conteúdo

- Cada notícia é dos últimos 7 dias e a data está escrita?
- Cada link abre e é a fonte original (não agregador)?
- Cada número, nome e data bate com a fonte?
- São fatos diferentes e, se possível, temas diferentes?
- Nenhuma promessa da Sistemio (preço, resultado, desconto).
- Nenhum nome ou e-mail de cadastro em lugar nenhum.

## Revisão 2 · Estilo e marca

- Use o [`template.html`](template.html) sem mudar a estrutura: tabela, CSS inline, uma coluna,
  600 px de largura máxima. A composição é do template; você só preenche.
- Cores da Sistemio, e só elas: fundo `#F4F2EC`, texto `#08080D`, faixas `#08080D` com texto
  `#F4F2EC`, destaque e links `#1F4FE0`, destaque sobre fundo escuro `#5B7FFF`, faixa no modo escuro
  `#16161F`. Nenhuma outra cor.
- Fontes com reserva (a fonte da web não carrega no Gmail; o que o leitor do Gmail vê é Arial):
  títulos `'Inter Tight', Inter, Arial, sans-serif`; texto `Inter, Arial, sans-serif`;
  datas e rótulos `'JetBrains Mono', Consolas, 'Courier New', monospace`.
- Rótulos em caixa normal ("Dica da semana", não "DICA DA SEMANA").
- Nenhuma imagem com texto dentro. O template não usa imagem: a marca é o ponto azul e a palavra
  `sistemio` em texto. Se puser logo, ele tem `alt="Sistemio"`. A edição se lê inteira com as imagens
  bloqueadas.

## Revisão 3 · Não cair no spam

- [ ] Versão em texto puro com o mesmo conteúdo.
- [ ] HTML abaixo de 100 KB (acima de ~102 KB o Gmail corta a mensagem e esconde o rodapé, com o
      descadastro junto).
- [ ] Pré-cabeçalho preenchido (o template já tem o enchimento que impede o Gmail de puxar o corpo
      para a prévia).
- [ ] Nenhum encurtador de link; todos `https://` completos; no máximo 6 links.
- [ ] Sem CAIXA ALTA (sigla pode: NSA, AWS) e sem "grátis", "urgente", "promoção", "100%", "!!!" no
      assunto ou no corpo.
- [ ] Toda imagem com `alt`; mais texto que imagem.
- [ ] Remetente real, do seu domínio, com SPF, DKIM e DMARC configurados (confira uma vez com quem
      cuida do domínio). Endereço de resposta que alguém lê; nada de "no-reply".
- [ ] Descadastro no rodapé, no HTML e no texto puro. Quem pede para sair muda para `não` na planilha.
- [ ] Lista com mais de algumas dezenas de pessoas sai de uma ferramenta de newsletter (Brevo,
      Mailchimp, Resend, Substack), não do Gmail: o Gmail pede a remetentes de volume o cabeçalho
      `List-Unsubscribe` de um clique, e um rascunho do Gmail não tem como colocá-lo. A ferramenta
      põe, e cuida de limite diário e reputação.

## O rascunho

- Para: quem pediu a edição (no agendamento, o e-mail de quem agendou). Nunca a lista.
- Assunto: o `ASSUNTO` da edição.
- Corpo: o HTML preenchido, com o bloco de nota interna no topo; o texto puro como alternativa.
  No conector Gmail do Claude: HTML em `htmlBody`, texto puro em `body`. O conector **remove imagem
  por URL externa** do rascunho; por isso o template não tem imagem (a marca é texto). Se for pôr
  logo, ele vai como anexo inline (`cid:`), com `alt`.
- O estilo importante está inline no HTML. O bloco `<style>` (celular e modo escuro) é um extra: se o
  editor do Gmail tirar, a edição continua legível.
- A nota interna é o único lugar onde o número aparece. Ela tem de ser apagada antes de enviar; o
  bloco diz isso, e a saída no chat lembra.

## Saída no chat

```
Edição de <PERIODO> pronta como rascunho no Gmail.
Vai para <n> pessoas (Newsletter = sim).
Assunto: <ASSUNTO> (<k> caracteres)
1. <título 1> · <fonte>, <data>
2. <título 2> · <fonte>, <data>
3. <título 3> · <fonte>, <data>
Revisão: conteúdo ok · marca ok · entrega: <o que conferir antes de enviar>
Antes de enviar: abra as fontes e apague a nota do topo.
```

Nunca nomes nem e-mails de cadastro.
