# SafeNotes

API de anotações seguras com autenticação JWT e autorização por roles e scopes. Usuários podem criar, listar, atualizar e excluir suas notas, com acesso de escrita restrito ao proprietário. O controle de permissões é feito por escopos, com tokens emitidos e renovados de forma segura.

## Funcionalidades

- Autenticação com JWT (access token) + refresh token opaco
- Rotação de refresh tokens com detecção de reuso (token family)
- Versionamento de tokens para logout em todos os dispositivos
- CRUD de notas com verificação de propriedade (owner-only)
- Controle de acesso baseado em escopos OAuth2 (RBAC)

## Tecnologias

- Java 21
- Spring Boot 4.1.0
- Spring Security + OAuth2 Resource Server
- Spring Data JPA + Hibernate
- PostgreSQL 16
- JWT com chaves RSA (Nimbus JOSE)
- Docker / Docker Compose

## Pré-requisitos

- Java 21+
- Maven 3.8+
- Docker e Docker Compose

## Como executar

**1. Suba o banco de dados:**
```bash
cd docker
docker compose up -d
```

**2. Inicie a aplicação:**
```bash
./mvnw spring-boot:run
```

A API estará disponível em `http://localhost:8080`.

## Configuração

As configurações ficam em `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/safenotesdb
spring.datasource.username=safenotes
spring.datasource.password=safenotes

jwt.issuer=safenotes
jwt.expires.in=300          # access token: 5 minutos
jwt.refresh.expires.in=2592000  # refresh token: 30 dias
```

## Usuários de teste

A aplicação cria usuários automaticamente na inicialização:

| Usuário | Senha  | Role   | Escopos                              |
|---------|--------|--------|--------------------------------------|
| bruno   | senha  | USER   | note:read, note:write, profile:read  |
| joao    | senha  | USER   | note:read, note:write, profile:read  |
| ana     | senha  | VIEWER | profile:read                         |

## Endpoints da API

### Autenticação

| Método | Endpoint        | Autenticado | Descrição                         |
|--------|-----------------|-------------|-----------------------------------|
| POST   | `/auth/login`   | Não         | Login com usuário e senha         |
| POST   | `/auth/refresh` | Não         | Renovar access token              |
| POST   | `/auth/logout`  | Sim         | Logout do dispositivo atual       |
| POST   | `/auth/logout-all` | Sim      | Logout de todos os dispositivos   |

**Login — Request:**
```json
{
  "username": "bruno",
  "password": "senha"
}
```

**Login — Response:**
```json
{
  "accessToken": "eyJ...",
  "expiresIn": 300,
  "refreshToken": "abc123...",
  "refreshExpiresIn": 2592000,
  "scopes": ["note:read", "note:write", "profile:read"]
}
```

---

### Notas

| Método | Endpoint        | Escopo requerido | Descrição                     |
|--------|-----------------|------------------|-------------------------------|
| GET    | `/notes`        | `note:read`      | Listar notas do usuário       |
| POST   | `/notes`        | `note:write`     | Criar nova nota               |
| GET    | `/notes/{id}`   | `note:read`      | Ler nota (somente dono)       |
| PUT    | `/notes/{id}`   | `note:write`     | Atualizar nota (somente dono) |
| DELETE | `/notes/{id}`   | `note:write`     | Deletar nota (somente dono)   |

---

### Perfil

| Método | Endpoint | Escopo requerido | Descrição             |
|--------|----------|------------------|-----------------------|
| GET    | `/me`    | `profile:read`   | Dados do usuário atual |

## Autenticação nas requisições

Inclua o header `Authorization` com o access token:

```
Authorization: Bearer eyJ...
```

## Segurança

### Access Token (JWT)
- Formato: JWT assinado com RSA
- Validade: 5 minutos
- Claims: `sub`, `username`, `roles`, `scope`, `version`, `family_id`

### Refresh Token (Opaco)
- Armazenado como hash SHA-256 no banco
- Validade: 30 dias
- Rotação automática a cada uso
- Reuso detectado invalida toda a família de tokens

### Token Versioning
- Cada usuário possui um `tokenVersion`
- `POST /auth/logout-all` incrementa a versão, invalidando todos os access tokens existentes

## Estrutura do Projeto

```
src/main/java/tech/buildrun/safenotes/
├── config/         # SecurityConfig, JwtConfig, RBACSeed, filtros e autorização
├── controller/     # AuthController, NoteController, ProfileController + DTOs
├── entity/         # User, Note, Role, Scope, RefreshToken
├── repository/     # Repositórios Spring Data JPA
└── service/        # Serviços de negócio (Login, Token, Notas, etc.)
```

## Coleções de API

O diretório `collections/` contém arquivos de requisições prontos para uso com o **Bruno** (cliente de API):

- Login, Refresh, Logout, Logout All
- Create Note, List Notes, Read Note, Update Note, Delete Note
- Profile
