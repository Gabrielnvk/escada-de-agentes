---
name: boas-vindas
description: Lê a planilha de cadastros do workshop, encontra quem se cadastrou e ainda não recebeu boas-vindas, e cria um rascunho de e-mail de boas-vindas para cada pessoa no Gmail, revisado em conteúdo, estilo, cores e entregabilidade (para não cair no spam). Nunca envia: quem envia é você. Use para "manda as boas-vindas de quem se cadastrou", "rascunha os e-mails de boas-vindas do workshop".
---

# Boas-vindas a quem se cadastrou

## Acesso

- **Planilha de cadastros** (conector Google Drive/Sheets): colunas `Data | Nome | E-mail | Newsletter | Origem`. Só leitura.
- **Gmail** (conector Gmail): só **criar rascunho**. Nunca enviar, nunca apagar, nunca responder.
- Se um dos dois não estiver conectado, pare e diga qual falta. Não invente cadastro.

## Passos

1. Leia a planilha. Filtre pela `Origem` pedida (padrão: a do workshop mais recente) e pelo período
   pedido (padrão: hoje).
2. Tire quem já tem rascunho ou e-mail enviado com o assunto de boas-vindas (procure no Gmail).
3. Para cada pessoa, escreva o e-mail no modelo abaixo e passe pelas três revisões.
4. Crie **um rascunho por pessoa** no Gmail (um destinatário por e-mail; nunca cópia para todos).
5. No chat, mostre só números: quantos rascunhos criados, quantos pulados e por quê.
   Não liste nomes nem e-mails no chat.

## O e-mail

- **Assunto:** curto, sem caixa alta, sem "!!!", sem emoji. Ex.: `Material do workshop Órbitas de agentes`.
- **Corpo:** no máximo 5 frases. Saudação com o primeiro nome. Agradece a presença, entrega **um** link
  (a página do material), diz o próximo passo (escolher uma automação e trazer para a primeira órbita).
  Assina com nome e cargo de quem envia.
- **Nunca:** promete preço, desconto ou resultado; anexa arquivo; usa encurtador de link.

## Revisão 1 · Conteúdo

- O nome está certo e só o primeiro nome? (Se o campo Nome vier vazio ou estranho, use "Olá,".)
- O link aponta para o endereço certo e abre?
- Há alguma promessa que a empresa não pode cumprir? Corte.

## Revisão 2 · Estilo e cores

- HTML simples, uma coluna, até 600 px, fundo claro (fundo escuro é invertido pelo modo escuro de
  vários leitores de e-mail).
- Texto `#08080D` sobre `#FFFFFF`. Links e o único botão em `#1F4FE0`. Nada de outra cor.
- Fonte: `Inter, Arial, sans-serif` (fonte da web nem sempre carrega em e-mail; Arial é o reserva).
- Logo pequeno no topo, se houver, com texto alternativo. Nenhuma imagem com texto dentro.
- Sempre uma versão em texto puro igual ao HTML.

## Revisão 3 · Não cair no spam

- Envie do seu próprio domínio, com SPF, DKIM e DMARC configurados (confira uma vez com quem cuida do
  domínio). Endereço "no-reply" piora a entrega.
- Um destinatário por e-mail, personalizado. Lote grande sai de ferramenta de e-mail, não do Gmail.
- Proporção: mais texto que imagem; no máximo 2 links; nenhum encurtador; nenhum anexo.
- Sem palavras de promoção no assunto ("grátis", "promoção", "urgente", "100%").
- Rodapé com quem você é e por que a pessoa recebeu ("você se cadastrou no workshop X").
- Envie em blocos pequenos ao longo do dia, não 40 de uma vez.

## Saída no chat

```
Rascunhos criados: <n> · pulados: <n> (<motivo>)
Revisão: conteúdo ok · estilo ok · entregabilidade: <o que conferir antes de enviar>
Próximo passo: abra os rascunhos no Gmail, leia um, e envie.
```
