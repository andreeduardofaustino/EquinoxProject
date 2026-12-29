# Equinox Project — Documentação de Arquitetura e Funcionamento

Este documento descreve a arquitetura da solução Equinox (.NET 9) e como ela funciona de ponta a ponta: da requisição HTTP até a persistência, passando pelo barramento de comandos, pelos eventos de domínio e pelo event store.

---

## 1. Visão geral

O Equinox é um projeto de referência em .NET que implementa, em um cenário simples de **cadastro de clientes (Customer)**, os padrões mais usados em aplicações corporativas:

- **DDD** (Domain-Driven Design): camadas separadas e modelo de domínio rico.
- **CQRS** (comandos e consultas separados).
- **Event Sourcing** (cada mudança gera um evento persistido em uma tabela própria).
- **Domain Events** e **Domain Notifications**.
- **Unit of Work** e **Repository**.
- **ASP.NET Identity** com autenticação por **JWT** (API) e por cookie (UI web).

Existem duas aplicações de entrada que compartilham o mesmo núcleo:

| Aplicação | Projeto | Tipo | Autenticação | Porta/uso |
|---|---|---|---|---|
| API REST | `Equinox.Services.Api` | ASP.NET Core Web API | JWT Bearer | Swagger, consumo por clientes externos |
| Web MVC | `Equinox.UI.Web` | ASP.NET Core MVC + Razor Pages | Cookie (Identity UI) + login social | Interface com usuário |

---

## 2. Estrutura da solução

```
Equinox.sln
├── src/
│   ├── Equinox.Domain.Core/              Abstrações base de eventos (Event, StoredEvent, IEventStore)
│   ├── Equinox.Domain/                   Núcleo de negócio: Customer, comandos, validações, eventos, interfaces
│   ├── Equinox.Application/              Serviços de aplicação (CustomerAppService), ViewModels, normalizadores
│   ├── Equinox.Infra.Data/               EF Core: contextos, mapeamentos, repositórios, event store SQL
│   ├── Equinox.Infra.CrossCutting.Bus/   InMemoryBus (implementação de IMediatorHandler)
│   ├── Equinox.Infra.CrossCutting.Identity/ Identity, JWT, usuário logado, autorização por claims
│   ├── Equinox.Infra.CrossCutting.IoC/   Registro de dependências do núcleo (NativeInjectorBootStrapper)
│   ├── Equinox.Services.Api/             API REST (controllers, Swagger, JWT)
│   └── Equinox.UI.Web/                   Aplicação MVC (controllers, views, seed de dados)
├── tests/
│   └── Equinox.Tests.Architecture/       Testes de arquitetura (NetArchTest) e de API/Web
├── sql/GenerateDataBase.sql              Script SQL de criação do banco
└── docs/                                 Documentação (este arquivo)
```

### 2.1 Dependências entre projetos

```
            ┌──────────────────────┐        ┌──────────────────────┐
            │ Services.Api (JWT)   │        │ UI.Web (MVC/Cookie)  │
            └──────────┬───────────┘        └──────────┬───────────┘
                       │                               │
                       ▼                               ▼
            ┌─────────────────────────────────────────────────────┐
            │  Infra.CrossCutting.IoC  (composição / DI)          │
            └──┬──────────────┬──────────────┬──────────────┬─────┘
               ▼              ▼              ▼              ▼
     Application     Infra.Data      Infra.CrossCutting   Infra.CrossCutting
     (serviços)      (EF / SQL)      .Bus (mediator)      .Identity
         │               │               │
         ▼               ▼               ▼
        Domain  ◄────────┴───────────────┘
           │
           ▼
      Domain.Core (Event, StoredEvent, IEventStore)
```

**Regra central:** o domínio (`Equinox.Domain`) e o núcleo de eventos (`Equinox.Domain.Core`) **não dependem de nenhum outro projeto da solução**. Isso é verificado automaticamente pelos testes de arquitetura (`DomainTests.cs`), que usam NetArchTest.Rules.

---

## 3. Camadas em detalhe

### 3.1 Domain.Core — base de eventos

- `Event`: classe base de todo evento (herda de `Message` do NetDevPack).
- `StoredEvent` (`src/Equinox.Domain.Core/Events/StoredEvent.cs`): o registro persistido de um evento. Guarda `AggregateId`, `MessageType` (nome do tipo do evento), `Data` (JSON do evento), `User` (quem causou) e `Timestamp`.
- `IEventStore`: contrato com `Save<T>(T theEvent)`.

### 3.2 Domain — núcleo de negócio

