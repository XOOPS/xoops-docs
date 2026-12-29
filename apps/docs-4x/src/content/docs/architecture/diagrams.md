---
title: "XOOPS 4.0 Architecture Diagrams"
---

The first part shows how the four libraries of XOOPS 4.0 work together. The second part shows how a larger module can be organized inside.

**Colors in the first part:** orange is XCF, blue is XMF, purple is XTF, green is XBO, dark blue is the core of XOOPS, and gray is the module.

## The four libraries

```mermaid
flowchart TB
    subgraph M["Modules"]
        direction LR
        old["Existing module"]
        new["New module"]
    end
    xtf["<b>XTF</b><br/>colors · layouts · dashboards"]
    xbo["<b>XBO</b><br/>money · invoices · approvals"]
    xmf["<b>XMF</b><br/>tables · forms · widgets · events · web services · permissions"]
    xcf["<b>XCF</b><br/>database · web requests · services · access rules"]
    core["<b>XOOPS core</b><br/>users · groups · blocks · templates · handlers"]
    old --> core
    new --> xtf
    new --> xbo
    new --> xmf
    new --> xcf
    xtf -- "draws the widgets of" --> xmf
    xbo -- "uses repositories,<br/>queries and events of" --> xmf
    xmf -. "from Beta 1" .-> xcf
    xmf --> core
    xcf -- "can share the<br/>database connection of" --> core
    class xcf XCF
    class xmf XMF
    class xtf XTF
    class xbo XBO
    class core CORE
    class old,new MOD
    classDef XCF fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#431407
    classDef XMF fill:#e1eeff,stroke:#1d63d8,stroke-width:2px,color:#0b2a5b
    classDef XTF fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#3b0764
    classDef XBO fill:#def4f0,stroke:#0f766e,stroke-width:2px,color:#042f2e
    classDef CORE fill:#1f3b57,stroke:#1f3b57,stroke-width:2px,color:#ffffff
    classDef MOD fill:#eef1f4,stroke:#7b8a99,stroke-width:1.5px,color:#1b2a3a
    classDef PAGE fill:#ffffff,stroke:#1b2a3a,stroke-width:2px,color:#1b2a3a
    classDef STOP fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#450a0a
```

## What modules use

No module has to use all four:

```mermaid
flowchart TB
    subgraph billing["BillingDemo: invoices"]
        direction LR
        b1["<b>XMF</b><br/>requests, admin pages"]
        b2["<b>XTF</b><br/>dashboard cards"]
        b3["<b>XBO</b><br/>invoices, numbers, money"]
    end
    subgraph conduit["Conduit: a blog with a web API"]
        direction LR
        c1["<b>XMF</b><br/>web API, outbox"]
        c2["<b>XTF</b><br/>widget catalog"]
        c3["<b>XCF</b><br/>database, HTTP, access"]
    end
    subgraph pb["PageBuilder: pages from widgets"]
        direction LR
        p1["<b>XMF</b><br/>widgets"]
        p2["<b>XTF</b><br/>slots, colors"]
    end
    subgraph shop["Shop: products and orders"]
        direction LR
        s1["<b>XMF</b><br/>events, queue, price data"]
    end
    shop ~~~ conduit
    pb ~~~ billing
    class c3 XCF
    class s1,p1,c1,b1 XMF
    class p2,c2,b2 XTF
    class b3 XBO
    classDef XCF fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#431407
    classDef XMF fill:#e1eeff,stroke:#1d63d8,stroke-width:2px,color:#0b2a5b
    classDef XTF fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#3b0764
    classDef XBO fill:#def4f0,stroke:#0f766e,stroke-width:2px,color:#042f2e
    classDef CORE fill:#1f3b57,stroke:#1f3b57,stroke-width:2px,color:#ffffff
    classDef MOD fill:#eef1f4,stroke:#7b8a99,stroke-width:1.5px,color:#1b2a3a
    classDef PAGE fill:#ffffff,stroke:#1b2a3a,stroke-width:2px,color:#1b2a3a
    classDef STOP fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#450a0a
```

## One click, one invoice

