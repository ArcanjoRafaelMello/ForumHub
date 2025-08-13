# ForumHub API

API REST construída com Spring Boot, JWT e PostgreSQL para gerenciamento de tópicos de fórum.

## Tecnologias
- Java 17
- Spring Boot 3
- Spring Data JPA
- Spring Security + JWT
- PostgreSQL

## Como executar

```bash
# Clonar repositório
git clone <repo-url>

# Acessar pasta
cd forumhub

# Configurar application.properties
spring.datasource.url=jdbc:postgresql://localhost:5432/forumhub
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha

# Executar
./mvnw spring-boot:run
```

## Endpoints
- POST /auth/login
- GET /topicos
- POST /topicos
- PUT /topicos/{id}
- DELETE /topicos/{id}