**Modelo** (`Models/Customer.cs`):
- `Customer : Entity, IAggregateRoot` com `Name`, `Email`, `BirthDate`. Setters são `private`: o estado só muda pelo construtor ou pelo EF.

**Comandos** (`Commands/`):
- `CustomerCommand` (base) e três comandos concretos:
  - `RegisterNewCustomerCommand(name, email, birthDate)`
  - `UpdateCustomerCommand(id, name, email, birthDate)`
  - `RemoveCustomerCommand(id)`
- Cada comando valida a si mesmo com `IsValid()`, usando uma classe de validação FluentValidation (`Commands/Validations/`).

**Regras de validação** (`CustomerValidation<T>`):
- `Name`: obrigatório, entre 2 e 150 caracteres.
- `Email`: obrigatório e em formato de e-mail válido.
- `BirthDate`: obrigatório e o cliente deve ter **18 anos ou mais**.
- `Id`: diferente de `Guid.Empty` (aplicado em atualização e remoção).

**Command Handler** (`Commands/CustomerCommandHandler.cs`) — implementa `IRequestHandler` para os três comandos:

| Comando | Passos |
|---|---|
| Register | valida → verifica se o e-mail já existe → cria `Customer` com novo `Guid` → adiciona `CustomerRegisteredEvent` → `Add` no repositório → `Commit` |
| Update | valida → verifica se o e-mail pertence a *outro* cliente → adiciona `CustomerUpdatedEvent` → `Update` → `Commit` |
| Remove | valida → busca por Id (erro se não existir) → adiciona `CustomerRemovedEvent` → `Remove` → `Commit` |

Erros de negócio são acumulados via `AddError(...)` e devolvidos como `ValidationResult`, sem lançar exceções.

**Eventos de domínio** (`Events/`):
- `CustomerRegisteredEvent`, `CustomerUpdatedEvent`, `CustomerRemovedEvent`.
- `CustomerEventHandler` implementa `INotificationHandler` para os três. **Atualmente os handlers são stubs** (apenas comentários "enviar e-mail de boas-vindas / atualização / despedida"): são o ponto natural para integrar envio de e-mail ou outros efeitos colaterais.

**Interfaces** (`Interfaces/ICustomerRepository.cs`): contrato de repositório, com `IUnitOfWork` exposto via `UnitOfWork`.

### 3.3 Application — casos de uso

- `ICustomerAppService` / `CustomerAppService`: fachada usada pelos controllers. **Não contém regra de negócio**; apenas:
  - Consultas (`GetAll`, `GetById`) lêem direto do repositório e convertem para `CustomerViewModel`.
  - Comandos (`Register`, `Update`, `Remove`) convertem o ViewModel em comando e enviam pelo mediator (`_mediator.SendCommand`).
  - `GetAllHistory(id)` lê o event store e monta o histórico.
- `ViewModels/CustomerViewModel`: DTO de entrada/saída (com atributos de validação de dados para a UI).
- `Extensions/CustomerExtensions`: mapeamento manual `Customer ⇄ CustomerViewModel` e `ViewModel → Command` (o projeto substitui o AutoMapper por extensões simples).
- `EventSourcedNormalizers/CustomerHistory` e `CustomerHistoryData`: transformam os `StoredEvent` em uma linha do tempo legível (ação, quem fez, data, e apenas os campos que mudaram em relação ao registro anterior).

### 3.4 Infra.Data — persistência

**Dois contextos EF Core**, deliberadamente separados:

| Contexto | Conteúdo | Observações |
|---|---|---|
| `EquinoxContext` | Tabela `Customers` | Implementa `IUnitOfWork`. Strings viram `varchar(100)`. `QueryTrackingBehavior.NoTracking` por padrão. |
| `EventStoreSqlContext` | Tabela `StoredEvent` | Armazena o histórico de eventos (Event Sourcing). |

**Repositório** (`Repository/CustomerRepository.cs`): implementa `ICustomerRepository` sobre `EquinoxContext`. `GetByEmail` usa `AsNoTracking`.

**Event Store** (`Repository/EventSourcing/EventStoreSqlRepository.cs` e `EventSourcing/SqlEventStore.cs`):
- `SqlEventStore.Save(evento)`: serializa o evento em JSON (Newtonsoft), cria um `StoredEvent` com o usuário atual (`IAspNetUser.Name` ou e-mail) e grava.
- `EventStoreSqlRepository.Store` faz `Add` + `SaveChanges` imediatamente.
- `EventStoreSqlRepository.All(aggregateId)` retorna todo o histórico de um cliente.