BillingDemo creates an invoice. XBO knows how an invoice works, but not where it is stored. In step 7 it asks the module to save it, through `InvoiceGatewayInterface`.

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrator
    box rgba(123,138,153,0.18) Module
    participant P as BillingDemo
    end
    box rgba(29,99,216,0.18) XMF
    participant R as Request
    end
    box rgba(15,118,110,0.18) XBO
    participant B as Use case bus
    participant I as Invoice
    end
    box rgba(147,51,234,0.18) XTF
    participant D as Dashboard
    end
    A->>P: Create sample invoice
    P->>R: What was sent?
    R-->>P: clean, typed values
    P->>B: CreateInvoiceCommand
    B->>I: number, lines, tax, total
    Note over I: Money counts in cents,<br/>so nothing gets lost
    I-->>B: finished invoice
    B->>P: please save it
    P-->>B: saved
    B-->>P: Result: the invoice number, or the reason why not
    P->>D: draft, submitted, overdue, revenue
    D-->>A: cards in the style of the theme
```

## A web API with an outbox

Conduit publishes an article. The article and the message about it are saved together or not at all. When the app sends the same request again with the same idempotency key, it gets the first answer back, and no second article is created.

```mermaid
sequenceDiagram
    autonumber
    participant App
    box rgba(194,65,12,0.18) XCF
    participant K as HTTP kernel
    participant T as Database
    end
    box rgba(29,99,216,0.18) XMF
    participant G as API and middleware
    participant O as Outbox
    end
    box rgba(123,138,153,0.18) Module
    participant H as Conduit
    end
    App->>K: POST /api/articles
    Note over K: gives the request a number,<br/>checks the origin, catches errors
    K->>G: request
    Note over G: signed in? sent twice?<br/>which operation?
    G->>H: CreateArticleCommand
    H->>T: begin transaction
    H->>T: save the article
    H->>O: "article was published"
    O->>T: save the message
    H->>T: commit
    H-->>App: 201 Created
    Note over O,H: a little later
    O->>H: deliver the message to the others
```

## From a class to a widget

```mermaid
flowchart TB
    dev["You write one class"]
    reg["<b>XMF</b> Widget registry<br/>knows every widget"]
    cat["<b>XTF</b> Widget catalog<br/>shows them for choosing"]
    slot["<b>XTF</b> Slots of the theme<br/>say where it can go"]
    pb["<b>PageBuilder</b><br/>somebody drops it on a page"]
    ren["<b>XMF</b> Widget renderer<br/>fills it with content"]
    tok["<b>XTF</b> Design tokens<br/>colors, spacing, shapes"]
    page["The finished page"]
    dev --> reg --> cat --> pb
    slot --> pb --> ren --> page
    tok --> page
    class reg,ren XMF
    class cat,slot,tok XTF
    class dev,pb MOD
    class page PAGE
    classDef XCF fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#431407
    classDef XMF fill:#e1eeff,stroke:#1d63d8,stroke-width:2px,color:#0b2a5b
    classDef XTF fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#3b0764
    classDef XBO fill:#def4f0,stroke:#0f766e,stroke-width:2px,color:#042f2e
    classDef CORE fill:#1f3b57,stroke:#1f3b57,stroke-width:2px,color:#ffffff
    classDef MOD fill:#eef1f4,stroke:#7b8a99,stroke-width:1.5px,color:#1b2a3a
    classDef PAGE fill:#ffffff,stroke:#1b2a3a,stroke-width:2px,color:#1b2a3a
    classDef STOP fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#450a0a
```

## Events after saving

`EventFlushMiddleware` of XBO sends the events of an entity only after `TransactionMiddleware` has committed. For this to work:

- Register `EventFlushMiddleware` before `TransactionMiddleware`, so that it is the outer one.
- Return the entity in the result, or an array that contains it. If you return only its number, no event is sent.

These events live in memory. If a message must arrive even after a crash, use the outbox shown above.

```mermaid
flowchart TB
    cmd["Command:<br/>publish the price list"]
    ent["<b>XBO</b> Price list<br/>notes: version published"]
    ok{"Everything<br/>saved?"}
    bus["<b>XMF</b> Event bus"]
    mail["sends an email"]
    stat["updates the statistics"]
    back["Changes are undone,<br/>nobody is told"]
    cmd --> ent --> ok
    ok -- no --> back
    ok -- yes --> bus
    bus --> mail
    bus --> stat
    class ent XBO
    class bus XMF
    class cmd,mail,stat MOD
    class back STOP
    classDef XCF fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#431407
    classDef XMF fill:#e1eeff,stroke:#1d63d8,stroke-width:2px,color:#0b2a5b
    classDef XTF fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#3b0764
    classDef XBO fill:#def4f0,stroke:#0f766e,stroke-width:2px,color:#042f2e
    classDef CORE fill:#1f3b57,stroke:#1f3b57,stroke-width:2px,color:#ffffff
    classDef MOD fill:#eef1f4,stroke:#7b8a99,stroke-width:1.5px,color:#1b2a3a
    classDef PAGE fill:#ffffff,stroke:#1b2a3a,stroke-width:2px,color:#1b2a3a
    classDef STOP fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#450a0a
