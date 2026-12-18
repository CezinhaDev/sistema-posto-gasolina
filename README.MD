# Sistema de Posto de Gasolina

API REST em Java com Spring Boot para gerenciamento de um posto de gasolina: listagem de combustíveis, registro de venda de combustível com cálculo do valor total e cadastro/consulta de usuários.

Projeto criado para praticar lógica de negócio, JPA/Hibernate, persistência de dados e boas práticas com Spring Boot, em camadas (Controller, Service, Repository, Entity/DTO).

## Tecnologias

- Java 21
- Spring Boot 3.5.6
- Spring Web
- Spring Data JPA / Hibernate
- Spring Security
- PostgreSQL (driver JDBC)
- Maven (com Maven Wrapper)

## Pré-requisitos

- JDK 21
- PostgreSQL em execução, com um banco criado para a aplicação (o `application.properties` atual aponta para `gasolina` em `localhost:5432`)

## Configuração

Ajuste `src/main/resources/application.properties` com as suas credenciais locais (não versione senhas reais):

```properties
spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/gasolina}
spring.datasource.username=${DB_USERNAME:postgres}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

## Como rodar

```bash
git clone https://github.com/CezinhaDev/sistema-posto-gasolina.git
cd sistema-posto-gasolina
./mvnw spring-boot:run
```

A API sobe, por padrão, em `http://localhost:8080`.

> **Autenticação:** o Spring Security está configurado para exigir autenticação em **todos** os endpoints, com login via formulário (`formLogin`). Sem um usuário configurado, as requisições serão redirecionadas para a tela de login.

## Endpoints

### Combustíveis

| Método | Endpoint | Descrição |
| --- | --- | --- |
| GET | `/api/combustiveis` | Lista os combustíveis (`id`, `name`, `priceForLiter`, `quantityInLiters`) |
| POST | `/api/combustiveis/vender?id={id}&litros={litros}` | Registra a venda e retorna `fuelName`, `litersSold`, `totalValue` e `saleDate` |

Exemplo:

```bash
curl -X POST "http://localhost:8080/api/combustiveis/vender?id=1&litros=20"
```

### Usuários

| Método | Endpoint | Descrição |
| --- | --- | --- |
| GET | `/api/usuarios` | Lista os usuários |
| GET | `/api/usuarios/{name}` | Busca um usuário pelo nome |
| POST | `/api/usuarios` | Cadastra um usuário (`name`, `password`, `type` — ex.: `ADMIN` ou `FUNCIONARIO`) |

## Autor

César Henrique — [GitHub](https://github.com/CezinhaDev)