**Mapeamentos** (`Mappings/CustomerMap.cs`, `StoredEventMap.cs`): configuração fluente do EF.

**Migrações**: existem migrações separadas para o contexto principal e para o event store, nas duas variantes (SQLite e SQL Server).

### 3.5 Infra.CrossCutting.Bus — mediator

`InMemoryBus` implementa `IMediatorHandler` (abstração do NetDevPack):

- `SendCommand(cmd)`: envia o comando ao mediator, que chama o handler correspondente e devolve o `ValidationResult`.
- `PublishEvent(evt)`: **se o evento não for uma `DomainNotification`, grava no event store** e, em seguida, publica para os handlers de notificação.

O mediator é o `NetDevPack.SimpleMediator` (substitui o MediatR).

### 3.6 Infra.CrossCutting.Identity — identidade e segurança

- `EquinoxIdentityContext`: contexto EF do ASP.NET Identity (usuários, papéis, claims).
- `AspNetUser` / `IAspNetUser`: expõe o usuário atual (nome, e-mail, id, claims) a partir do `HttpContext`. É usado pelo event store para registrar *quem* fez cada alteração.
- `JwtBuilder`: monta o token JWT (HMAC-SHA256) com `sub`, `email`, `jti`, `iat`, `nbf`, claims do usuário e papéis (`role`). Validade em horas, definida em `AppJwtSettings`.
- `CustomAuthorizeAttribute` + `CustomAuthorizationValidation`: autorização por **claim customizada**. Ex.: `[CustomAuthorize("Customers", "Write")]` exige que o usuário tenha uma claim `Customers` cujo valor (lista separada por vírgula) contenha `Write`.

### 3.7 Infra.CrossCutting.IoC — composição

`NativeInjectorBootStrapper.RegisterServices` é o **único lugar** que conecta interfaces a implementações. Todos os serviços são `Scoped` (um conjunto por requisição). Resumo:

- `IMediator` → `Mediator`; `IMediatorHandler` → `InMemoryBus`
- `ICustomerAppService` → `CustomerAppService`
- Handlers de comando e de evento de domínio
- `ICustomerRepository` → `CustomerRepository`
- `IEventStoreRepository` → `EventStoreSqlRepository`; `IEventStore` → `SqlEventStore`

---

## 4. Aplicação de API — `Equinox.Services.Api`

**Inicialização** (`Program.cs`), em ordem:
1. `AddApiConfiguration` — controllers e leitura de `appsettings`.
2. `AddDatabaseConfiguration` — `EquinoxContext` e `EventStoreSqlContext` em SQL Server (`DefaultConnection`).
3. `AddApiIdentityConfiguration` — Identity com endpoints de API, **JWT Bearer** (`AppSettings` com `SecretKey`, `Issuer`, `Audience`, `Expiration`), suporte a `IAspNetUser`.
4. `AddSwaggerConfiguration` — Swagger com botão de autenticação JWT.
5. `AddDependencyInjectionConfiguration` — chama o IoC.

Pipeline: HTTPS → CORS (aberto para qualquer origem) → Authentication → Authorization → controllers → endpoints `MapIdentityApi` (registro/login de Identity).

**Endpoints** (`CustomerController`, rota base por método):

| Método | Rota | Acesso | Ação |
|---|---|---|---|
| GET | `/customer` | Anônimo | Lista clientes |
| GET | `/customer/{id}` | Anônimo | Detalhe |
| POST | `/customer` | `Customers:Write` | Cadastra |
| PUT | `/customer` | `Customers:Write` | Atualiza |
| DELETE | `/customer?id=` | `Customers:Remove` | Remove |
| GET | `/customer/history/{id}` | Anônimo | Histórico de eventos |

`AccountController` expõe as operações de conta; a emissão do JWT é feita pelo `JwtBuilder` (detalhes do controller não foram analisados em profundidade).

**Tratamento de resposta** (`ApiController.CustomResponse`): se não houver erros acumulados, retorna `200 OK` com o resultado; caso contrário, `400 BadRequest` com `ValidationProblemDetails` contendo a chave `Messages`.

---

## 5. Aplicação Web — `Equinox.UI.Web`

**Inicialização** (`Program.cs`):
- `AddMvcConfiguration` (MVC + Razor), `AddDatabaseConfiguration`, `AddWebIdentityConfiguration` (Identity UI com cookie e login Facebook/Google, lidos de `Authentication:*`), e DI.
- Em desenvolvimento usa **SQLite**; nos demais ambientes usa **SQL Server**.
- `UseDbSeed()` aplica migrações e cria dados de exemplo (ver seção 7) **somente** em `Development` ou ambiente `Docker`.

