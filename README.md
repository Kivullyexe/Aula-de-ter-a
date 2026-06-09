# 🔬 SistemasLaboratorios — Back-End API

API RESTful desenvolvida em **ASP.NET Core 8** para gerenciamento de laboratórios, equipamentos, reservas e manutenções de uma instituição de ensino. Utiliza **PostgreSQL** (Neon) como banco de dados, **Entity Framework Core** como ORM e autenticação via **JWT Bearer Token**.

---

## 📋 Sumário

- [Visão Geral](#visão-geral)
- [Tecnologias](#tecnologias)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Banco de Dados e Entidades](#banco-de-dados-e-entidades)
- [Autenticação JWT](#autenticação-jwt)
- [Perfis de Acesso (Roles)](#perfis-de-acesso-roles)
- [Endpoints e como usar no Swagger](#endpoints-e-como-usar-no-swagger)
- [Como Executar o Projeto](#como-executar-o-projeto)
- [Exemplos de JSON para cada entidade](#exemplos-de-json-para-cada-entidade)

---

## Visão Geral

O sistema permite que uma instituição gerencie:

- **Laboratórios** — cadastro e listagem de salas/laboratórios disponíveis.
- **Equipamentos** — itens vinculados a um laboratório (computadores, projetores, etc.).
- **Reservas** — agendamento de laboratórios por período (Diurno, Tarde, Noturno ou Dia Todo), com regra de negócio que impede conflito de horário.
- **Manutenções** — registro de manutenções realizadas em equipamentos.
- **Usuários** — cadastro de pessoas com perfis de acesso distintos.

---

## Tecnologias

| Tecnologia | Versão |
|---|---|
| .NET / ASP.NET Core | 8.0 |
| Entity Framework Core | 8.x |
| Npgsql (PostgreSQL) | 8.x |
| PostgreSQL (Neon Cloud) | — |
| JWT Bearer (Microsoft.AspNetCore.Authentication.JwtBearer) | — |
| Swashbuckle (Swagger) | — |

---

## Estrutura do Projeto

```
SistemasLaboratorios/
├── Configurations/
│   └── JWTSettings.cs          # Classe de mapeamento das configs JWT
├── Controllers/
│   ├── AuthControllers.cs      # Login e geração de token
│   ├── EquipamentoControllers.cs
│   ├── LaboratorioControllers.cs
│   ├── ManutencaoControllers.cs
│   ├── ReservaControllers.cs
│   └── UsuarioControllers.cs
├── Data/
│   └── AppDbContext.cs         # DbContext do EF Core
├── DTOs/
│   └── LoginRequest.cs         # DTO para receber email e senha no login
├── Entities/
│   ├── Usuario.cs
│   ├── Laboratorio.cs
│   ├── Equipamento.cs
│   ├── Reserva.cs
│   ├── Manutencao.cs (Manuntencao.cs)
│   └── PeriodoReserva.cs       # Enum com os períodos possíveis
├── Migrations/                 # Histórico de migrations do EF Core
├── Services/
│   ├── TokenService.cs         # Geração do JWT
│   ├── UsuarioService.cs
│   ├── LaboratorioService.cs
│   ├── EquipamentoService.cs
│   ├── ReservaService.cs
│   └── ManutencaoService.cs (ManuntencaoService.cs)
├── appsettings.json            # Conexão com banco e config JWT
└── Program.cs                  # Configuração da aplicação
```

---

## Banco de Dados e Entidades

O banco é PostgreSQL hospedado no **Neon**. O EF Core gerencia o schema via Migrations.

### Diagrama de Relacionamentos

```
Usuario (1) ──────────── (N) Reserva
                                │
Laboratorio (1) ────────── (N) Reserva
Laboratorio (1) ────────── (N) Equipamento
Equipamento (1) ─────────── (N) Manutencao
```

### Tabelas

#### `Usuarios`
| Campo | Tipo | Descrição |
|---|---|---|
| Id | int (PK) | Identificador único |
| Nome | string | Nome completo do usuário |
| Email | string | E-mail usado para login |
| Senha | string | Senha em texto simples* |
| Perfil | string | `Administrador`, `Professor` ou `Aluno` |

> ⚠️ *As senhas estão armazenadas em texto simples. Em produção, recomenda-se usar hash (BCrypt, PBKDF2, etc.).*

#### `Laboratorios`
| Campo | Tipo | Descrição |
|---|---|---|
| Id | int (PK) | Identificador único |
| Nome | string | Nome do laboratório |
| QuantidadeComputadores | int | Quantidade de computadores disponíveis |

#### `Equipamentos`
| Campo | Tipo | Descrição |
|---|---|---|
| Id | int (PK) | Identificador único |
| Nome | string | Nome do equipamento |
| Tipo | string | Ex.: Computador, Projetor, Impressora |
| Disponivel | bool | Se está disponível para uso |
| LaboratorioId | int (FK) | Laboratório ao qual pertence |

#### `Reservas`
| Campo | Tipo | Descrição |
|---|---|---|
| Id | int (PK) | Identificador único |
| DataReserva | DateOnly | Data da reserva (formato: `YYYY-MM-DD`) |
| Periodo | enum int | `0`=Diurno, `1`=Tarde, `2`=Noturno, `3`=DiaTodo |
| LaboratorioId | int (FK) | Laboratório reservado |
| UsuarioId | int (FK) | Usuário que fez a reserva |

> ✅ **Regra de negócio:** Não é possível criar duas reservas para o mesmo laboratório na mesma data e período. O sistema retorna `400 Bad Request` com a mensagem `"Já existe uma reserva para este laboratório nesta data e período."`.

#### `Manutencoes`
| Campo | Tipo | Descrição |
|---|---|---|
| Id | int (PK) | Identificador único |
| Descricao | string | Descrição do que foi feito |
| DataManutencao | DateOnly | Data em que ocorreu (formato: `YYYY-MM-DD`) |
| EquipamentoId | int (FK) | Equipamento que recebeu a manutenção |

---

## Autenticação JWT

### Como funciona

O sistema usa **JWT (JSON Web Token)** com o esquema `Bearer`. O fluxo é:

```
1. Cliente envia POST /api/auth/login com email e senha
         ↓
2. UsuarioService verifica as credenciais no banco
         ↓
3. Se válido, TokenService gera um JWT assinado com HMAC-SHA256
         ↓
4. Token é retornado ao cliente
         ↓
5. Cliente inclui o token no header de todas as requisições:
   Authorization: Bearer <token>
         ↓
6. ASP.NET Core valida o token automaticamente em cada requisição
```

### Conteúdo do Token (Claims)

O token JWT contém as seguintes informações embutidas (claims):

| Claim | Valor |
|---|---|
| `unique_name` | Nome do usuário |
| `email` | E-mail do usuário |
| `role` | Perfil (`Administrador`, `Professor` ou `Aluno`) |
| `UsuarioId` | ID do usuário no banco |
| `nbf` / `exp` / `iat` | Datas de validade (expiração em 8 horas) |
| `iss` | `SistemasLaboratorios` |
| `aud` | `SistemasLaboratoriosUsers` |

### Configurações JWT (`appsettings.json`)

```json
"JwtSettings": {
  "Key": "MinhaChaveSuperSecretaSistemaLaboratorios2026",
  "Issuer": "SistemasLaboratorios",
  "Audience": "SistemasLaboratoriosUsers",
  "ExpirationHours": 8
}
```

### Validações aplicadas no token

O middleware JWT valida:
- ✅ **Issuer** — quem emitiu o token
- ✅ **Audience** — para quem o token foi emitido
- ✅ **Lifetime** — se o token não está expirado
- ✅ **IssuerSigningKey** — se a assinatura é válida com a chave secreta

### Como usar o token no Swagger

1. Faça `POST /api/auth/login` e copie o valor do campo `token` da resposta.
2. Clique no botão **Authorize** (cadeado 🔒) no topo do Swagger.
3. No campo que aparecer, cole **somente o token** (sem a palavra `Bearer`).
4. Clique em **Authorize** e depois **Close**.
5. A partir daí, todas as requisições serão enviadas com o token automaticamente.

---

## Perfis de Acesso (Roles)

| Ação | Administrador | Professor | Aluno |
|---|:---:|:---:|:---:|
| **Usuário** — Listar / Buscar | ✅ | ❌ | ❌ |
| **Usuário** — Criar / Editar / Excluir | ✅ | ❌ | ❌ |
| **Laboratório** — Listar / Buscar | ✅ | ✅ | ✅ |
| **Laboratório** — Criar / Editar / Excluir | ✅ | ❌ | ❌ |
| **Equipamento** — Listar / Buscar | ✅ | ✅ | ✅ |
| **Equipamento** — Criar / Editar | ✅ | ✅ | ❌ |
| **Equipamento** — Excluir | ✅ | ❌ | ❌ |
| **Reserva** — Listar / Buscar / Criar | ✅ | ✅ | ✅ |
| **Reserva** — Editar / Excluir | ✅ | ✅ | ❌ |
| **Manutenção** — Listar / Buscar | ✅ | ✅ | ✅ |
| **Manutenção** — Criar / Editar | ✅ | ✅ | ❌ |
| **Manutenção** — Excluir | ✅ | ❌ | ❌ |

---

## Endpoints e como usar no Swagger

### 🔐 Auth

| Método | Rota | Descrição | Autenticação |
|---|---|---|---|
| POST | `/api/auth/login` | Realiza login e retorna o JWT | ❌ Pública |

### 👤 Usuário

| Método | Rota | Descrição | Role mínima |
|---|---|---|---|
| GET | `/api/Usuario` | Lista todos os usuários | Administrador |
| GET | `/api/Usuario/{id}` | Busca usuário por ID | Administrador |
| POST | `/api/Usuario` | Cria novo usuário | Administrador |
| PUT | `/api/Usuario/{id}` | Atualiza usuário | Administrador |
| DELETE | `/api/Usuario/{id}` | Remove usuário | Administrador |

### 🏫 Laboratório

| Método | Rota | Descrição | Role mínima |
|---|---|---|---|
| GET | `/api/Laboratorio` | Lista todos os laboratórios | Aluno |
| GET | `/api/Laboratorio/{id}` | Busca laboratório por ID | Aluno |
| POST | `/api/Laboratorio` | Cria novo laboratório | Administrador |
| PUT | `/api/Laboratorio/{id}` | Atualiza laboratório | Administrador |
| DELETE | `/api/Laboratorio/{id}` | Remove laboratório | Administrador |

### 🖥️ Equipamento

| Método | Rota | Descrição | Role mínima |
|---|---|---|---|
| GET | `/api/Equipamento` | Lista todos os equipamentos | Aluno |
| GET | `/api/Equipamento/{id}` | Busca equipamento por ID | Aluno |
| POST | `/api/Equipamento` | Cria novo equipamento | Professor |
| PUT | `/api/Equipamento/{id}` | Atualiza equipamento | Professor |
| DELETE | `/api/Equipamento/{id}` | Remove equipamento | Administrador |

### 📅 Reserva

| Método | Rota | Descrição | Role mínima |
|---|---|---|---|
| GET | `/api/Reserva` | Lista todas as reservas | Aluno |
| GET | `/api/Reserva/{id}` | Busca reserva por ID | Aluno |
| POST | `/api/Reserva` | Cria nova reserva | Aluno |
| PUT | `/api/Reserva/{id}` | Atualiza reserva | Professor |
| DELETE | `/api/Reserva/{id}` | Remove reserva | Professor |

### 🔧 Manutenção

| Método | Rota | Descrição | Role mínima |
|---|---|---|---|
| GET | `/api/Manutencao` | Lista todas as manutenções | Aluno |
| GET | `/api/Manutencao/{id}` | Busca manutenção por ID | Aluno |
| POST | `/api/Manutencao` | Registra nova manutenção | Professor |
| PUT | `/api/Manutencao/{id}` | Atualiza manutenção | Professor |
| DELETE | `/api/Manutencao/{id}` | Remove manutenção | Administrador |

---

## Exemplos de JSON para cada entidade

> ⚠️ **Ordem recomendada de cadastro:** Usuário → Laboratório → Equipamento → Reserva → Manutenção.  
> Entidades com chave estrangeira (FK) precisam que o registro referenciado já exista no banco.

### 1. Login
```json
POST /api/auth/login
{
  "email": "admin@email.com",
  "senha": "senha123"
}
```
**Resposta:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 2. Criar Usuário
```json
POST /api/Usuario
{
  "nome": "João Silva",
  "email": "joao@email.com",
  "senha": "senha123",
  "perfil": "Administrador"
}
```
> `perfil` aceita: `"Administrador"`, `"Professor"` ou `"Aluno"`

### 3. Criar Laboratório
```json
POST /api/Laboratorio
{
  "nome": "Laboratório de Informática 1",
  "quantidadeComputadores": 30
}
```

### 4. Criar Equipamento
```json
POST /api/Equipamento
{
  "nome": "Computador Dell OptiPlex",
  "tipo": "Computador",
  "disponivel": true,
  "laboratorioId": 1
}
```
> `laboratorioId` deve ser o ID de um laboratório já cadastrado.

### 5. Criar Reserva
```json
POST /api/Reserva
{
  "dataReserva": "2026-06-15",
  "periodo": 0,
  "laboratorioId": 1,
  "usuarioId": 1
}
```
> **Períodos:**
> - `0` = Diurno
> - `1` = Tarde
> - `2` = Noturno
> - `3` = DiaTodo

### 6. Criar Manutenção
```json
POST /api/Manutencao
{
  "descricao": "Troca de memória RAM de 8GB para 16GB",
  "dataManutencao": "2026-06-10",
  "equipamentoId": 1
}
```
> `equipamentoId` deve ser o ID de um equipamento já cadastrado.

---

## Como Executar o Projeto

### Pré-requisitos

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Acesso a um banco PostgreSQL (ou use a string de conexão Neon já configurada)

### Passos

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/SistemasLaboratorios.git
cd SistemasLaboratorios/SistemasLaboratorios

# 2. Restaure as dependências
dotnet restore

# 3. Configure a string de conexão em appsettings.json
# (já está configurada para o banco Neon por padrão)

# 4. Aplique as migrations para criar as tabelas no banco
dotnet ef database update

# 5. Execute o projeto
dotnet run
```

A API ficará disponível em `https://localhost:5136` e o Swagger em `https://localhost:5136/swagger`.

### Conexão com o banco

A string de conexão está em `appsettings.json`:
```json
"ConnectionStrings": {
  "DefaultConnection": "Host=...neon.tech;Port=5432;Database=neondb;Username=...;Password=...;SSL Mode=Require;Trust Server Certificate=true"
}
```
Para usar um banco local, substitua os valores conforme seu ambiente PostgreSQL.

---

## ⚠️ Observações de Segurança

- As senhas dos usuários estão salvas em **texto puro** — recomenda-se implementar hash com BCrypt ou similar antes de ir para produção.
- A chave JWT (`JwtSettings:Key`) está exposta no `appsettings.json` — em produção, use variáveis de ambiente ou Azure Key Vault.
- As credenciais do banco também estão expostas no `appsettings.json` — o mesmo cuidado se aplica.

---

## 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos.