```

## The bridge for existing modules

The bridge covers the usual handler calls. See [what it supports](../#existing-modules).

```mermaid
flowchart TB
    subgraph today["Your code of today, unchanged"]
        direction LR
        b["Blocks"]
        s["Search"]
        a["Administration"]
    end
    api["getObjects() · get() · insert() · delete()"]
    bridge["<b>XMF</b> HandlerToRepositoryBridge<br/>looks like a XOOPS handler"]
    repo["Your new repository"]
    db[("The same table")]
    fresh["Your new code"]
    b --> api
    s --> api
    a --> api
    api --> bridge --> repo --> db
    fresh --> repo
    class bridge XMF
    class b,s,a,api,repo,fresh MOD
    class db CORE
    classDef XCF fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#431407
    classDef XMF fill:#e1eeff,stroke:#1d63d8,stroke-width:2px,color:#0b2a5b
    classDef XTF fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#3b0764
    classDef XBO fill:#def4f0,stroke:#0f766e,stroke-width:2px,color:#042f2e
    classDef CORE fill:#1f3b57,stroke:#1f3b57,stroke-width:2px,color:#ffffff
    classDef MOD fill:#eef1f4,stroke:#7b8a99,stroke-width:1.5px,color:#1b2a3a
    classDef PAGE fill:#ffffff,stroke:#1b2a3a,stroke-width:2px,color:#1b2a3a
    classDef STOP fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#450a0a
```

## Inside a module

These diagrams show one way to organize a larger module, with an article as the example.

## Clean Architecture Layers

```mermaid
graph TB
    subgraph External["External World"]
        Browser["🌐 Browser"]
        API["📡 API Client"]
        CLI["💻 CLI"]
    end

    subgraph Presentation["Presentation Layer"]
        Controllers["Controllers"]
        Templates["Smarty Templates"]
        APIControllers["API Controllers"]
    end

    subgraph Application["Application Layer"]
        Commands["Commands"]
        Queries["Queries"]
        Handlers["Handlers"]
    end

    subgraph Domain["Domain Layer (Core)"]
        Entities["Entities"]
        ValueObjects["Value Objects"]
        RepoInterfaces["Repository Interfaces"]
        DomainServices["Domain Services"]
        Exceptions["Domain Exceptions"]
    end

    subgraph Infrastructure["Infrastructure Layer"]
        Repositories["MySQL Repositories"]
        XoopsIntegration["XOOPS Integration"]
        Container["DI Container"]
    end

    subgraph External2["External Systems"]
        Database[("MySQL Database")]
        XoopsCore["XOOPS Core"]
    end

    Browser --> Controllers
    API --> APIControllers
    CLI --> Handlers

    Controllers --> Commands
    Controllers --> Queries
    APIControllers --> Commands
    APIControllers --> Queries

    Commands --> Handlers
    Queries --> Handlers
    Handlers --> Entities
    Handlers --> ValueObjects
    Handlers --> RepoInterfaces

    RepoInterfaces -.->|implemented by| Repositories
    Repositories --> Database
    XoopsIntegration --> XoopsCore
    Container --> Repositories
    Container --> Handlers

    classDef domain fill:#e1f5fe,stroke:#01579b
    classDef application fill:#fff3e0,stroke:#e65100
    classDef infrastructure fill:#f3e5f5,stroke:#7b1fa2
    classDef presentation fill:#e8f5e9,stroke:#2e7d32
    classDef external fill:#fce4ec,stroke:#c2185b

    class Entities,ValueObjects,RepoInterfaces,DomainServices,Exceptions domain
    class Commands,Queries,Handlers application
    class Repositories,XoopsIntegration,Container infrastructure
    class Controllers,Templates,APIControllers presentation
    class Browser,API,CLI,Database,XoopsCore external