**Controllers**:
- `HomeController`: páginas institucionais (`Index`, `About`, `Privacy`).
- `CustomerController`: CRUD com telas Razor (rotas em `customer-management/...`). Listagem e detalhe são anônimos; criação/edição exigem `Customers:Write`; remoção exige `Customers:Remove`. Também expõe `customer-management/customer-history/{id}` em JSON.
- `BaseController`: utilitários comuns (ex.: `ResponseHasErrors`) que transferem erros do `ValidationResult` para o `ModelState`.

**Views**: `Views/Customer/*` (Index, Details, Create, Edit, Delete), `Views/Home/*`, layout compartilhado com cookie consent e partial de login. `ViewComponents/SummaryViewComponent` renderiza um resumo reutilizável.

**Identity UI**: páginas em `Areas/Identity/Pages/Account` (Login, Register, Logout) geradas por scaffolding.

---

## 6. Fluxos principais

### 6.1 Cadastro de cliente (POST `/customer` ou Create na Web)

```
Cliente HTTP
   │  POST /customer  (CustomerViewModel)
   ▼
CustomerController.Post  ──[CustomAuthorize Customers:Write]
   │  ModelState inválido? → 400
   ▼
CustomerAppService.Register
   │  ViewModel → RegisterNewCustomerCommand
   ▼
IMediatorHandler.SendCommand  (InMemoryBus → Mediator)
   ▼
CustomerCommandHandler.Handle(Register)
   │ 1. IsValid()  (FluentValidation)
   │ 2. GetByEmail → e-mail já existe? → AddError
   │ 3. new Customer(...) + AddDomainEvent(CustomerRegisteredEvent)
   │ 4. _customerRepository.Add(customer)
   │ 5. Commit(UnitOfWork)  → EquinoxContext.Commit()
   ▼
EquinoxContext.Commit()
   │ a. PublishDomainEvents: coleta eventos de domínio das entidades rastreadas
   │      → IMediatorHandler.PublishEvent(evento)
   │           → SqlEventStore.Save → grava StoredEvent (histórico)
   │           → Mediator.Publish → CustomerEventHandler (stubs de e-mail)
   │ b. SaveChangesAsync()  → grava Customers
   ▼
ValidationResult → CustomResponse → 200 OK ou 400 com mensagens
```

### 6.2 Atualização e remoção

Seguem o mesmo caminho. A diferença é que **Update** verifica se o e-mail pertence a outro cliente, e **Remove** busca o cliente antes (erro "não existe" se não achar) e gera `CustomerRemovedEvent`.

### 6.3 Consulta e histórico

- `GET /customer` e `GET /customer/{id}`: `CustomerAppService` → `CustomerRepository` (leitura direta, sem passar pelo mediator) → ViewModel.
- `GET /customer/history/{id}`: `EventStoreSqlRepository.All(id)` → `CustomerHistory.ToJavaScriptCustomerHistory`:
  1. Desserializa cada `StoredEvent.Data`.
  2. Formata o timestamp e define a ação (`Registered`, `Updated`, `Removed`).
  3. Ordena por data e **omite valores repetidos** em relação à linha anterior (mostra só o que mudou).
  4. Devolve a lista ao cliente.

### 6.4 Autenticação JWT (API)

1. Cliente chama o endpoint de login (`AccountController` ou os endpoints do `MapIdentityApi`).
2. `JwtBuilder` localiza o usuário por e-mail, carrega claims e papéis, e assina o token (HS256) com `AppSettings:SecretKey`.
3. Nas chamadas seguintes, o token vai no header `Authorization: Bearer <token>`.
4. `AddJwtSupport` valida assinatura, emissor, audiência e a claim exigida pelo `[CustomAuthorize]`.

---

## 7. Dados e banco

**Tabelas principais**

- `Customers` — estado atual: `Id`, `Name`, `Email`, `BirthDate`.
- `StoredEvent` — histórico (event store): `Id`, `AggregateId`, `MessageType`, `Data` (JSON), `User`, `Timestamp`.
- Tabelas do ASP.NET Identity (`AspNetUsers`, `AspNetRoles`, `AspNetUserClaims`, etc.).

**Estratégia**: o estado atual está em `Customers`, mas toda mudança também é registrada como evento em `StoredEvent`. Assim, é possível reconstruir o histórico (é o que a tela de histórico mostra), e saber quem fez cada alteração.

