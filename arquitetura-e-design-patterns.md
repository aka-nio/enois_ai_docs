# Arquitetura e design patterns — Rede ÉNóis

Base: `docs/ARCHITECTURE.md`, `docs/CONCURRENCY.md`, CONTRIBUTING/AGENTS do [enois-backend](https://github.com/Rede-ENois/enois-backend); encaixe do front/DS/CLI. Relido em 21/12/2026 (America/Sao_Paulo) só no encaixe front/DS. Mapa de módulos e ambiente: [modulos-e-ambiente-dev.md](./modulos-e-ambiente-dev.md). Estilo de contribuição: [padroes-codigo-e-contribuicao.md](./padroes-codigo-e-contribuicao.md). HowTo: [howto/](./howto/README.md).

## Visão em camadas (produto)

```
Browser / CLI
    │
    ▼
enois-frontend (orquestra)  ◄── @rede-enois/design-system (desenha)
    │  cookies + CSRF + origem + Idempotency-Key
    ▼
Edge (Traefik) strip /api   ──ou──  Vite proxy (dev, path completo /api)
    │
    ▼
enois-backend  (hexagonal Java)   [alternativo: enois-backend-kof, mesmo contrato]
    │
    ├── MariaDB (Flyway) + outbox
    └── (opcional) Api-gateway Go → serviços ML  ≠  edge /api do produto
```

## Backend: hexagonal por módulo

Cada domínio:

```
modulo/
├── domain/                 # entidades, VOs, enums — sem framework
├── application/
│   ├── Service.java
│   └── port/in|out/        # use cases e repositórios
└── adapters/
    ├── in/web/             # controllers REST
    └── out/persistence|storage|oauth|cache|network/
```

**Fluxo de uma requisição:** Controller → Service (regras) → PersistenceAdapter (domínio ↔ JPA) → (opcional) outbox na mesma transação → resposta HTTP.

**Shared transversal (exemplos documentados):** CORS, `GlobalExceptionHandler`, `CurrentUserResolver`, observabilidade (`X-Request-Id`), `CursorCodec`, `OutboxWorker`, auditoria, `IdempotencyApplicationService`, envelopes `ApiResponse` / `PageResponse` / `ErrorResponse`.

**Nota:** `docs/README.md` do backend ainda lista Springdoc OpenAPI no shared — springdoc está desligado por padrão; ver [contrato-api.md](./contrato-api.md).

### Módulos (catálogo público)

Identity/auth, profile, feed (posts/comentários/reações), network, media, communities, jobs, events, mentoring, messaging, notifications, search, moderation, idempotency, shared. Dependências típicas: Feed ↔ Network; Notifications escuta Outbox; Search via SQL nativo; Media alimenta Feed/Profile; Moderation pode remover do Feed.

Módulo novo = **pacote novo**, não serviço/banco novo.

## Patterns de domínio

### Outbox

Eventos (`outbox_events`) na mesma TX da operação. `OutboxWorker`:

1. Claim atômico (`claimed_at`); stale libera após `rede.outbox.claim-stale-seconds` (60s).
2. Handler grava recibo em `processed_event_handlers` na mesma TX dos efeitos; recibo existente pula.
3. Todos os recibos → `PROCESSED`; falha → `PENDING` + backoff (10s dobrando até 5min).
4. Semântica *at-least-once* para efeitos fora da TX (ex. share LinkedIn) — integração precisa ser idempotente.
5. Retenção: `PROCESSED` + recibos após `rede.outbox.retention.days` (14); `PENDING` nunca removido.

### Idempotência

POST/PUT/PATCH/DELETE com `Idempotency-Key`: mesma chave + payload → resposta original; chave + payload diferente → conflito (`409` / código de conflito). Front/CLI geram UUID e reusam em retry. Detalhe HTTP: [contrato-api.md](./contrato-api.md).

### Paginação por cursor

Feeds/listas: `cursor` + `limit`; resposta `items` + `nextCursor` (null = fim). Evita offset em dados que mudam.

### Rate limit / circuit breaker

Auth e busca: Resilience4j rate limit. ImageKit (purge/delete): circuit breaker + retry.

### Concorrência (hot rows)

Isolamento **READ COMMITTED** (MariaDB 11.6+ com snapshot isolation quebra RR em writes concorrentes). Regras:

1. Contador: `UPDATE … SET x = x + :delta` (não load-add-save).
2. Read-decide-write em linha compartilhada: `SELECT … FOR UPDATE` antes.
3. Escrever/travar o **pai** antes de inserir o filho (FK shared lock → deadlock).
4. Update só das colunas que a tela possui.
5. Bulk idempotente filtra pelo estado que muda (`AND is_read = false`).
6. Não engolir falha de write dentro de `@Transactional` (vira `UnexpectedRollbackException`).
7. Sem segunda conexão enquanto segura a primeira (trabalho pós-commit → executor).

Validar schema novo contra MariaDB real (`docker-compose` profile `hml`); H2 não reproduz todos os locks/FK.

## Frontend: orquestração, não domínio

| Aqui | No DS |
| --- | --- |
| Rotas, loaders, auth, TanStack Query, stores | Toda view (markup, layout, estilo) |
| Mapear DTO API → view model | View models tipados |
| Containers + callbacks | Microcopy padrão, stories |
| `src/texts.ts` (copy do app) | Tokens, temas, assets |

SSR: `beforeLoad` não cobre deep link SSR — tela protegida precisa revalidação no cliente. Proxy: path `/api/...` completo; backend local com `context-path=/api`.

## Design system: camadas e fronteira

Entrypoints: `styles.css` → `/ui` → `/patterns` → `/domain` → raiz (`EnoisProvider`); mais assets `./kof/*` (runtime, manifesto e sandbox KofScript). O pacote também leva a pasta `kof/` na raiz. Import só para baixo. Componente não busca API, não roteia, não lê store. Migração front→DS: view + container (ver [design-system-contrato.md](./design-system-contrato.md)).

**Recortes recentes (21/12/2026, sem inventar produto):** domain `wallet` tem views de economia; patterns `html-frame/kof` embute o quadro KofScript — o front passa origem/corpo e serve `/kof/*` a partir da pasta `kof/` do pacote. Pin no front `main`: `@rede-enois/design-system` **`^0.52.5`** (DS `main` **0.52.6**).

## CLI e backends alternativos

- **enois-cli:** espelha `src/lib/api` + tipos do front; `Cliente` + `Sessao` + screens; mesmo contrato HTTP (`X-Session-Token`, origem, CSRF se cookie).
- **enois-backend-kof:** reescrita Kof JVM, drop-in (mesmo DB/Flyway/contrato). Layout: `kernel/` (único toque Java) + domínio (`Routes`/`Service`/`Store`) + `AppWiring` explícito. Pipeline de filtros espelha a cadeia Spring (origin, session-csrf, rate limits, anti-enumeração 200 vazio). Produção canônica descrita ainda aponta ao Java — quem corta o tráfego: **desconhecido** publicamente.
- **Api-gateway (Go):** admission/rate-limit para ML; não é o edge que remove `/api`. Wiring runtime Spring/Kof → gateway: **parcialmente desconhecido** nos READMEs públicos.

## Autorização e superfície

- Escrita: sessão obrigatória (resolver que lança).
- Leitura pública: viewer opcional.
- Rotas desconhecidas: **200 corpo vazio** (anti-enumeração) — testes não devem esperar 404 de path inexistente.
- Controllers na raiz; edge tira `/api` em prod.