```

## HTTP Request Flow

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant C as Controller
    participant H as CommandHandler
    participant E as Entity
    participant R as Repository
    participant DB as MySQL

    B->>C: POST /articles (title, content)
    C->>C: Validate request
    C->>H: CreateArticleCommand

    H->>H: Create Value Objects
    Note over H: ArticleTitle::create()<br/>ArticleContent::create()

    H->>E: Article::create()
    Note over E: Generate ULID<br/>Set initial status

    H->>R: save(article)
    R->>DB: INSERT INTO articles...
    DB-->>R: Success

    R-->>H: void
    H-->>C: Article entity
    C->>C: Format response
    C-->>B: 201 Created + JSON
```

## Command/Query Separation (CQRS)

```mermaid
flowchart LR
    subgraph Write["Write Side (Commands)"]
        CC[CreateArticleCommand]
        UC[UpdateArticleCommand]
        DC[DeleteArticleCommand]

        CH[CreateArticleHandler]
        UH[UpdateArticleHandler]
        DH[DeleteArticleHandler]

        CC --> CH
        UC --> UH
        DC --> DH
    end

    subgraph Read["Read Side (Queries)"]
        GQ[GetArticleQuery]
        LQ[ListArticlesQuery]
        SQ[SearchArticlesQuery]

        GH[GetArticleHandler]
        LH[ListArticlesHandler]
        SH[SearchArticlesHandler]

        GQ --> GH
        LQ --> LH
        SQ --> SH
    end

    subgraph Domain["Domain Model"]
        E[Article Entity]
        R[Repository Interface]
    end

    CH --> E
    UH --> E
    DH --> R

    GH --> R
    LH --> R
    SH --> R

    style Write fill:#ffecb3
    style Read fill:#e3f2fd
    style Domain fill:#e8f5e9
```

## Entity Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft: create()

    Draft --> Published: publish()
    Draft --> Archived: archive()

    Published --> Archived: archive()

    Archived --> Draft: restore()

    note right of Draft
        Initial state
        Can edit content
    end note

    note right of Published
        Visible to public
        Limited editing
    end note

    note right of Archived
        Hidden from public
        Can be restored
    end note
```

## Value Object Validation Flow

```mermaid
flowchart TD
    Input["Raw Input String"]

    subgraph Validation["Value Object Creation"]
        Trim["trim(input)"]
        CheckMin{"length >= MIN?"}
        CheckMax{"length <= MAX?"}
        Create["new ArticleTitle(value)"]
    end

    subgraph Exceptions["Domain Exceptions"]
        TooShort["InvalidArticleTitle::tooShort()"]
        TooLong["InvalidArticleTitle::tooLong()"]
    end

    Output["Valid ArticleTitle"]

    Input --> Trim
    Trim --> CheckMin
    CheckMin -->|No| TooShort
    CheckMin -->|Yes| CheckMax
    CheckMax -->|No| TooLong
    CheckMax -->|Yes| Create
    Create --> Output

    TooShort --> Error["❌ Exception thrown"]
    TooLong --> Error

    style Output fill:#c8e6c9
    style Error fill:#ffcdd2
```

## Repository Pattern

```mermaid
flowchart TB
    subgraph Application["Application Layer"]
        Handler["Command Handler"]
    end

    subgraph Domain["Domain Layer"]
        Interface["ArticleRepositoryInterface"]
        Entity["Article Entity"]
    end

    subgraph Infrastructure["Infrastructure Layer"]
        MySQL["MySqlArticleRepository"]
        InMemory["InMemoryArticleRepository"]
    end

    subgraph Tests["Test Environment"]
        TestHandler["Test Handler"]
    end

    Handler --> Interface
    Interface -.->|implements| MySQL
    Interface -.->|implements| InMemory

    MySQL --> DB[("Production DB")]
    InMemory --> Memory["In-Memory Storage"]

    TestHandler --> InMemory

    style Interface stroke:#01579b,stroke-width:3px
    style MySQL fill:#f3e5f5
    style InMemory fill:#fff3e0