**Seed** (`DbMigrationHelpers`, apenas em Development/Docker):
- Usuário `teste@teste.com` com claim `Customers = Write,Remove`.
- Cliente de exemplo ("Eduardo Pires") com o evento de cadastro correspondente no event store.

> **Atenção:** a senha do usuário de seed está fixa no código-fonte. Ela só é criada em ambientes de desenvolvimento, mas não deve ser usada em produção.

**Scripts**: `sql/GenerateDataBase.sql` cria o banco manualmente. O projeto também aplica migrações automaticamente no seed.

---

## 8. Configuração

| Chave | Onde | Uso |
|---|---|---|
| `ConnectionStrings:DefaultConnection` | `appsettings*.json` | Banco (SQLite em Development na Web; SQL Server nos demais) |
| `AppSettings:SecretKey` / `Issuer` / `Audience` / `Expiration` | `appsettings*.json` da API | Assinatura e validação do JWT |
| `Authentication:Google:*` / `Facebook:*` | Web | Login social |

Ambientes disponíveis: `Development`, `Staging`, `Testing`, e `Docker` (Dockerfiles em `src/Equinox.Services.Api` e `src/Equinox.UI.Web`).

---

## 9. Testes e CI

- **`tests/Equinox.Tests.Architecture`** — testes de arquitetura:
  - `DomainTests`: o domínio não depende de outros projetos; o namespace segue o padrão `Equinox.Domain*`.
  - `DataBaseTests`, `GeneralPatternTests`, `WebApplicationTests`: testes de persistência, padrões gerais e de aplicação web (não foram lidos em detalhe nesta documentação).
  - `Support/ShouldUseDependencyInjectionRule`: regra auxiliar de uso de DI usada pelos testes.
- **CI** (`.github/workflows/dotnet-core.yml`): em push e PR para `master`, roda em Ubuntu com .NET 9: `restore` → `build` (Release) → `test`.

---

## 10. Como executar

**Pré-requisitos**: .NET SDK 9.0.

```bash
dotnet restore
dotnet build
dotnet run --project src/Equinox.UI.Web      # Web (SQLite em Development, cria o banco e o seed automaticamente)
dotnet run --project src/Equinox.Services.Api  # API (abre Swagger)
dotnet test
```

Para a API em Development, o banco configurado em `DefaultConnection` precisa estar acessível: a configuração padrão da API usa SQL Server.

---

## 11. Observações e pontos de atenção

Estas são observações feitas durante a leitura do código, não erros confirmados por execução:

1. **Ordem de persistência em `EquinoxContext.Commit`**: os eventos são gravados no event store *antes* do `SaveChangesAsync` da entidade. Se o salvamento do cliente falhar, o evento já pode ter sido gravado. Isso é a opção "B" descrita no próprio comentário do código, mas vale estar ciente, pois o histórico pode conter eventos de mudanças que não chegaram a ser persistidas.
2. **Event store é gravado via `SaveChanges` imediato** (`EventStoreSqlRepository.Store`), em um contexto separado, sem transação compartilhada com `Customers`.
3. **Handlers de domínio são stubs**: nenhum e-mail é enviado de fato.
4. **Senha de seed fixa** no código (ver seção 7).
5. **CORS totalmente aberto** (`AllowAnyOrigin`) na API.
6. **Inconsistência com o README**: o README afirma que o SQLite é suportado "sem setup", mas a API usa SQL Server em todos os ambientes; só a Web troca para SQLite em Development.
7. **Validação de idade**: `HaveMinimumAge` usa `DateTime.Now`, o que depende do fuso do servidor.
8. **`CustomerHistory` usa estado estático** (`HistoryData` é `static`), o que não é seguro para requisições concorrentes.

---

## 12. Glossário

- **Aggregate Root**: entidade que é ponto de entrada de um agregado (aqui, `Customer`).
- **Command**: intenção de mudar o estado (Register, Update, Remove).
- **Domain Event**: fato que aconteceu no domínio (CustomerRegistered, etc.).
- **Domain Notification**: mensagem de erro de negócio que não interrompe o fluxo (aqui, representada pelo `ValidationResult`).
- **Event Store**: tabela append-only com todos os eventos.
- **Mediator**: componente que encaminha comandos ao handler e eventos aos observadores.
- **Unit of Work**: `EquinoxContext` agrupa as alterações e as salva em uma única operação.
- **CQRS**: separação entre comandos (escrita, passam pelo mediator) e consultas (leitura direta).
