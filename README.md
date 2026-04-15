# Desafio: CRUD de Clientes - API REST

Projeto desenvolvido como parte do curso da DevSuperior (Prof. Nélio Alves), com foco em API REST, camadas, CRUD, exceções e validações utilizando Spring Boot e JPA.

## 🚀 Tecnologias
- Java 17+
- Spring Boot
- Spring Data JPA
- Hibernate
- H2 Database
- Maven
- Postman (para testes)

## 📚 Descrição do projeto

Esta API REST realiza o gerenciamento de clientes por meio de um **CRUD completo**, utilizando web services REST para operações de criação, leitura, atualização e remoção de dados.

## 🧠 Conceitos aplicados
- Arquitetura em camadas (Controller, Service, Repository)
- API REST
- CRUD completo
- Validação de dados com Bean Validation
- Tratamento de exceções
- Paginação de dados
- DTO (Data Transfer Object)

## 🧩 Funcionalidades modeladas
- Busca paginada de clientes
- Busca por ID
- Inserção de novos clientes
- Atualização de clientes
- Deleção de clientes

## 🗂️ Modelo de dados

A entidade `Client` possui os seguintes atributos:

- `id` (Long)
- `name` (String)
- `cpf` (String)
- `income` (Double)
- `birthDate` (LocalDate)
- `children` (Integer)

## 🌱 Seeding da base de dados

O banco de dados é automaticamente populado com dados iniciais através do arquivo:

- import.sql

Isso garante que, ao iniciar a aplicação, os dados já estejam disponíveis para teste.

## ⚠️ Tratamento de erros
A API implementa tratamento global de exceções, retornando respostas padronizadas:

- 404 - Recurso não encontrado: quando o ID informado não existe.

- 422 - Erro de validação:

  - Regras aplicadas: Nome não pode ser vazio e Data de nascimento não pode ser futura. As mensagens de erro são retornadas por campo inválido.

## 🧪 Testes

Os testes podem ser realizados utilizando o Postman ou qualquer ferramenta de requisições HTTP.


## ⚙️ Como executar o projeto
### 📌 Pré-requisitos
- Java 17 ou superior

## ▶️ Rodando a aplicação

- Clonar repositório
git clone https://github.com/alinasobral/crud-clientes-api.git
- Acessar a pasta do projeto crud-clientes-api
-  No terminal, execute:
```bash
./mvnw spring-boot:run
```

## 🗄️ Acessando o banco H2

Após iniciar o projeto, acesse:

👉 http://localhost:8080/h2-console

🔑 Dados de conexão:
- JDBC URL: jdbc:h2:mem:testdb
- User: sa
- Password: (vazio)

## 📄 Licença

Este projeto está sob a licença MIT.

## 👩🏻‍💻 Autor

Alina Sobral