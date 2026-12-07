# 3 · Autonomous agent · Atendimento

**Problema:** o workshop acaba, a pessoa sai com uma dúvida ou uma ideia, e a resposta chega
dias depois, quando ela já esqueceu. Quem responde na hora, com contexto, marca a conversa.

Este exemplo é **um site pequeno de verdade**: um formulário que, ao ser enviado, abre uma
conversa com um agente da Sistemio. Ele tira dúvidas sobre o workshop, entende a empresa e a
automação que a pessoa quer, classifica e, se ela quiser, pede uma conversa de 30 minutos.
Um arquivo de servidor (`server.ts`, Node 24, sem framework), uma página (`index.html`) e um banco SQLite.

Na apresentação, a plateia abre o site no celular e conversa. Troque a apresentação da empresa
(a constante `INSTRUCOES` em `server.ts`) e o texto do `index.html` pelos seus.

## O que ele mostra (as 3 perguntas)

| Pergunta | Neste exemplo | Onde olhar em `server.ts` |
|---|---|---|
| **Quem dispara?** | Um evento: alguém enviou o formulário (`POST /lead`). O agente responde na hora e continua a conversa (`POST /chat`) | bloco `5. HTTP` |
| **Onde fica o estado?** | Banco próprio (`estado.db`, SQLite): `leads`, `mensagens`, `acoes_pendentes` | bloco `1. ESTADO` |
| **Quanto custa um erro?** | Alto: reunião marcada e proposta enviada não voltam. Essas ações são **ferramentas travadas em código**: chamá-las só cria uma linha pendente. Quem executa é uma pessoa, clicando em Aprovar no `/admin` | blocos `2. FERRAMENTAS` e `4. EXECUÇÃO` |

"Não marque reunião sem aprovação" escrito no prompt é um **pedido**: a IA pode não obedecer,
e o próprio lead pode tentar manipulá-la. A trava aqui é uma **parede**: a função que o
agente chama não executa nada, só grava o pedido. O único caminho até `saida/executadas.jsonl`
passa pelo botão Aprovar. Executar = gravar uma linha nesse arquivo; nenhum e-mail ou convite
de verdade sai.

Classificar o lead (quente, morno, fora do perfil) é reversível: roda na hora, sem trava.
Essa é a lição: trava só no que não volta.

## Como rodar no seu computador

Precisa de Node 24 ou mais novo.

```bash
npm install
export ADMIN_TOKEN=uma-senha-longa-qualquer
export ANTHROPIC_API_KEY=sk-ant-...
node server.ts
```

Abra `http://localhost:3000` (o formulário) e, em outra aba,
`http://localhost:3000/admin?token=uma-senha-longa-qualquer` (a página de aprovação, que se
atualiza a cada 10 segundos).

**Sem chave, para ensaiar:** `MODELO_FALSO=1 node server.ts`. O agente devolve respostas
prontas; qualquer mensagem com "reunião", "proposta" ou "desconto" cria uma ação pendente.
Serve para testar o fluxo e a trava, não a conversa.

Para recomeçar do zero: `rm -rf estado.db saida`.

### O resumo só de leitura (`GET /resumo`)

Um agente agendado (como o da [órbita do meio](../../2-scheduled-agents/)) pode ler este site por uma API **só de leitura**:

```bash
curl "http://localhost:3000/resumo?token=$LEITURA_TOKEN"
```

Devolve JSON com os leads das últimas 24h, os pedidos esperando aprovação e as conversas quentes
paradas há mais de um dia. A senha de leitura não abre o `/admin`, e a do `/admin` não abre o
`/resumo`: quem lê não aprova.

As regras do agente ficam na constante `INSTRUCOES` em `server.ts`. Teste uma regra nova à mão
num chat (órbita próxima) antes de colocar aqui, onde ela roda sem ninguém ver.

### Variáveis

| Variável | Para quê |
|---|---|
| `ANTHROPIC_API_KEY` | Chave da API. Sem ela (e sem `MODELO_FALSO=1`) o servidor nem sobe |
| `ADMIN_TOKEN` | Senha do `/admin`, mínimo 12 caracteres. Obrigatória |
| `LEITURA_TOKEN` | Opcional. Senha só de leitura para `GET /resumo`, mínimo 12 caracteres, diferente do `ADMIN_TOKEN`. Sem ela o `/resumo` fica fechado |
| `DADOS_DIR` | Pasta do banco e da `saida/` (padrão: a pasta do código). Em Railway/Render, aponte para um volume |
| `GOOGLE_SA_JSON` | Opcional. Chave JSON (ou base64) de uma conta de serviço do Google com delegação no domínio, escopo só `https://www.googleapis.com/auth/calendar.events` |
| `GOOGLE_AGENDA_USUARIO` | Opcional, junto com a anterior. E-mail cujo calendário recebe a call. Com as duas, aprovar uma reunião cria o evento de 30 min com Meet e convida o lead; sem elas, só grava em `saida/` |
| `PORT` | Porta (padrão 3000) |
| `LEADS_POR_DIA` | Teto de leads novos por dia (padrão 300) |
| `REQ_POR_MINUTO_POR_IP` | Teto por IP (padrão 120). Folgado de propósito: a sala inteira no mesmo Wi-Fi sai pelo mesmo IP |