```

## Dependency Injection Container

```mermaid
flowchart TD
    subgraph Container["Service Container"]
        GetRepo["getArticleRepository()"]
        GetCreate["getCreateArticleHandler()"]
        GetUpdate["getUpdateArticleHandler()"]
        GetQuery["getGetArticleHandler()"]
        GetController["getArticleController()"]
    end

    subgraph Services["Instantiated Services"]
        Repo["MySqlArticleRepository"]
        CreateH["CreateArticleHandler"]
        UpdateH["UpdateArticleHandler"]
        QueryH["GetArticleHandler"]
        Ctrl["ArticleController"]
    end

    subgraph Deps["Dependencies"]
        DB["XoopsDatabase"]
    end

    GetRepo --> Repo
    GetCreate --> CreateH
    GetUpdate --> UpdateH
    GetQuery --> QueryH
    GetController --> Ctrl

    Repo -.->|needs| DB
    CreateH -.->|needs| Repo
    UpdateH -.->|needs| Repo
    QueryH -.->|needs| Repo
    Ctrl -.->|needs| CreateH
    Ctrl -.->|needs| UpdateH
    Ctrl -.->|needs| QueryH
```

## API Request/Response Cycle

```mermaid
sequenceDiagram
    autonumber
    participant Client as API Client
    participant Router as Router
    participant Auth as Auth Middleware
    participant Controller as API Controller
    participant Handler as Query Handler
    participant Repo as Repository

    Client->>Router: GET /api/v1/articles/01HV8X...
    Router->>Auth: Validate JWT Token
    Auth->>Auth: Decode & Verify

    alt Token Invalid
        Auth-->>Client: 401 Unauthorized
    end

    Auth->>Controller: Authenticated Request
    Controller->>Controller: Validate ULID format

    alt Invalid ULID
        Controller-->>Client: 422 Validation Error
    end

    Controller->>Handler: GetArticleQuery(id, userId)
    Handler->>Repo: findById(ArticleId)

    alt Not Found
        Repo-->>Handler: ArticleNotFound
        Handler-->>Controller: Exception
        Controller-->>Client: 404 Not Found
    end

    Repo-->>Handler: Article
    Handler->>Handler: Check permissions

    alt No Permission
        Handler-->>Controller: DomainException
        Controller-->>Client: 403 Forbidden
    end

    Handler-->>Controller: Article
    Controller->>Controller: Format JSON response
    Controller-->>Client: 200 OK + JSON
```

## Numbers and ULIDs

Both are fine in XOOPS 4.0. A number is short and fits existing tables. A ULID is the better choice when a record needs its identifier before it is saved, or when several systems create records. Keep a unique index on the column in any case.

```mermaid
flowchart LR
    subgraph AutoIncrement["Numbers"]
        AI1["1"]
        AI2["2"]
        AI3["3"]
        AI4["..."]
        AI1 --> AI2 --> AI3 --> AI4
    end

    subgraph ULID["ULIDs"]
        U1["01HV8X5Z0K..."]
        U2["01HV8X5Z0M..."]
        U3["01HV8X5Z0N..."]
        U4["..."]
        U1 --> U2 --> U3 --> U4
    end

    subgraph Benefits["ULID Benefits"]
        B1["✓ Time-sortable"]
        B2["✓ URL-safe"]
        B3["✓ Practically unique"]
        B4["✓ Known before saving"]
        B5["✓ Works distributed"]
    end

    ULID --> Benefits

    style AutoIncrement fill:#eef1f4
    style ULID fill:#c8e6c9
    style Benefits fill:#e3f2fd
```

## Module Directory Structure

```mermaid
flowchart TD
    Root["modules/mymodule/"]

    subgraph Domain["Domain/ (No Dependencies)"]
        DE["Entity/"]
        DV["ValueObject/"]
        DR["Repository/"]
        DX["Exception/"]
    end

    subgraph Application["Application/ (Uses Domain)"]
        AC["Command/"]
        AQ["Query/"]
    end

    subgraph Infrastructure["Infrastructure/ (Implements)"]
        IP["Persistence/"]
        IX["Xoops/"]
        IA["Api/"]
    end

    subgraph Presentation["Presentation/ (User Interface)"]
        PC["Controller/"]
        PT["templates/"]
    end

    Root --> Domain
    Root --> Application
    Root --> Infrastructure
    Root --> Presentation

    Application -.->|depends on| Domain
    Infrastructure -.->|implements| Domain
    Presentation -.->|uses| Application

    style Domain fill:#e1f5fe
    style Application fill:#fff3e0
    style Infrastructure fill:#f3e5f5
    style Presentation fill:#e8f5e9
