# TaskHub API Delphi

[Português (Brasil)](#português-brasil)

TaskHub is a REST API for managing users and tasks. It demonstrates how a Delphi console application exposes JSON endpoints with Horse, protects routes with JWT, and accesses a relational database through FireDAC.

- Sign in to obtain access and refresh tokens.
- Create, list, retrieve, update, and delete users and tasks.
- Page, sort, and filter list results.

## Português (Brasil)

O TaskHub é uma API REST de gerenciamento de usuários e tarefas. O projeto mostra como uma aplicação console em Delphi expõe rotas JSON com Horse, protege o acesso com JWT e usa FireDAC para consultar o banco.

- Autenticação com tokens de acesso e renovação.
- Cadastro, consulta, edição e exclusão de usuários e tarefas.
- Listagens com paginação, ordenação e filtros.

## API

| Method / Método | Route / Rota | Purpose / Finalidade |
| --- | --- | --- |
| POST | `/Login` | Sign in / Entrar |
| GET | `/refrash-token` | Refresh the session / Renovar a sessão |
| GET, POST | `/Usuarios` | List or create users / Listar ou cadastrar usuários |
| GET, PUT, DELETE | `/Usuarios/:id` | Read, update, or delete a user / Consultar, editar ou excluir um usuário |
| GET, POST | `/Tarefas` | List or create tasks / Listar ou cadastrar tarefas |
| GET, PUT, DELETE | `/Tarefas/:id` | Read, update, or delete a task / Consultar, editar ou excluir uma tarefa |

Send a JSON object with `email`, `name`, and `password` to `POST /Login`. Use the returned `accessToken` for protected routes and the `refreshToken` as the Bearer token for the refresh route.

Envie `email`, `name` e `password` em JSON para `POST /Login`. Use o `accessToken` nas rotas protegidas e o `refreshToken` como Bearer na rota de renovação.

```http
GET /Tarefas?limit=10&offset=0 HTTP/1.1
Host: localhost:9000
Authorization: Bearer <accessToken>
```

**Example response with fictional data / Exemplo de resposta com dados fictícios** (200 OK)

~~~json
{
  "Tarefas": [
    {
      "id": 1,
      "titulo": "Revisar o README",
      "descricao": "Conferir o exemplo de paginação.",
      "statustarefa": "P",
      "usuarioId": 7,
      "nome": "Pessoa de demonstração",
      "email": "demo@example.test",
      "statususuario": "S",
      "criadoEm": "2025-10-21T12:00:00.000Z",
      "atualizadoEm": "2025-10-21T12:00:00.000Z"
    }
  ],
  "Records": 1
}
~~~

**EN** — Tarefas is the list for the current page. Records is the total number of tasks in the database.

**PT-BR** — Tarefas contém a página solicitada. Records é a quantidade total de tarefas no banco.

## Local setup · Execução local

**EN** — Install Delphi with FireDAC and the dependencies listed in [boss.json](boss.json). Configure a development database, a test user, and a local JWT signing key for your environment. Open [main.dpr](main.dpr), build, and run the project. The API listens on port `9000`. Database provisioning is required before testing the endpoints.

**PT-BR** — Instale o Delphi com FireDAC e as dependências do [boss.json](boss.json). Configure um banco de desenvolvimento, um usuário de teste e uma chave JWT local. Abra [main.dpr](main.dpr), compile e execute o projeto. A API escuta na porta `9000`. Prepare o banco antes de testar as rotas.

The [controllers](controller), [data module](DAO), and [shared helpers](Utils) contain the route, database, and utility code respectively.

As [rotas](controller), o [módulo de dados](DAO) e as [rotinas compartilhadas](Utils) ficam nessas pastas.