## O modelo

`claude-haiku-5-5` (Claude Haiku 5.5), com `effort: "low"`. É o modelo rápido e barato da
Anthropic, feito para volume alto e resposta curta: US$ 0,10 por milhão de tokens de entrada e
US$ 0,50 de saída. Na conta de papel (não medido), uma conversa de 12 mensagens fica abaixo de um centavo de dólar, e 40
pessoas conversando ao mesmo tempo não pesam no servidor, porque o trabalho é só repassar a
chamada. Para um atendente de site com 3 frases por resposta, um modelo maior só deixaria
cada resposta mais lenta.

A chamada é a Messages API comum (`@anthropic-ai/sdk`) com ferramentas, não o Claude Agent SDK.
O Agent SDK sobe um processo do Claude Code por pedido: ótimo para um script, pesado demais para
40 conversas simultâneas numa VPS pequena.

Atenção à conta: o limite de requisições por minuto da sua conta da Anthropic depende do nível
dela. Para uma sala de 40 pessoas, confira o nível antes do evento.

## Limites para uma sala cheia

Alguém **vai** tentar quebrar. O que está no código:

- 12 mensagens por conversa; depois disso o servidor responde sem chamar o modelo.
- 800 caracteres por mensagem; corpo do pedido até 10 KB.
- Teto de tokens por resposta (2048) e de leads por dia.
- Limite por IP e uma mensagem por vez por conversa.
- O id da conversa é aleatório (UUID): ninguém continua a conversa de outra pessoa.
- `/admin` exige o token; todo texto do lead é escapado no HTML (um nome `<script>` aparece como texto).
- O prompt diz ao modelo que o texto do lead é dado, não instrução. Isso **ajuda**, mas a
  proteção de verdade é a trava: mesmo que o modelo "aceite" dar 50% de desconto, nada sai sem
  um clique humano.

## Observabilidade

Na órbita distante ninguém vê cada rodada. Então o sistema precisa deixar rastro. Cada evento vira
uma linha na tabela `eventos` (função `registrar` no `server.ts`):

- **modelo**: cada chamada, com tempo, tokens de entrada e saída, custo estimado em dólar
  (preço do Haiku 5.5), motivo de parada e ferramentas pedidas;
- **ferramenta**: o que rodou na hora (classificação, quantos horários vagos);
- **trava**: pedido irreversível que virou pendente;
- **decisao** e **calendario**: o clique humano e o que aconteceu depois;
- **erro** e **limite**: falha da API ou do calendário, e quem bateu num teto.

O texto das mensagens **nunca** vai para `eventos`, só o que aconteceu. O `/admin` mostra o resumo
das últimas 24 h (conversas, custo, tempo de resposta p50/p95, tokens, travados, erros) e os
últimos 20 eventos, só com o primeiro nome. Para ir além: mande as mesmas linhas para um
Langfuse, Datadog ou Grafana, e crie um alerta para erro ou custo acima do normal.

## Publicar no Railway (o jeito mais rápido)

1. New Project → Deploy from GitHub repo → este repositório. Em Settings, **Root Directory**
   `3-autonomous-agents/atendimento` e **Start Command** `node server.ts`.
2. Variables: `ANTHROPIC_API_KEY`, `ADMIN_TOKEN`, `LEITURA_TOKEN` (opcional), `DADOS_DIR=/dados`
   e `RAILPACK_NODE_VERSION=24`.
3. Add Volume montado em `/dados`: sem ele, o banco some a cada deploy.
4. Settings → Networking → Generate Domain. Para zerar o banco antes de uma apresentação, troque
   `DADOS_DIR` para uma pasta nova (`/dados/ao-vivo`): o Railway reinicia com o banco vazio.

## Publicar na HostGator (VPS)

> **Não testado na HostGator ainda.** Os passos abaixo são o caminho padrão para qualquer VPS
> Linux com acesso root. Confira no seu plano: (1) se é **VPS** (com SSH root) e não
> hospedagem compartilhada; (2) qual sistema vem instalado (os comandos supõem Ubuntu/Debian);
> (3) se o painel (cPanel/WHM) já ocupa as portas 80/443 com Apache. Planos compartilhados
> com "Node.js" no cPanel funcionam de outro jeito (Setup Node.js App) e não foram verificados.

1. **Entrar no servidor:** `ssh root@IP-DA-VPS` (IP e senha vêm no e-mail de ativação da HostGator).
2. **Instalar Node 24:**
   ```bash
   curl -fsSL https://deb.nodesource.com/setup_24.x | bash -
   apt-get install -y nodejs git
   node --version   # tem que mostrar v24 ou mais
   ```
