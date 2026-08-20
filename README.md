# API de Controle Financeiro Pessoal

![Java](https://img.shields.io/badge/Java-21%2B-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![Spring Data JPA](https://img.shields.io/badge/Persistence-Spring%20Data%20JPA-blue)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791)
![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-Educacional-lightgrey)

## Descrição

A **API de Controle Financeiro Pessoal** é uma aplicação REST desenvolvida com **Java e Spring Boot** com o objetivo de auxiliar no gerenciamento de finanças pessoais.

A versão **1.0.0** representa o **MVP (Minimum Viable Product)** da aplicação, disponibilizando as funcionalidades essenciais para cadastro e gerenciamento de usuários, categorias e transações financeiras.

O projeto foi desenvolvido com foco no aprendizado de conceitos fundamentais do desenvolvimento backend, incluindo arquitetura em camadas, APIs REST, persistência de dados com **Spring Data JPA** e integração com banco de dados relacional.

Nesta versão são abordados os seguintes conceitos:

* Desenvolvimento de APIs REST;
* Organização em camadas (Controller, Service e Repository);
* Persistência utilizando Spring Data JPA;
* Mapeamento objeto-relacional (ORM);
* Relacionamentos entre entidades;
* Operações CRUD;
* Manipulação de exceções;
* Estruturação de projetos Spring Boot;
* Integração com PostgreSQL.

> **Status:** versão `1.0.0` em desenvolvimento.

---

# Instrução de instalação

Para executar a aplicação localmente é necessário possuir o ambiente Java configurado e um banco de dados PostgreSQL instalado.

## Lista de pré-requisitos

* Java JDK 21 ou superior;
* Maven 3.9 ou superior;
* Git;
* PostgreSQL;
* IDE de sua preferência (IntelliJ IDEA, Eclipse ou VS Code);
* Conhecimentos básicos de Java, SQL e Spring Boot.

Verifique as versões instaladas:

```bash
java -version

mvn -version

git --version
```

---

## Etapas

### 1. Clonar o repositório

```bash
git clone git@github.com:eng-alejandromalis/controle-financeiro-api.git
```

### 2. Entrar na pasta do projeto

```bash
cd controle-financeiro-api
```

### 3. Criar o banco de dados

Exemplo:

```sql
CREATE DATABASE controle_financeiro;
```

---

### 4. Configurar o banco

Edite o arquivo:

```text
src/main/resources/application.properties
```

Exemplo:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/controle_financeiro
spring.datasource.username=postgres
spring.datasource.password=sua_senha

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

---

### 5. Compilar o projeto

```bash
mvn clean install
```

---

### 6. Executar a aplicação

```bash
mvn spring-boot:run
```

A aplicação ficará disponível em:

```text
http://localhost:8080
```

---

# Estrutura do projeto

```text
src
├── controller
├── service
├── repository
├── domain
├── dto
├── exception
├── config
└── resources
```

---

# Modelo de domínio

## Usuário

Representa o proprietário das informações financeiras.

Campos:

* id
* nome
* email

---

## Categoria

Responsável por organizar receitas e despesas.

Campos:

* id
* nome
* descricao

---

## Transação

Representa uma movimentação financeira.

Campos:

* id
* descricao
* valor
* tipo (RECEITA ou DESPESA)
* data
* categoria
* usuario

Relacionamentos:

* Uma categoria possui várias transações.
* Um usuário possui várias transações.

---

# Instruções de uso

A API disponibiliza endpoints REST para gerenciamento financeiro.

---

## Usuários

### Criar usuário

**POST**

```http
POST /api/users
Content-Type: application/json
```

Body:

```json
{
  "nome": "João Silva",
  "email": "joao@email.com"
}
```

Resposta:

```json
{
  "id": 1,
  "nome": "João Silva",
  "email": "joao@email.com"
}
```

---

### Listar usuários

```http
GET /api/users
```

Resposta:

```json
[
  {
    "id": 1,
    "nome": "João Silva",
    "email": "joao@email.com"
  }
]
```

---

### Buscar usuário

```http
GET /api/users/{id}
```

---

### Atualizar usuário

```http
PUT /api/users/{id}
```

---

### Excluir usuário

```http
DELETE /api/users/{id}
```

---

# Categorias

### Criar categoria

```http
POST /api/categories
```

Body:

```json
{
  "nome": "Alimentação",
  "descricao": "Despesas com alimentação"
}
```

Resposta:

```json
{
  "id": 1,
  "nome": "Alimentação",
  "descricao": "Despesas com alimentação"
}
```

---

### Listar categorias

```http
GET /api/categories
```

---

### Buscar categoria

```http
GET /api/categories/{id}
```

---

### Atualizar categoria

```http
PUT /api/categories/{id}
```

---

### Excluir categoria

```http
DELETE /api/categories/{id}
```

---

# Transações

### Criar transação

```http
POST /api/transactions
Content-Type: application/json
```

Body:

```json
{
  "descricao": "Salário",
  "valor": 5000.00,
  "tipo": "RECEITA",
  "data": "2026-08-20",
  "categoriaId": 1,
  "usuarioId": 1
}
```

Resposta:

```json
{
  "id": 1,
  "descricao": "Salário",
  "valor": 5000.00,
  "tipo": "RECEITA",
  "data": "2026-08-20",
  "categoria": "Salário",
  "usuario": "João Silva"
}
```

---

### Listar transações

```http
GET /api/transactions
```

Resposta:

```json
[
  {
    "id": 1,
    "descricao": "Salário",
    "valor": 5000.00,
    "tipo": "RECEITA"
  }
]
```

---

### Buscar transação

```http
GET /api/transactions/{id}
```

---

### Atualizar transação

```http
PUT /api/transactions/{id}
```

---

### Excluir transação

```http
DELETE /api/transactions/{id}
```

---

# Resumo dos endpoints

| Método | Endpoint                 | Descrição           |
| ------ | ------------------------ | ------------------- |
| POST   | `/api/users`             | Criar usuário       |
| GET    | `/api/users`             | Listar usuários     |
| GET    | `/api/users/{id}`        | Buscar usuário      |
| PUT    | `/api/users/{id}`        | Atualizar usuário   |
| DELETE | `/api/users/{id}`        | Remover usuário     |
| POST   | `/api/categories`        | Criar categoria     |
| GET    | `/api/categories`        | Listar categorias   |
| GET    | `/api/categories/{id}`   | Buscar categoria    |
| PUT    | `/api/categories/{id}`   | Atualizar categoria |
| DELETE | `/api/categories/{id}`   | Remover categoria   |
| POST   | `/api/transactions`      | Criar transação     |
| GET    | `/api/transactions`      | Listar transações   |
| GET    | `/api/transactions/{id}` | Buscar transação    |
| PUT    | `/api/transactions/{id}` | Atualizar transação |
| DELETE | `/api/transactions/{id}` | Remover transação   |

---

# Tecnologias utilizadas

* Java 21
* Spring Boot 3.x
* Spring Web
* Spring Data JPA
* Hibernate
* PostgreSQL
* Maven
* Git

---

# Funcionalidades implementadas

* Cadastro de usuários;
* Cadastro de categorias;
* Cadastro de receitas;
* Cadastro de despesas;
* Atualização de registros;
* Exclusão de registros;
* Consulta individual;
* Consulta geral;
* Relacionamento entre usuários, categorias e transações;
* Persistência em banco PostgreSQL.

---

# Próximas melhorias (Roadmap)

Para a versão **1.1.0** estão previstas as seguintes funcionalidades:

* Filtro por período;
* Filtro por categoria;
* Filtro por tipo de transação;
* Consulta por usuário;
* Cálculo de saldo;
* Resumo financeiro;
* Melhor organização dos retornos da API.

---

# Licença

Este projeto possui finalidade **educacional e não comercial**.

O código pode ser utilizado para:

* Estudos;
* Aprendizado de Spring Boot;
* Estudos sobre APIs REST;
* Persistência com JPA;
* Desenvolvimento pessoal.

Não é permitida sua utilização para fins comerciais sem autorização do autor.

---

# Contribuição

Contribuições são bem-vindas.

Fluxo recomendado:

1. Faça um Fork.
2. Crie uma branch.
3. Desenvolva sua funcionalidade.
4. Execute os testes.
5. Faça o commit.
6. Abra um Pull Request.

Exemplo:

```bash
git checkout -b feature/create-transaction

git add .

git commit -m "feat: adiciona cadastro de transações"

git push origin feature/create-transaction
```

---

# Gitflow

O projeto utiliza um fluxo baseado em Gitflow.

## main

Versões estáveis.

---

## develop

Integra funcionalidades da próxima versão.

---

## feature/*

Novas funcionalidades.

Exemplo:

```bash
git checkout develop

git checkout -b feature/dashboard
```

---

## bugfix/*

Correções durante o desenvolvimento.

```bash
git checkout -b bugfix/fix-transaction-update
```

---

## hotfix/*

Correções urgentes em produção.

```bash
git checkout main

git checkout -b hotfix/corrige-npe
```

---

## release/*

Preparação para publicação de uma nova versão.

```bash
git checkout develop

git checkout -b release/1.1.0
```

---

# Padrão de commits

O projeto adota **Conventional Commits**.

Exemplos:

```text
init: commit inicial do projeto
feat: adiciona CRUD de categorias
feat: implementa cadastro de transações
fix: corrige busca de usuário
refactor: reorganiza camada service
docs: atualiza README
test: adiciona testes do service
style: ajusta formatação do código
perf: melhora consulta de transações
build: atualiza versão do Maven
ci: adiciona pipeline do GitHub Actions
chore: atualiza dependências
```

---

# Pull Requests

Antes de abrir um Pull Request execute:

```bash
mvn clean test
```

Ao abrir o PR informe:

* O que foi alterado;
* O motivo da alteração;
* Como testar;
* Impactos na API;
* Mudanças no banco de dados (quando houver).

---

# Contribuentes

| Contribuente      | Participação                            |
| ----------------- | --------------------------------------- |
| **Nome do autor** | Desenvolvimento e manutenção do projeto |

Novos colaboradores poderão ser adicionados conforme contribuírem para a evolução da aplicação.

---

# Considerações finais

A versão **1.0.0** estabelece a base da API de Controle Financeiro Pessoal, implementando as operações fundamentais para gerenciamento de usuários, categorias e transações financeiras.

Nas próximas versões, o projeto evoluirá com recursos como autenticação JWT, filtros avançados, cálculo de saldo, paginação, validações, testes automatizados, cache com Redis, Docker, CI/CD e melhorias arquiteturais, consolidando-se como uma aplicação completa para estudos e demonstração de boas práticas no desenvolvimento de APIs REST com Spring Boot.

---

**Projeto desenvolvido para fins de aprendizado de Java, Spring Boot, Spring Data JPA, PostgreSQL e desenvolvimento de APIs REST.**
