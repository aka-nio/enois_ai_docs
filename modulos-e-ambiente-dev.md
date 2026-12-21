# Módulos e ambiente de desenvolvimento — Rede ÉNóis

Mapa de colaboração para o Project Enois (fase 1). Fonte: repositórios públicos da org [Rede-ENois](https://github.com/Rede-ENois), base 29/11/2026; ponteiros de sync em 21/12/2026 (America/Sao_Paulo) — DS `main` **0.52.6**; pin no front `main` **`^0.52.5`** / HowTo em [howto/](./howto/README.md). Sem credenciais inventadas; lacunas marcadas como **desconhecido**.

## 1. Visão de cada repositório

| Repo | Papel |
| --- | --- |
| [enois-backend](https://github.com/Rede-ENois/enois-backend) | API canônica (Spring Boot 4, Java 25, hexagonal). Regras, auth, moderação, Faísca, mídia, Flyway/MariaDB. |
| [enois-frontend](https://github.com/Rede-ENois/enois-frontend) | App web (React 19 + TanStack Start/Router/Query, Vite, Tailwind 4). Só UI, rotas e copy; autorização no backend. |
| [enois-design-system](https://github.com/Rede-ENois/enois-design-system) | Pacote npm `@rede-enois/design-system` (GitHub Packages): tokens, `ui` / `patterns` / `domain`. Front só compõe. |
| [Api-gateway](https://github.com/Rede-ENois/Api-gateway) | Gateway Go para serviços Cloud/ML (ex.: moderação). **Não** é o edge que remove `/api` em produção. |
| [enois-cli](https://github.com/Rede-ENois/enois-cli) | Cliente TUI (Kof/JVM) espelhando telas do front; mesmo contrato HTTP da API. |
| [enois-backend-kof](https://github.com/Rede-ENois/enois-backend-kof) | Reescrita do backend em Kof (JVM), drop-in (mesmo contrato/DB). Secundário: experimentação/paridade; produção descrita ainda aponta ao Java. |

Contrato entre front, CLI e backends: a API HTTP (cookies/`X-Session-Token`, CSRF, origem, códigos de erro). GPL-3.0 nos repos principais.

## Diagramas

### 1. Caminho de requisição do produto (prod vs local `/api`)

```mermaid
flowchart LR
  subgraph clientes["Clientes"]
    B[Browser]
  end

  subgraph front["enois-frontend"]
    UI[Rotas / UI]
    APIClient["api-client · /api/*"]
  end

  subgraph prod["Produção"]
    Edge["Traefik / edge<br/>remove prefixo /api"]
    BEProd["enois-backend :8081<br/>controllers na raiz /auth/..."]
    DBProd[(MariaDB)]
  end

  subgraph local["Dev local (front + API)"]
    Vite["Vite proxy<br/>encaminha path completo /api/..."]
    BELocal["backend :8081<br/>context-path=/api"]
    H2[(H2 em memória)]
  end

  B --> UI --> APIClient
  APIClient -->|"prod: VITE_API_BACKEND<br/>https://api.enois.ia.br/api"| Edge
  Edge -->|"/auth/... (sem /api)"| BEProd --> DBProd
  APIClient -->|"dev: BACKEND_TARGET<br/>http://localhost:8081"| Vite
  Vite -->|"/api/auth/..."| BELocal --> H2
```

*Em produção o edge tira `/api` e o Spring escuta na raiz. No dev o proxy Vite mantém `/api` no path — o backend local precisa de `context-path=/api` para casar. Sem isso: 404.*

### 2. Topologia local / dev (portas e papéis)

```mermaid
flowchart TB
  subgraph maquina["Máquina do desenvolvedor"]
    DevBrowser["Browser → localhost:8080 tip.<br/>(README; CORS de dev lista :5173)"]
    ViteDev["enois-frontend · npm run dev<br/>proxy /api → BACKEND_TARGET"]
    Spring["enois-backend · :8081<br/>perfil dev · H2"]
    MariaOpt["MariaDB :3306 opcional<br/>perfil hml + compose"]
    Mailpit["Mailpit opcional<br/>SMTP :1025 · UI :8025"]
    Story["Design system Storybook :6006<br/>isolado · sem API"]
    MLGW["Api-gateway Go :8080<br/>só se testar ML"]
    UpstreamML["ml-moderation :8000<br/>exemplo no YAML"]
  end

  DevBrowser --> ViteDev
  ViteDev -->|"BACKEND_TARGET=http://localhost:8081<br/>+ context-path=/api"| Spring
  Spring -.->|compose profile hml| MariaOpt
  Spring -.->|compose.dev overlay| Mailpit
  MLGW -->|upstream YAML| UpstreamML
  MLGW -.->|"não substitui o /api do produto"| Spring
```

*Caminho mínimo: só Spring + H2. Front+API: Vite + Spring com `context-path`. Mailpit/MariaDB/ML gateway são opcionais e independentes do fluxo feliz do feed.*

### 3. Contrato de sessão / auth

```mermaid
sequenceDiagram
  participant U as Pessoa
  participant F as Frontend
  participant A as Backend
  participant C as CLI

  U->>F: Login ou signup
  F->>A: POST login com origem e idempotencia
  A-->>F: cookies session e refresh HttpOnly
  Note over F: credentials include sem localStorage

  U->>F: Escrita post ou comentario
  F->>A: POST com Cookie CSRF e origem
  alt falha CSRF ou origem
    A-->>F: 403 CSRF ou ORIGIN erro
  else sucesso
    A-->>F: 2xx com envelope
  end

  C->>A: request com session token e origem
  Note over C,A: CLI reusa valor do cookie no header
```

*Browser = cookies + CSRF. CLI = `X-Session-Token`. Toda chamada declara origem confiável.*

### 4. Consumo do design system

```mermaid
flowchart TB
  GH["GitHub Packages<br/>npm.pkg.github.com"]
  NPM["npm install<br/>NODE_AUTH_TOKEN read:packages"]
  PKG["@rede-enois/design-system"]

  subgraph layers["Entry points do pacote"]
    CSS["styles.css · tokens / tema"]
    UI["/ui · primitivos"]
    PAT["/patterns · composições"]
    DOM["/domain · views Énóis"]
    ROOT["raiz · EnoisProvider / messages"]
  end

  subgraph app["enois-frontend"]
    Routes["routes · orquestra"]
    Lib["lib/api · dados"]
    Texts["texts.ts · copy"]
    Compose["Só compõe DS + props/callbacks"]
  end

  GH --> NPM --> PKG
  PKG --> CSS
  PKG --> UI
  PKG --> PAT
  PKG --> DOM
  PKG --> ROOT
  CSS --> Compose
  UI --> Compose
  PAT --> Compose
  DOM --> Compose
  ROOT --> Compose
  Routes --> Compose
  Lib -->|"mapeia DTO → view model"| Compose
  Texts --> Compose
```

*DS não busca API, não roteia e não lê store. Front mapeia dados e passa props. Sem token npm: E401.*

### 5. Api-gateway (ML) ≠ edge `/api` do produto

```mermaid
flowchart LR
  subgraph produto["Plataforma social — caminho /api"]
    Br[Browser / Front]
    EdgeP["Traefik / edge produto<br/>strip /api"]
    AppAPI["enois-backend :8081"]
    Br --> EdgeP --> AppAPI
  end

  subgraph ml["Cloud/ML — repo Api-gateway"]
    Caller["Cliente ML<br/>(chave no gatekeeper)"]
    GW["Api-gateway Go :8080<br/>YAML · rate limit · workers"]
    Mod["Upstream ex. ml-moderation :8000"]
    Caller -->|"POST /v1/moderation/check<br/>+ header de API key"| GW --> Mod
  end

  AppAPI -.->|"wiring Spring/Kof → Go gateway:<br/>parcialmente desconhecido nos READMEs públicos"| GW
```

*Dois gateways diferentes. O Go não remove `/api` do app; o Traefik do produto não é este repositório. Ligação runtime app→ML: marcar como desconhecida até ter acesso/docs internas.*

### 6. CLI na mesma API (opcional)

```mermaid
flowchart LR
  CLI["enois-cli · Kof TUI"]
  Cfg["~/.config/enois-cli/config.json<br/>urlApi + origem"]
  API["Mesma API HTTP<br/>prod: api.enois.ia.br/api<br/>QA: enois-api-qa…/api"]
  BE["enois-backend"]

  CLI --> Cfg
  CLI -->|"X-Session-Token<br/>X-Client-Origin<br/>X-CSRF se escrita com cookie"| API --> BE
```

*Mesmo contrato do front; defaults de produção/QA no `Config.kf`. Alvo local: ajustar `urlApi`/`origem` no JSON (flags: confirmar no código).*

## 2. Como os módulos conversam

### Caminho principal (produto)

Ver diagramas 1, 2 e 5 acima. Resumo:

- **Produção (front):** build embute `VITE_API_BACKEND=https://api.enois.ia.br/api` (espelho: `api.<domínio>` via `VITE_SITE_DOMAINS`).
- **Dev (front):** `VITE_API_BACKEND` default `/api`; proxy Vite encaminha o path **inteiro** para `BACKEND_TARGET` (default `https://enois.ia.br`). SSR usa o mesmo alvo (`serverBaseUrl` em `api-client.ts`).
- **Backend sem gateway:** controllers na raiz (`/auth/...`). Em prod o edge tira `/api`. Localmente, para casar com o proxy do Vite, sobe com `--server.servlet.context-path=/api`.
- **Portas vistas nos repos:** backend `8081`; gateway ML `8080`; front Vite tipicamente `8080` (README); CORS/`rede.origins` de *dev* listam `http://localhost:5173` — desalinhamento possível (gotcha abaixo). Compose do front publica `3000` (imagem Nitro). Mailpit opcional: SMTP `1025`, UI `8025`.

### Sessão e headers (contrato vivo)

| Mecanismo | Quem |
| --- | --- |
| Cookies HttpOnly `enois_session` / `enois_refresh` | Browser (front); `credentials: "include"` |
| `X-CSRF-Protection: 1` | Obrigatório em escritas com cookie; senão `403 CSRF_REQUIRED` |
| `X-Session-Token` | Clientes sem browser (CLI); filtro de sessão aceita |
| `X-Client-Origin` | Origem cadastrada (`ORIGIN_REQUIRED` / `ORIGIN_NOT_ALLOWED` se faltar) |
| `Idempotency-Key` | Escritas POST/PUT/PATCH/DELETE |
| Envelope | Sucesso: JSON ou `{ body }`; erro: `{ code, message, timestamp }` |

### Design system

- Registry: `https://npm.pkg.github.com` via `.npmrc` + `NODE_AUTH_TOKEN` (`read:packages`) — **mesmo pacote público exige token**.
- Front depende de `@rede-enois/design-system` (versão pinada no `package.json`; em 21/12/2026 a `main` estava em `^0.52.5`); peers: React 19, lucide-react, Tailwind 4.
- Camadas: `styles.css` → `ui` → `patterns` → `domain`; DS não busca API nem roteia.
- Kof: o pacote leva a pasta `kof/` (runtime, `pacote.json`, `kof-sandbox.html`). A imagem Docker do front copia essa pasta para `public/kof` antes do build.

### Api-gateway (ML)

- `listen: ":8080"`, YAML (`gateway.example.yaml`): rotas, rate limit, gatekeeper (`X-API-Key` / header configurável), upstream (ex. `http://ml-moderation:8000`).
- Headers confiáveis injetados: `X-Gateway-Client-IP`, `X-Gateway-Route`.
- Integração com o Spring/Kof em runtime de app **não** está documentada de ponta a ponta nos READMEs públicos do backend (variáveis de moderação LLM existem; wiring ao Go gateway: **parcialmente desconhecido**).

### CLI

- Defaults: API `https://api.enois.ia.br/api`, origem `https://enois.ia.br` (QA: `enois-api-qa.b7cloud.tech` / `enois-qa.b7cloud.tech`).
- Config persistida: `~/.config/enois-cli/config.json` (ou `XDG_CONFIG_HOME`).
- Espelha módulos `src/lib/api` / tipos do front (`docs/ARQUITETURA.md`).

### Contratos / OpenAPI

- README do backend ainda cita Swagger em `:8081`; script do front e comentários recentes: **springdoc saiu** — `/api/openapi.json` pode responder 200 vazio (anti-enumeração). Contrato útil: código + `/developers` + `GET /api/v1`; Orval/`generate:api` depende de documento real (hoje frágil).
- Specs pontuais em `specs/` (ex. eventos); `FRONTEND_INTEGRATION.md` e `docs/arquitetura.md` do front têm trechos **históricos** (tokens em localStorage, ImageKit server function) — preferir README + `api-client.ts`.

### Docker / deploy (contexto)

- Backend: `docker-compose.yml` (app `:8081`, H2; profiles `hml` MariaDB, `prd` MySQL image); overlay `docker-compose.dev.yml` (Mailpit).
- Front: `docker-compose.yml` build com secret `NODE_AUTH_TOKEN`.
- Deploy descrito: Harbor + Portainer (não Fly/Argo como caminho atual); Traefik citado para hosts/`/api/actuator`. Manifestos GitOps / secrets de cluster: **fora do acesso público completo**.

## 3. Setup local passo a passo (caminho mínimo)

### Pré-requisitos

| Ferramenta | Uso |
| --- | --- |
| JDK 25 (Temurin) | backend (e CLI/Kof se for o caso) |
| Maven Wrapper (`./mvnw`) | backend — não precisa Maven global |
| Node ≥ 22.12 + npm | front e design-system |
| Token GitHub `read:packages` → `NODE_AUTH_TOKEN` | `npm install` do front/DS |
| Docker (opcional) | MariaDB, Mailpit, compose |
| Go 1.22+ (opcional) | só Api-gateway |
| Kof CLI (opcional) | enois-cli / enois-backend-kof |

### Ordem sugerida

**A — Só explorar a API (mais simples)**

1. `git clone` [enois-backend](https://github.com/Rede-ENois/enois-backend) (contribuição: base `qa` no guia local).
2. `bash scripts/dev-doctor.sh` — corrigir FAILs.
3. `./mvnw spring-boot:run` → perfil `dev`, H2, porta **8081**.
4. Checar: `curl -i http://localhost:8081/actuator/health` e `/version` (sem `context-path`).

**B — Front + API local (colaboração UI)**

1. Backend com path alinhado ao proxy:

```bash
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments="--server.port=8081 --server.servlet.context-path=/api"
```

2. Front:

```bash
# igual README/CONTRIBUTING do enois-frontend (placeholder — trocar pelo token real)
export NODE_AUTH_TOKEN=ghp_your_token
npm install
npm run dev
# apontando para API local:
BACKEND_TARGET=http://localhost:8081 npm run dev
```

3. Abrir a URL que o Vite imprimir. Sessão: cookies no host do Vite; escritas com CSRF. Profile `dev` já usa `rede.auth.cookie-secure=false`.
4. E-mails (opcional): `docker compose -f docker-compose.yml -f docker-compose.dev.yml up` no backend → Mailpit `http://localhost:8025`.

**C — Front contra produção (default do Vite)**

- Sem `BACKEND_TARGET`, o proxy aponta para `https://enois.ia.br`. Útil para UI sem banco local; **não** use para mutações/testes destrutivos; produção é sensível (AGENTS.md do backend).

**D — Design system isolado**

```bash
export NODE_AUTH_TOKEN=…
npm install && npm run storybook   # :6006
```

**E — CLI**

```bash
kof run src/main.kf --target jvm
```

Configura alvo `producao`/`qa` via config local; para API local, ajustar `urlApi`/`origem` no JSON (**detalhe de CLI flags: confirmar no código**).

**F — Api-gateway**

```bash
cp gateway.example.yaml gateway.yaml   # trocar api_keys; não commitar segredos
go run ./cmd/gateway -config gateway.yaml
# ou docker run -p 8080:8080 -v "$PWD/gateway.yaml:/etc/enois/gateway.yaml:ro" …
```

**G — enois-backend-kof (secundário)**

- JDK 25 + Kof 0.7.1; `REDE_SECURITY_ENCRYPTION_KEY` obrigatória; `scripts/kof-run` → `:8081` (H2). Mesmas env vars que o Java quando for MariaDB.

### Variáveis úteis (sem inventar valores)

**Front (`.env.example`):** `VITE_API_BACKEND`, `VITE_SITE_DOMAINS`, `VITE_IMAGEKIT_URL_ENDPOINT`, `VITE_CALLS_ORIGINS`, `VITE_TURNSTILE_SITE_KEY` (teste Cloudflare documentado). Dev: `BACKEND_TARGET`, `NODE_AUTH_TOKEN`.

**Backend (env / profiles; não há `.env.example` na raiz — compose espera `.env`):** `SPRING_PROFILES_ACTIVE`, DB_*, `FRONTEND_URL` / `CORS_ALLOWED_ORIGINS` / `REDE_TRUSTED_ORIGINS`, `REDE_SECURITY_ENCRYPTION_KEY` (2FA), mail, VAPID, OAuth, mídia S3/ImageKit, GIFs, Turnstile, etc. (README + `application*.properties`).

### Gotchas

1. **Proxy sem `context-path=/api`** → 404 em tudo (`/api/...` não existe no Spring “nu”).
2. **`BACKEND_TARGET` com path `/api`** → duplo `/api/api/...`.
3. **`npm install` sem `NODE_AUTH_TOKEN`** → `E401` no GitHub Packages.
4. **Cookies Secure / IP da LAN:** em `http://<ip>` cookies Secure falham; usar profile `dev` e preferir `localhost`.
5. **Porta do Vite vs allowlist de origem:** README fala `:8080`; `application-dev` confia em `:5173`. Se o Origin/`X-Client-Origin` for a porta “errada”, ajuste `CORS_ALLOWED_ORIGINS` / `REDE_TRUSTED_ORIGINS` ou a porta do Vite.
6. **OpenAPI/Orval:** não assumir spec viva no backend.
7. **Docs desatualizadas:** `FRONTEND_INTEGRATION.md` / `docs/arquitetura.md` (front) e partes de `DEPLOYMENT.md` (fósseis Fly/EKS) — cruzar com README + AGENTS + código atual.
8. **Branches:** front CONTRIBUTING: feature → `qa` → `main`. Backend LOCAL_DEVELOPMENT clona `qa`. Push em `qa`/`main` dispara deploy.

## 4. Ainda pouco claro / precisa de acesso

| Tema | Por quê |
| --- | --- |
| Edge Traefik/GitOps real | Strip `/api`, bloqueio actuator, espelho isweee — citados, config não pública completa |
| Wiring Api-gateway ↔ moderação do app | Repo Go claro; chamada desde o Spring/Kof não mapeada ponta a ponta |
| Secrets/OAuth/SMTP/VAPID/S3 de QA | Só com acesso org/cluster; local não precisa |
| Status de enois-backend-kof vs Java em prod | README: pré-produção; quem corta o tráfego é **desconhecido** publicamente |
| Porta oficial do Vite (8080 vs 5173) | Conflito README × properties |
| OpenAPI gerado | Removido/inseguro no Boot 4; processo de contrato futuro aberto |
| Repos privados adjacentes | Possível GitOps/infra além do público |

## 5. Próximos docs sugeridos (fase seguinte)

Com base no que já existe nos repos (não escrever agora):

1. **Guia de estilo e contribuição unificado** — sintetizar `CONTRIBUTING.md` + `AGENTS.md` (front/back/DS): lint “no markup”, tipos, commits, IA, selos.
2. **Padrões hexagonais e de domínio** — a partir de `docs/ARCHITECTURE.md`, módulos, outbox, idempotência, concorrência.
3. **Contrato de API vivo** — cookies/CSRF/origem/erros; substituir trechos mortos de `FRONTEND_INTEGRATION.md`; política OpenAPI.
4. **Design system como contrato** — camadas, migração de componentes, versionamento GitHub Packages.
5. **Gitflow e ambientes** — `docs/GITFLOW.md`, Portainer/Harbor, sondas (`/api/version`, health).
6. **Mapa Kof** — quando o CLI e/ou backend-kof entram no fluxo NIO (paridade, gaps).

---

*Documento de fase 1: comunicação entre módulos + ambiente local. Não substitui ADRs nem guias de estilo completos.*
