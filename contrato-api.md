# Contrato de API vivo — Rede ÉNóis

Fonte de verdade para clientes (front, CLI, integrações): código do [enois-backend](https://github.com/Rede-ENois/enois-backend) + `src/lib/api-client.ts` do [enois-frontend](https://github.com/Rede-ENois/enois-frontend) + `docs/ARQUITETURA.md` do [enois-cli](https://github.com/Rede-ENois/enois-cli). Lido em 29/11/2026 (America/Sao_Paulo). Setup/path `/api`: [modulos-e-ambiente-dev.md](./modulos-e-ambiente-dev.md). Patterns: [arquitetura-e-design-patterns.md](./arquitetura-e-design-patterns.md).

## Superfície e base URL

| Ambiente | Base típica (documentada) |
| --- | --- |
| Prod | `https://api.enois.ia.br/api` (espelho: `api.isweee.com` conforme `VITE_SITE_DOMAINS`) |
| QA | `https://enois-api-qa.b7cloud.tech/api` |
| Dev front | relativo `/api` (proxy Vite → `BACKEND_TARGET`) |
| Backend nu | controllers na raiz (`/auth/...`); com `context-path=/api` para casar com o proxy |

Em produção o edge remove o prefixo `/api` antes do Spring. Em dev o proxy **mantém** `/api` no path.

## Sessão e autenticação

### Browser (front)

| Mecanismo | Regra |
| --- | --- |
| Cookies HttpOnly `enois_session` / `enois_refresh` | Gravados no login/signup/2FA/OAuth/refresh; `credentials: "include"` em todo `fetch` |
| Sem token no `localStorage` | Flag de “há sessão” e `expiresAt` locais só para UX/refresh proativo; legado migrado via refresh |
| `X-CSRF-Protection: 1` | Obrigatório em escritas autenticadas por cookie → senão `403 CSRF_REQUIRED` |
| `X-Client-Origin` | Origem cadastrada em toda chamada (`client-origin.ts`: `window.location.origin` no browser; SSR: `VITE_SITE_URL`) |
| `X-Device-Id` | Opcional (opaco, correlaciona logs) |
| Refresh | `POST /auth/refresh` (cookie); 400/401/403 = sessão encerrada **depois** de confirmar `/auth/me`; 429/5xx ≠ logout |
| 401 em operação | Tenta refresh uma vez (dedupe + Web Locks); se falhar de verdade → limpa sessão e manda ao login |
| 403 | Permissão / regra de negócio — **não** desloga |

OAuth: cookies no redirect; callback `?status=ok` confirma com `/auth/me` (sem token na URL).

### Clientes sem browser (CLI)

| Mecanismo | Regra |
| --- | --- |
| `X-Session-Token` | Valor do cookie `enois_session` (filtro de sessão aceita); sem cookie jar |
| `X-Client-Origin` | Origem confiável (default CLI: `https://enois.ia.br`) |
| CSRF | Exigido se a escrita for autenticada **por cookie**; com só header de token, o caminho documentado do CLI é o header |

`X-User-Id` **não autentica** (removido).

## Headers de escrita

Toda mutação (POST/PUT/PATCH/DELETE) no cliente tipado:

1. `Idempotency-Key` (UUID) — gerar antes; reusar em retry; mesma chave + payload diferente → conflito.
2. `X-CSRF-Protection: 1` (browser).
3. `X-Client-Origin`.
4. Cookies ou `X-Session-Token`.

Origem ausente/não cadastrada: `ORIGIN_REQUIRED` / `ORIGIN_NOT_ALLOWED`. Gate global: `REDE_ORIGINS_ENFORCE` (padrão `true`). Allowlist: `CORS_ALLOWED_ORIGINS` / `REDE_TRUSTED_ORIGINS` (curinga possível).

## Envelope de resposta

| Caso | Forma |
| --- | --- |
| Sucesso | JSON direto **ou** `{ body: … }` (cliente desenvelopa `body` se existir) |
| Lista | `{ items, nextCursor }` — `nextCursor` null = fim |
| Sem corpo | 204 ou 200 vazio → `undefined` no cliente |
| Erro | `{ code, message, timestamp }` (+ `detail` em alguns casos, ex. `SESSION_REVOKED`) |
| Path desconhecido | **200 corpo vazio** (anti-enumeração) |

Códigos são a API de UX: o front mapeia `code` em `texts.errors.apiMessages`. Exemplos citados nos repos: `CSRF_REQUIRED`, `UNAUTHENTICATED`, `INVALID_CREDENTIALS`, `EMAIL_NOT_VERIFIED`, `RATE_LIMITED`, `BIRTH_DATE_REQUIRED`, `PARENTAL_CONSENT_REQUIRED`, `MEDIA_*`, `PANIC_MODE` (Kof), etc. Catálogo completo: **código + `/developers` + `GET /api/v1`** — não um OpenAPI gerado.

`ApiError` no front carrega `status`, `code`, `message`, `path`, `retryAfter` (429).

## OpenAPI — realidade

| Afirmação antiga | Estado atual (código/scripts) |
| --- | --- |
| Swagger UI em `:8081` (README backend) | **Desatualizado** como default: springdoc desligado (`SPRINGDOC_ENABLED=false`); stub público de `/api/openapi.json` removido por segurança |
| `GET /api/openapi.json` | Pode responder como rota desconhecida (**200 vazio**) — não é spec |
| `specs/openapi.json` no front | Esqueleto local; `generate:api` **falha** se não houver documento com paths |
| Orval / `FETCH_OPENAPI=1` | Pipeline pronta para quando existir spec gerada e revisada; hoje frágil |
| Contrato útil | Código, portal `/developers`, índice `GET /api/v1`, specs pontuais em `specs/` (ex. eventos) |

`docs/README.md` do backend ainda lista Springdoc na stack — tratar como histórico até alinhar.

## Docs mortas / preferir código

| Documento | Problema | Preferir |
| --- | --- | --- |
| `FRONTEND_INTEGRATION.md` (maioria dos exemplos) | `localStorage` de token, `X-User-Id`, base `localhost:8080`, OAuth “não configurado” | Cabeçalho do próprio arquivo + `api-client.ts` |
| README backend “API Documentation” Swagger | Paths/UI não são o default seguro | Este doc + `/developers` |
| Partes de `DEPLOYMENT.md` (Fly/EKS) | Fósseis; deploy atual é Harbor/Portainer | [gitflow-e-ambientes.md](./gitflow-e-ambientes.md) |
| `docs/arquitetura.md` do front (se histórico) | Trechos desatualizados citados em fase 1 | README + AGENTS + código |

## Sondas públicas (leitura)

Úteis para validar ambiente sem escrever:

- `GET /api/version` (detalhes extras só com token de versão, se configurado)
- Health: Actuator público restrito — só `health` exposto (métricas/prometheus fechados)
- Front: chunks servidos no host do app

Agentes: produção só leitura; sem contas de teste destrutivas.

## Paridade Kof

[enois-backend-kof](https://github.com/Rede-ENois/enois-backend-kof) declara o mesmo contrato: erros `{code,message,timestamp}`, cookies/sessão, CSRF, origem, anti-enumeração 200 vazio, idempotência na rota. Usar como segundo espelho de comportamento, não como fonte de path `/api` do edge.
