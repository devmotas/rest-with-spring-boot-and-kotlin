# REST API com Spring Boot e Kotlin

Projeto de estudo feito a partir do curso de Leandro Costa (Erudio) sobre APIs RESTful com Spring Boot e Kotlin.

## O que tem aqui

- API REST em **Kotlin** com **Spring Boot** para pessoas e livros, com versionamento de DTOs (v1 e v2)
- Autenticação com **Spring Security** e **JWT**
- Respostas em JSON e XML, configuração de CORS e paginação
- Upload e download de arquivos
- Documentação com **OpenAPI/Swagger**
- Migrações de banco com **Flyway**
- **Dockerfile** e pipeline de CI com **GitHub Actions**
- Coleção do Postman em `Collections/`

## Testes

Testes de integração dos controllers (JSON e XML), de CORS, de autenticação e do Swagger.

```bash
cd rest-with-spring-boot-and-kotlin
./mvnw test
```
