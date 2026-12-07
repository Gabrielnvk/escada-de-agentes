# Conexões: o que o agente alcança

Vale para qualquer órbita. A conexão não define a órbita; **a permissão define.**
Ler é seguro. Escrever pede trava.

## 1. MCP pronto

As ferramentas que você já usa: Gmail, Google Agenda, Drive, Slack, Notion e outras.

- **Claude:** Configurações → Conectores. Um clique e uma autorização.
- **ChatGPT e Gemini:** cada um tem a sua lista de conectores/apps. Confira o que o seu plano libera.

Comece com o mínimo: se o agente só precisa ler a agenda, não autorize criar eventos.

## 2. A API da sua empresa como MCP

MCP (Model Context Protocol) é o padrão para expor ferramentas a um agente. Um servidor MCP
pequeno fica na frente da sua API e oferece 2 ou 3 funções com nome claro:

| Ferramenta | O que faz | Permissão |
|---|---|---|
| `buscar_cliente(nome)` | consulta o cadastro | leitura |
| `listar_pedidos(cliente_id, dias)` | pedidos recentes | leitura |
| `criar_pedido(...)` | cria um pedido | **escrita: com trava** |

O agente não vê a API inteira, só essas funções. Quem decide o que entra é você.
Os SDKs oficiais (TypeScript, Python) fazem um servidor desses em poucas dezenas de linhas:
[modelcontextprotocol.io](https://modelcontextprotocol.io).

## 3. O banco de dados da empresa

Um servidor MCP de banco (Postgres, MySQL, SQLite) deixa o agente consultar em SQL.

- Crie um **usuário só de leitura** para o agente. A trava fica no banco, não no prompt.
- Se der, aponte para uma réplica ou para uma visão com só as tabelas que ele precisa.
- Nunca entregue ao agente o usuário da aplicação.

## Regra de bolso

| O agente vai… | Faça assim |
|---|---|
| Só ler | Conecte, com o menor acesso possível |
| Escrever algo que se desfaz | Conecte e registre tudo que ele escreveu |
| Escrever algo que não volta (e-mail, pagamento, pedido) | A ferramenta só cria um pedido pendente; uma pessoa aprova. Veja a [órbita distante](3-autonomous-agents/lead-do-formulario/) |
