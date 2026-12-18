# xuitter

API REST em Java e Spring Boot de usuários e pius (posts curtos), no estilo de uma rede social minimalista. Projeto de estudo com DTOs e MySQL.

## Stack

- Java 24 (`java.version` do `pom.xml`)
- Spring Boot 3.5.4 (Web, Data JPA, Validation)
- MySQL; o `pom.xml` também inclui o Flyway, mas o repositório não traz migrações
- Lombok
- Maven (wrapper incluído)

## Estrutura

O projeto Maven fica em `xuitter-api/`. Pacote base: `br.com.xuitter.xuitter_api`.

- `controllers`: `UserController`, `PiuController`
- `dtos`: `UserDTO` (`id`, `username`), `PiuDTO` (`id`, `content`, `userId`)
- `entities`: `User`, `Piu` (com `createdAt`)
- `repositories`: repositórios JPA
- `Swagger/openapi.yaml`: especificação OpenAPI escrita à mão, na raiz do repositório

## Como rodar

Requisitos: JDK 24 e um MySQL local.

1. Crie o banco:

   ```sql
   CREATE DATABASE xuitter_db;
   ```

2. A senha do MySQL vem da variável de ambiente `DB_PASSWORD` (obrigatória, sem valor padrão). O usuário é `root` e a URL é `jdbc:mysql://localhost:3306/xuitter_db`; se o seu MySQL for diferente, ajuste `spring.datasource.username` e `spring.datasource.url` em `xuitter-api/src/main/resources/application.properties`. O Hibernate cria as tabelas (`ddl-auto=update`).
3. Suba a API:

   ```bash
   cd xuitter-api
   export DB_PASSWORD=...        # Windows (PowerShell): $env:DB_PASSWORD = "..."
   ./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
   ```

A API responde em `http://localhost:8080`.

## Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/users` | Cadastra um usuário |
| `GET` | `/users` | Lista os usuários |
| `GET` | `/users/{id}` | Busca um usuário |
| `DELETE` | `/users/{id}` | Remove um usuário |
| `POST` | `/pius` | Publica um piu (`content` e `userId`) |
| `GET` | `/pius` | Lista os pius |
| `GET` | `/pius/{id}` | Busca um piu |
| `DELETE` | `/pius/{id}` | Remove um piu |

## Limitações

Não há tratamento de erro personalizado: id inexistente em `GET /users/{id}` ou `GET /pius/{id}` devolve corpo vazio, e `POST /pius` com `userId` desconhecido falha com erro 500. Também não há testes além do teste de contexto.
