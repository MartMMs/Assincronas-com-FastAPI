# Transactions API

API desenvolvida com FastAPI para controlar contas e lancamentos financeiros de uma aplicacao bancaria. O projeto permite autenticar um usuario, criar contas, consultar saldos, registrar transacoes de deposito e saque, e listar o historico de movimentacoes por conta.

## Visao geral

Esta API foi pensada como um microservico de operacoes bancarias. A aplicacao trabalha com dois conceitos principais:

- **Conta**: armazena `user_id`, saldo atual e data de criacao.
- **Transacao**: registra entradas e saidas de dinheiro vinculadas a uma conta.

O fluxo foi organizado em camadas para manter a responsabilidade bem separada:

- `controllers/`: expoe as rotas HTTP.
- `services/`: concentra as regras de negocio.
- `models/`: define as tabelas do banco.
- `schemas/`: valida os dados de entrada.
- `views/`: define os modelos de resposta da API.
- `security.py`: cuida de login e validacao do JWT.
- `database.py`: centraliza a conexao com o banco.

## Tecnologias utilizadas

- FastAPI
- SQLAlchemy
- databases
- JWT
- Pydantic
- Alembic
- Uvicorn

## Estrutura principal do projeto

```text
src/
├── main.py
├── config.py
├── database.py
├── security.py
├── exceptions.py
├── controllers/
├── models/
├── schemas/
├── services/
└── views/
```

Arquivos importantes:

- `src/main.py`: inicializa a aplicacao FastAPI, registra rotas, middleware e tratamento de erros.
- `src/controllers/auth.py`: autentica o usuario e gera token JWT.
- `src/controllers/account.py`: cria e lista contas, alem de listar transacoes por conta.
- `src/controllers/transaction.py`: cria transacoes financeiras.
- `src/services/transaction.py`: aplica as regras de deposito, saque e atualizacao de saldo.
- `src/security.py`: assina e valida tokens.

## Autenticacao

A API usa **Bearer Token JWT**.

Fluxo:

1. O usuario envia o `user_id` em `/auth/login`.
2. A API devolve um `access_token`.
3. Esse token deve ser enviado no header `Authorization` nas rotas protegidas.

Exemplo:

```http
Authorization: Bearer SEU_TOKEN_AQUI
```

## Endpoints

### Auth

#### `POST /auth/login`

Gera um token de acesso a partir do `user_id` informado.

Request:

```json
{
	"user_id": 1
}
```

Response:

```json
{
	"access_token": "eyJhbGciOi..."
}
```

### Accounts

Todas as rotas abaixo exigem autenticacao.

#### `GET /account/?limit=10&skip=0`

Lista contas com paginação.

Resposta: lista de contas com `id`, `user_id`, `balance` e `created_at`.

#### `POST /account/`

Cria uma nova conta.

Request:

```json
{
	"user_id": 1,
	"balance": 150.75
}
```

#### `GET /account/{id}/transactions?limit=10&skip=0`

Lista as transacoes vinculadas a uma conta especifica.

### Transactions

Todas as rotas abaixo exigem autenticacao.

#### `POST /acconts/`

Cria uma transacao financeira. A rota esta registrada no codigo exatamente como `/acconts`.

Request:

```json
{
	"account_id": 1,
	"type": "deposit",
	"amount": 50
}
```

Tipos aceitos:

- `deposit`
- `withdrawal`

Resposta: a transacao criada com `id`, `account_id`, `type`, `amount` e `timestamp`.

## Regras de negocio

- Saques nao podem deixar a conta com saldo negativo.
- Se a conta informada nao existir, a API retorna `404`.
- Erros de negocio, como falta de saldo, retornam `409`.
- A criacao de transacao e atualizacao de saldo ocorrem dentro de uma transacao de banco para manter consistencia.

## Modelos de dados

### Conta

- `id`
- `user_id`
- `balance`
- `created_at`

### Transacao

- `id`
- `account_id`
- `type`
- `amount`
- `timestamp`

## Execucao local

O projeto usa Python `>= 3.14` e Poetry.

### 1. Instalar dependencias

```bash
poetry install
```

### 2. Configurar variaveis de ambiente

Crie um arquivo `.env` na raiz do projeto com a URL do banco e o ambiente de execucao.

Exemplo:

```env
DATABASE_URL=sqlite:///./bank.db
ENVIRONMENT=development
```

### 3. Executar a aplicacao

```bash
poetry run uvicorn src.main:app --reload
```

Por padrao, o FastAPI sobe com a documentacao interativa em:

- `http://127.0.0.1:8000/docs`

## Deploy

O script `render-deploy.sh` executa as migracoes antes de subir a aplicacao:

```bash
alembic upgrade head
uvicorn src.main:app --host 0.0.0.0 --port $PORT
```

## Observacoes importantes

- A aplicacao registra tratamento para `AccountNotFoundError` e `BusinessError`.
- O token JWT expira em 30 minutos.
- O arquivo `bank.db` ja existe no projeto, indicando uso de SQLite em ambiente local.

## Exemplo de uso rapido

1. Faça login em `/auth/login`.
2. Copie o `access_token`.
3. Crie uma conta em `/account/`.
4. Registre um deposito ou saque em `/acconts/`.
5. Consulte o historico em `/account/{id}/transactions`.

## Autor

Projeto desenvolvido por Matheus Martins Moreira.
