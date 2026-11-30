# Ambiente local para bugfixing e testes — Rede ÉNóis

Material de **estudo e colaboração comunitária** (NIO / Project Enois).  
**Não é documentação oficial da [Rede-ENois](https://github.com/Rede-ENois).** Sintetizado a partir de repositórios públicos da Rede para quem vai **reproduzir bugs e validar correções** localmente — não é guia de arquitetura.

Fonte: [enois-backend](https://github.com/Rede-ENois/enois-backend) (`docs/LOCAL_DEVELOPMENT.md`, README, `docs/PENTEST-RUNBOOK.md`, `docs/DOACOES.md`), [enois-frontend](https://github.com/Rede-ENois/enois-frontend) (README, scripts), [enois-design-system](https://github.com/Rede-ENois/enois-design-system). Lido em 29/11/2026 (America/Sao_Paulo). Setup geral e diagramas: [modulos-e-ambiente-dev.md](./modulos-e-ambiente-dev.md).

Lacunas marcadas como **desconhecido**. Não inventar secrets nem apontar mutações a produção.

---

## 1. Pré-requisitos

| Ferramenta | Uso no bugfix |
| --- | --- |
| **JDK 25** (Temurin recomendado) | Backend; `scripts/dev-doctor.sh` falha se a versão estiver errada |
| **Maven Wrapper** (`./mvnw`) | Compilar, testar e subir a API — Maven global opcional |
| **Node ≥ 22.12** + npm | Frontend (engines do `package.json`) |
| **Git** | Clonar; contribuição parte de `qa` (não de `main`) |
| **`NODE_AUTH_TOKEN`** | PAT GitHub com `read:packages` (ou `gh auth token` após `gh auth refresh -s read:packages`). Sem isso: `E401` no `@rede-enois/design-system` |
| Docker | **Mailpit obrigatório** para testar cadastro / confirmação de e-mail (UI `:8025`, SMTP `:1025`). MariaDB (`hml`) continua opcional |
| Go / Kof (opcional) | Só se o bug envolver Api-gateway ou CLI |

Sem token npm não dá para instalar o front. Sem JDK 25 o backend não sobe. Credenciais de QA/prod **não** entram neste fluxo.

---

## 2. Quais repos clonar (e em que ordem)

Ordem prática para bugfix de produto (UI + API):

| # | Repo | Quando |
| --- | --- | --- |
| 1 | [enois-backend](https://github.com/Rede-ENois/enois-backend) | Sempre — regras, auth, doações, moderação |
| 2 | [enois-frontend](https://github.com/Rede-ENois/enois-frontend) | Sempre que o bug for de tela / sessão / proxy |
| 3 | [enois-design-system](https://github.com/Rede-ENois/enois-design-system) | Só se o bug for de componente/token do pacote (Storybook `:6006`) ou se for publicar/linkar `.tgz` local |
| 4 | [enois-cli](https://github.com/Rede-ENois/enois-cli) | Opcional — contrato HTTP sem browser (`X-Session-Token`) |
| — | [Api-gateway](https://github.com/Rede-ENois/Api-gateway) / [enois-backend-kof](https://github.com/Rede-ENois/enois-backend-kof) | Só se o relatório citar ML gateway ou paridade Kof |

```bash
# Backend: branch qa (LOCAL_DEVELOPMENT.md)
git clone --branch qa https://github.com/Rede-ENois/enois-backend.git
cd enois-backend && bash scripts/dev-doctor.sh

# Front (outro diretório)
git clone --branch qa https://github.com/Rede-ENois/enois-frontend.git
```

Branches de trabalho: `fix/<assunto>` a partir de `qa` atualizada — ver [gitflow-e-ambientes.md](./gitflow-e-ambientes.md).

---

## 3. Caminho mínimo: backend + frontend para exercitar bugs

Detalhe e diagramas: [modulos-e-ambiente-dev.md](./modulos-e-ambiente-dev.md) §3. Resumo operacional:

### 3.1 Só API (reprodução via curl / CLI)

```bash
cd enois-backend
./mvnw spring-boot:run
# perfil dev, H2 em memória, porta 8081, controllers na raiz
curl -i http://localhost:8081/actuator/health
curl -i http://localhost:8081/version
```

### 3.2 Front + API local (caminho usual de bugfix de UI)

O proxy Vite encaminha o path **inteiro** `/api/...`. O Spring local precisa do mesmo prefixo.

Caminho alinhado ao README/CONTRIBUTING do [enois-frontend](https://github.com/Rede-ENois/enois-frontend) (placeholder `ghp_your_token` — **não** inventar token; PAT com `read:packages` ou `gh auth token` após `gh auth refresh -s read:packages`):

```bash
# terminal 1 — backend (README front: context-path para casar com o proxy)
cd enois-backend
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments="--server.port=8081 --server.servlet.context-path=/api"

# terminal 2 — frontend
cd enois-frontend
export NODE_AUTH_TOKEN=ghp_your_token
npm install
npm run dev
# com API local:
BACKEND_TARGET=http://localhost:8081 npm run dev
```

Abrir a URL que o Vite imprimir (README: tipicamente `http://localhost:8080`). Sessão: cookies HttpOnly no host do Vite; profile `dev` usa `rede.auth.cookie-secure=false`.

| Peça | Valor esperado |
| --- | --- |
| Backend | `:8081` + `context-path=/api` |
| `BACKEND_TARGET` | `http://localhost:8081` (**sem** sufixo `/api`) |
| Front `VITE_API_BACKEND` (dev) | `/api` (relativo; proxy) |
| DB | H2 (dev) — não precisa MariaDB para o fluxo feliz |
| Mailpit (**obrigatório** p/ signup/verify) | Só o serviço `mailpit`: `docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d mailpit` → UI `http://localhost:8025`, SMTP `localhost:1025`. Backend no host: `--spring.mail.host=localhost --spring.mail.port=1025` + auth/STARTTLS off, **mas** `--spring.mail.username=suporte@enois.ia.br` (ou outro From válido — `EmailService` usa o username como From; vazio → `Illegal address` / `emailSent=false` / Mailpit vazio). Também `--rede.frontend.url=http://localhost:8080` para o link do e-mail. |

### 3.3 Gotchas que geram “falso bug”

1. **Sem `context-path=/api`** → 404 em tudo via proxy.
2. **`BACKEND_TARGET=…/api`** → path duplicado `/api/api/...`.
3. **`npm install` sem `NODE_AUTH_TOKEN`** → `E401`.
4. **Abrir por IP da LAN** (`http://192.168…`) com cookies Secure → sessão “some”; preferir `localhost` + profile `dev`.
5. **Porta Vite vs allowlist:** README fala `:8080`; o default antigo de `application-dev` só listava `:5173`. Origin/`X-Client-Origin` `http://localhost:8080` → `403 ORIGIN_NOT_ALLOWED` (“Cadastre a origem… em /developers/origins”). **Chicken-egg:** `POST /developers/origins` exige sessão — sem conta não dá para cadastrar a origem. Em local, liberar via allowlist (`rede.cors.allowed-origins` / `rede.origins.trusted` / env `CORS_ALLOWED_ORIGINS` + `REDE_TRUSTED_ORIGINS`), incluindo `http://localhost:8080`. Sem isso o signup pela UI em `:8080` falha antes do captcha/e-mail.
6. **Proxy default sem `BACKEND_TARGET`** aponta para `https://enois.ia.br` — útil só para UI de leitura; **não** use para mutações/testes destrutivos em produção.

Contrato de sessão/headers: [contrato-api.md](./contrato-api.md).

---

## 4. Testes automatizados

### Backend

```bash
./mvnw -DskipTests compile          # compile rápido
./mvnw -Dtest=NomeDaClasseTests test  # escopo do bug
./mvnw test                         # suíte completa
```

Relatórios: `target/surefire-reports/`. Antes de PR: compile + testes do escopo (ver [padroes-codigo-e-contribuicao.md](./padroes-codigo-e-contribuicao.md)). Worktree separado se outro processo compartilha `target/`.

### Frontend

```bash
npm run lint
npm run typecheck
npm test          # vitest run
npm run build     # antes de PR
# ou arquivo isolado:
npx vitest run src/lib/api-client.test.ts
```

Cobertura documentada: lógica pura (parser, contraste, etc.). **O que aparece na tela** confere no navegador com backend de verdade — a PR deve descrever o que foi visto.

### Design system (se tocado)

```bash
npm run lint && npm run typecheck && npm test && npm run build && npm run test:dist
```

---

## 5. Checklist manual de QA / bugfixing

Use ambiente **local (H2)** ou **QA** — nunca produção para escrita. Em QA, o runbook público de pen test (`docs/PENTEST-RUNBOOK.md` do backend) exige contas de teste e só alterar dados da própria conta.

### 5.1 Auth, cookies e CSRF

- [ ] **Mailpit ON** (`http://localhost:8025`) antes do cadastro — abrir o e-mail e usar o link de verify.
- [ ] Cadastro → tela “Confirme seu e-mail” (sem sessão até o link).
- [ ] Login de conta pendente → `403 EMAIL_NOT_VERIFIED` + reenvio.
- [ ] Login OK → cookies `enois_session` / `enois_refresh` HttpOnly; **nada** de token em `localStorage`.
- [ ] Escrita (post/comentário/salvar) manda `X-CSRF-Protection: 1`; sem header → `403 CSRF_REQUIRED`.
- [ ] Toda chamada declara `X-Client-Origin` cadastrada.
- [ ] Refresh: `POST /auth/refresh`; 401 real após falha de refresh → logout; **403 de negócio não desloga**.
- [ ] OAuth (se credenciais existirem no backend): callback `?status=ok` + `/auth/me` — sem token na URL. Sem credenciais: `501` no `start` (esperado).
- [ ] 2FA TOTP: precisa `REDE_SECURITY_ENCRYPTION_KEY` no backend; sem chave, status reporta indisponível.

### 5.2 Telas-chave a exercitar

Priorize a rota do bug reportado; na ausência de escopo, cobrir o caminho feliz:

| Área | Rotas / ações úteis |
| --- | --- |
| Auth | `/entrar`, `/auth/verify`, `/auth/reset`, `/auth/callback`, `/seguranca` |
| Feed / post | home logada; `/post/:id` público; reagir/comentar com e sem sessão |
| Perfil | `/perfil/$username`; foto/capa; edição `PATCH /me/profile` |
| Vagas / mentoria / eventos | `/vagas`, `/mentoria`, `/eventos` (conforme o ticket) |
| Apoio | `/apoiar` — ver §5.3 |
| Contato | `/contato` |
| Admin/mod (conta comum) | rotas `/admin/*` e moderação → esperado **403** (não “testar se admin funciona” com efeito real) |

Prova visual: **390px e desktop**, claro/escuro — pedido do CONTRIBUTING do front.

### 5.3 Doações — comprovante é texto

Detalhe: [sistema-pagamento.md](./sistema-pagamento.md).

- [ ] Logado: `POST /doacoes/pix` abre QR; `GET /doacoes/pix` retoma aberto (204 se não há).
- [ ] Comprovante: **colar texto** no textarea (`POST /doacoes/{id}/comprovante` com `{ comprovante }`) — **não** há upload JPEG/PNG/PDF nem OCR neste fluxo.
- [ ] Parser local extrai valor + ID fim a fim (E2E); texto do comprovante **não** é persistido.
- [ ] Valor fora de R$ 1–5.000 → erro de faixa; sem E2E → `DONATION_PROOF_MISSING`; E2E reusado → `DONATION_PROOF_REUSED`.
- [ ] Deslogado: Pix estático / Wise **não** geram selo Apoiador automático.
- [ ] Selo Apoiador só após `CONFIRMADA` (comprovante, extrato admin ou `sele` manual).

### 5.4 Armadilhas conhecidas

| Sintoma | Causa provável |
| --- | --- |
| 404 em todas as rotas `/api/*` | Backend sem `context-path=/api` |
| `CSRF_REQUIRED` | Escrita com cookie sem `X-CSRF-Protection: 1` |
| `ORIGIN_NOT_ALLOWED` | Porta/origem fora da allowlist de dev |
| Sessão some no IP da LAN | Cookie Secure + HTTP não-localhost |
| `E401` no install | Falta `NODE_AUTH_TOKEN` |
| OpenAPI / `generate:api` quebra | Spec viva removida/insegura — não assumir Swagger no Boot 4 |
| Docs `FRONTEND_INTEGRATION.md` com `localStorage` | Histórico — preferir `api-client.ts` |
| “Bug” só em prod | Edge strip `/api` ≠ path local; confira ambiente antes |

---

## 6. O que você não consegue sem secrets da org

| Capacidade | Por quê | Status |
| --- | --- | --- |
| OAuth Google/Apple de ponta a ponta | Client secrets no backend/cluster | **desconhecido** publicamente / precisa acesso org |
| SMTP real (e-mail de verificação em QA/prod) | Credenciais de mail | Local: Mailpit; QA/prod: secret |
| Push Web (VAPID) | `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` | Sem chaves a opção some no menu |
| 2FA TOTP estável em ambiente compartilhado | `REDE_SECURITY_ENCRYPTION_KEY` | Gera localmente para H2; chave de QA/prod é secret |
| Upload/mídia S3 ou ImageKit assinado | Chaves de storage | Fluxo local parcial / **desconhecido** sem secrets |
| Turnstile “de verdade” além da chave de teste | Site/secret Cloudflare | Chave de teste documentada no front; produção = org |
| Deploy Harbor/Portainer, Traefik strip `/api` | Credenciais e GitOps | Fora do fluxo local |
| Wiring Api-gateway (ML) ↔ Spring | Integração ponta a ponta | **parcialmente desconhecido** nos READMEs públicos |
| Contas admin/moderador de QA | Provisionamento interno | **desconhecido** no material público |
| Mutação em produção | Política AGENTS / pen test | **Proibido** — só sondas de leitura (`/version`, health) |

Para bugfix local do feed, auth por senha (com Mailpit), CSRF e doações com comprovante texto, **não** é necessário o cluster.

---

## 7. Docs relacionados

| Doc | Uso neste fluxo |
| --- | --- |
| [modulos-e-ambiente-dev.md](./modulos-e-ambiente-dev.md) | Repos, portas, proxy, diagramas, gotchas |
| [contrato-api.md](./contrato-api.md) | Cookies, CSRF, origem, envelope, erros |
| [gitflow-e-ambientes.md](./gitflow-e-ambientes.md) | `qa` → `main`, CI, Harbor/Portainer |
| [sistema-pagamento.md](./sistema-pagamento.md) | Pix, estados, comprovante texto, selo Apoiador |
| [padroes-codigo-e-contribuicao.md](./padroes-codigo-e-contribuicao.md) | lint/test/PR antes de mandar correção |
| [tag-contribuinte.md](./tag-contribuinte.md) | Tag GitHub ≠ selo pós-pagamento |

---

*Documento de colaboração: setup e checklist para bugfixing. Preferir código + AGENTS/CONTRIBUTING dos repos quando houver divergência de data.*