```

## Exception Handling Flow

```mermaid
flowchart TD
    Request["HTTP Request"]

    subgraph Controller["Controller Layer"]
        Try["try { ... }"]
        Catch["catch blocks"]
    end

    subgraph Exceptions["Exception Types"]
        Domain["DomainException"]
        NotFound["EntityNotFound"]
        Validation["ValidationException"]
        Auth["UnauthorizedException"]
    end

    subgraph Responses["HTTP Responses"]
        R400["400 Bad Request"]
        R401["401 Unauthorized"]
        R404["404 Not Found"]
        R422["422 Unprocessable"]
        R500["500 Server Error"]
    end

    Request --> Try
    Try --> Catch

    Catch --> Domain
    Catch --> NotFound
    Catch --> Validation
    Catch --> Auth

    Domain --> R400
    NotFound --> R404
    Validation --> R422
    Auth --> R401

    Catch -->|Unexpected| R500

    style R400 fill:#fff3e0
    style R401 fill:#ffcdd2
    style R404 fill:#f3e5f5
    style R422 fill:#fff3e0
    style R500 fill:#ffcdd2
```

## Test Structure

```mermaid
flowchart TB
    subgraph Unit["Unit Tests"]
        VO["Value Object Tests"]
        ET["Entity Tests"]
        HT["Handler Tests"]
    end

    subgraph Fixtures["Test Fixtures"]
        IM["InMemory Repository"]
        MO["Object Mothers"]
        FA["Factories"]
    end

    subgraph Integration["Integration Tests"]
        RT["Repository Tests"]
        AT["API Tests"]
    end

    VO --> Fixtures
    ET --> Fixtures
    HT --> Fixtures

    RT --> DB[("Test Database")]
    AT --> API["Test Server"]

    style Unit fill:#e8f5e9
    style Fixtures fill:#fff3e0
    style Integration fill:#e3f2fd
```

## Complete Request Lifecycle

```mermaid
flowchart TB
    subgraph External["1. External"]
        User["👤 User"]
        Browser["🌐 Browser"]
    end

    subgraph Presentation["2. Presentation"]
        Route["Route Matching"]
        Controller["Controller"]
        Template["Template Rendering"]
    end

    subgraph Application["3. Application"]
        Command["Command/Query"]
        Handler["Handler"]
        Validation["Input Validation"]
    end

    subgraph Domain["4. Domain"]
        Entity["Entity"]
        VO["Value Objects"]
        Rules["Business Rules"]
    end

    subgraph Infrastructure["5. Infrastructure"]
        Repo["Repository"]
        Container["DI Container"]
    end

    subgraph Database["6. Database"]
        MySQL[("MySQL")]
    end

    User -->|1| Browser
    Browser -->|2| Route
    Route -->|3| Controller
    Controller -->|4| Command
    Command -->|5| Handler
    Handler -->|6| Validation
    Validation -->|7| VO
    VO -->|8| Entity
    Entity -->|9| Rules
    Handler -->|10| Repo
    Repo -->|11| MySQL
    MySQL -->|12| Repo
    Repo -->|13| Handler
    Handler -->|14| Controller
    Controller -->|15| Template
    Template -->|16| Browser
    Browser -->|17| User

    style External fill:#fce4ec
    style Presentation fill:#e8f5e9
    style Application fill:#fff3e0
    style Domain fill:#e1f5fe
    style Infrastructure fill:#f3e5f5
    style Database fill:#fafafa
```

## Related documentation

- [XOOPS 4.0 Architecture](../)
- [Getting Started with Module Development](../../module-guide/getting-started/)
- [Quick Reference Card](../../quick-reference/)
- [Commands and Queries (CQRS)](../../implementation/cqrs/)
- [Saying No (Domain Exceptions)](../../implementation/domain-exceptions/)
