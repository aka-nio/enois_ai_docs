# Gitflow e ambientes — Rede ÉNóis

Base: `docs/GITFLOW.md` + `docs/DEPLOYMENT.md` + workflows do [enois-backend](https://github.com/Rede-ENois/enois-backend); README/AGENTS do [enois-frontend](https://github.com/Rede-ENois/enois-frontend) e [enois-design-system](https://github.com/Rede-ENois/enois-design-system). Relido em 21/12/2026 (America/Sao_Paulo). A base de branch (feature a partir de `qa`, PR para `qa`) não mudou. Contribuição: [padroes-codigo-e-contribuicao.md](./padroes-codigo-e-contribuicao.md). Sondas/contrato: [contrato-api.md](./contrato-api.md). HowTo: [howto/](./howto/README.md).

## Regra de ouro

**Nada entra em produção sem passar por QA.** `main` = produção; `qa` = validação; PR é o único caminho (exceto hotfix).

## Branches

| Branch | Papel | Deploy |
| --- | --- | --- |
| `main` | produção | automático no merge (só de `qa` ou `hotfix/*`) |
| `qa` | QA | automático a cada merge |
| `feat/<assunto>` | feature | nenhum |
| `fix/<assunto>` | correção | nenhum |
| `hotfix/<assunto>` | urgência em prod | ver abaixo |
| `chore/` / `refactor/` | manutenção (front/DS) | nenhum |

- Branch nova **sai de `qa` atualizada** (nunca de `main`; nunca empilhar feature não mergeada).
- Nome curto kebab-case.
- Rebase na `qa` antes do PR; sem merge de `main` para dentro da feature.
- Commits pequenos; segurança: assunto neutro (repo público).

Front CONTRIBUTING (Dez/2026) e AGENTS/GITFLOW batem: partir de `origin/qa` / `upstream/qa`.

## Fluxo normal

1. `git switch qa && git pull` → `git switch -c feat/minha-coisa`
2. Implementar + checks locais (por repo).
3. PR **para `qa`** (não para `main`).
4. CI verde + **1 aprovação** de quem não empurrou → merge (squash no fluxo backend documentado).
5. Deploy automático em QA → validar.
6. PR **`qa` → `main`** (mesma árvore, sem edições novas) — **só mantenedores**; agentes não abrem essa PR.
7. Deploy produção.

**Agentes (AGENTS):** nunca merge; nunca push em `qa`/`main`; nunca force-push alheio; nunca disparar workflow de deploy na mão. Exceção documentada: app `kof-agent-worker` com CI verde e sem `CHANGES_REQUESTED`.

## Hotfix

1. Branch de `main`: `hotfix/<assunto>`.
2. PR para `main` (prioridade + impacto).
3. Merge → deploy prod.
4. Obrigatório: PR do hotfix → `qa` (não divergir) + post-mortem curto em `docs/incidentes/` quando for incidente.

## Proteções (configurar no GitHub)

`main` e `qa`: PR obrigatória (1 aprovação, dismiss stale); status checks; linear history; block force-push/deletion. `main` só aceita de `qa` ou `hotfix/*`.

## CI por tipo de repo (resumo)

| Repo | PR | Push `qa`/`main` |
| --- | --- | --- |
| Backend | verify/testes; checagens de migração Flyway | Build → Harbor → Portainer |
| Front | lint/typecheck/test/build | Build imagem Nitro → Harbor → Portainer |
| DS | lint/typecheck/test/build/test:dist | Merge na `main` → **Release automatica** (versão + tag `v*`) → publish Packages; feature PRs → `qa` |

## Deploy atual: Harbor + Portainer

**Não** é Fly.io nem ArgoCD/Kubernetes como caminho atual. `fly.toml` e manifestos EKS/Argo em `clusters/` são **fósseis** (DEPLOYMENT.md).

Esteira tipica (`build-and-push.yml`):

1. Push em `qa` ou `main`.
2. Runner hospedado: build da imagem → push no **Harbor**.
3. Runner self-hosted: atualiza stack/container via **API do Portainer** (sem docker.sock no job de build).

### Backend (documentado)

| Ambiente | Host (rótulo docs) | Stack/container | Porta |
| --- | --- | --- | --- |
| Produção | `enois-node2` | stack `enois-prod-backend` | 8081 |
| QA | `vmi935062` / docker-prod4 | container `enois-qa-backend` | 8105 |

Heap: `JAVA_TOOL_OPTIONS` com `MaxRAMPercentage=60` + `ExitOnOutOfMemoryError` (limite do container ≠ heap).

### Front (documentado)

- Imagem Harbor: `harbor.b7cloud.top/enois/frontend:<branch>-<sha>` (`NITRO_PRESET=node-server`).
- `VITE_API_BACKEND` embutido no build (`https://api.enois.ia.br/api` em prod).
- Domínios: `enois.ia.br` + espelho `isweee.com` (`VITE_SITE_DOMAINS`); no espelho a API é `api.isweee.com` (cookies por host).
- Nota: README ainda menciona preset Vercel para TanStack — **produção descrita não roda na Vercel**.

### Edge / Traefik

Strip `/api`; bloqueio de `/api/actuator` citado para `api.enois.ia.br` (e espelho). Config GitOps completa: **fora do acesso público completo**.

## URLs e ambientes conhecidos

| Papel | URL pública citada |
| --- | --- |
| App prod | `https://enois.ia.br` (+ espelho `isweee.com`) |
| API prod | `https://api.enois.ia.br/api` |
| App QA | `https://enois-qa.b7cloud.tech` |
| API QA | `https://enois-api-qa.b7cloud.tech/api` |
| CLI defaults | mesmos alvos prod/QA em `Config.kf` |

OAuth Google: callbacks da **API** (`…/api/auth/oauth/google/callback`) cadastrados no client — não só a tela `/auth/callback` do app.

## Sondas e diagnóstico

| Sonda | Uso |
| --- | --- |
| `GET /api/version` | Backend no ar / build |
| Actuator `health` | Saúde (métricas Prometheus **não** públicas) |
| Front: chunks HTML/JS | Deploy do app |
| CLI `/health` (Kof local) | `curl localhost:8081/health` |

Deploy falhou: log de CI + sondas; agentes não “consertam” pipeline com push forçado.

## Design system → consumidores

Release DS (tag) ≠ deploy Portainer. Depois do publish, o front recebe `ds-release` e o workflow `seguir-release-ds` commita o lock na `qa`. Em 11/12/2026 esse push passou a chegar de verdade na `qa`. Produção do front continua só com PR `qa` → `main`. Uma feature que precisa de versão ainda não pinada na `qa` faz o bump na própria branch.

## Desconhecido / parcial

- Credenciais Portainer/Harbor, secrets de cluster, GitOps privado.
- Quem roteia tráfego entre Java e `enois-backend-kof` em prod.
- Wiring completo app → Api-gateway ML.
- DNS `developers.enois.ia.br` (página pronta; CNAME citado como pendência em README front).