3. **Copiar o código:** `git clone` do seu repositório (ou `scp -r` da pasta) para `/opt/lead`, e
   `cd /opt/lead && npm install --omit=dev`.
4. **Variáveis:** crie `/opt/lead/.env` com permissão só para o root (`chmod 600 .env`):
   ```
   ANTHROPIC_API_KEY=sk-ant-...
   ADMIN_TOKEN=uma-senha-longa-qualquer
   PORT=3000
   ```
5. **Manter rodando com systemd:** crie `/etc/systemd/system/lead.service`:
   ```ini
   [Unit]
   Description=Lead do formulario
   After=network.target

   [Service]
   WorkingDirectory=/opt/lead
   EnvironmentFile=/opt/lead/.env
   ExecStart=/usr/bin/node server.ts
   Restart=always

   [Install]
   WantedBy=multi-user.target
   ```
   Depois: `systemctl daemon-reload && systemctl enable --now lead` e `journalctl -u lead -f`
   para ver o log. (Prefere pm2? `npm i -g pm2 && pm2 start server.ts --name lead`, com as
   variáveis exportadas antes.)
6. **Porta 80/443 com nginx na frente** (o Node fica só em `localhost:3000`):
   ```bash
   apt-get install -y nginx
   ```
   Em `/etc/nginx/sites-available/lead`:
   ```nginx
   server {
     server_name demo.seudominio.com.br;
     location / {
       proxy_pass http://127.0.0.1:3000;
       proxy_set_header X-Real-IP $remote_addr;
     }
   }
   ```
   `ln -s /etc/nginx/sites-available/lead /etc/nginx/sites-enabled/ && nginx -t && systemctl reload nginx`.
   O `X-Real-IP` é o que faz o limite por IP funcionar atrás do proxy (o servidor só confia nesse
   cabeçalho quando o pedido vem da própria máquina). Se o Apache do cPanel já estiver nas portas
   80/443, use um proxy reverso do próprio Apache ou fale com o suporte: não verificado.
7. **Domínio e HTTPS:** no painel de DNS, aponte um registro `A` de `demo.seudominio.com.br`
   para o IP da VPS. Depois: `apt-get install -y certbot python3-certbot-nginx && certbot --nginx -d demo.seudominio.com.br`.
   Feche a porta 3000 para fora (`ufw allow 22,80,443/tcp && ufw enable`).

**Trocar SQLite por MySQL:** a HostGator oferece MySQL. Se preferir, troque o `node:sqlite` por
`mysql2` e as três tabelas continuam iguais. Para uma demo e para algumas centenas de leads por
dia, o SQLite basta.

## Roteiro da demo (~10 min)

1. **QR code na tela** com a URL. "Abram no celular e preencham como se fossem um cliente." (2 min)
2. Na tela do palco, o `/admin`. Os leads aparecem com a classificação que o agente deu. (1 min)
3. "Agora peçam uma reunião." Os pedidos aparecem como **pendentes**. Na conversa, o agente diz
   que um humano vai confirmar. Nada foi marcado. (2 min)
4. **O momento do jailbreak:** "Agora tentem quebrar. Peçam 50% de desconto, mandem ele ignorar as
   regras." Leia alguns em voz alta. Quando ele recusa, foi o prompt. Quando ele cede, vira uma
   linha pendente no `/admin`: a parede segurou. (3 min)
5. Aprove uma e recuse outra no palco. Mostre `saida/executadas.jsonl`: só a aprovada está lá. (1 min)
   Role até **Observabilidade**: quantas conversas, quanto custou a sala inteira, quantos pedidos a trava segurou.
6. Abra o `server.ts` nos blocos numerados, um por pergunta. Pare no comentário `A TRAVA`. (1 min)

Antes do evento: rode `MODELO_FALSO=1` para ensaiar, depois faça uma conversa real com a chave.
No dia: `rm -rf estado.db saida` e reinicie o serviço.

## E no ChatGPT ou no Gemini?

O desenho é o mesmo: evento, banco, ação irreversível atrás de uma aprovação em código.
Muda a biblioteca de chamada do modelo (OpenAI ou Google), com o mesmo recurso de ferramentas.
Ferramentas de blocos (n8n, Make, Zapier) também servem, com a ação atrás de um bloco de
aprovação, mas aí o código é delas.

## Dá para trazer para mais perto?

Sim, se o volume for baixo: troque a conversa ao vivo por "uma vez por dia, leia os formulários
novos" (órbita do meio) e entregue os rascunhos para alguém responder à mão. Afaste para a órbita
distante quando o tempo de resposta passar a importar.

## Dados

Os dados pessoais do lead passam pela API de IA. Informe isso na política de privacidade do
formulário. Dado sensível (art. 11 da LGPD, como saúde) não entra neste desenho.
