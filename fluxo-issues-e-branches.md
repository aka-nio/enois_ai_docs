# Fluxo de issues e branches — Rede ÉNóis

Como abrir issues/features e nomear branches nos repositórios oficiais. Base: `CONTRIBUTING.md`, templates `.github/ISSUE_TEMPLATE/`, `docs/GITFLOW.md` (backend) e `AGENTS.md` de [enois-backend](https://github.com/Rede-ENois/enois-backend), [enois-frontend](https://github.com/Rede-ENois/enois-frontend) e [enois-design-system](https://github.com/Rede-ENois/enois-design-system). Lido em 29/11/2026 (America/Sao_Paulo).

**Não é documentação oficial da Rede-ENois** — material comunitário de colaboração (NIO / Project Enois). Em divergência, prevalecem CONTRIBUTING/AGENTS/GITFLOW dos repos.

Relacionados: [gitflow-e-ambientes.md](./gitflow-e-ambientes.md) (branches ↔ deploy), [padroes-codigo-e-contribuicao.md](./padroes-codigo-e-contribuicao.md) (lint, testes, IA).

## Onde abrir a issue

Abra no repositório da camada que muda. Confirme o lado antes de criar (templates do front/back pedem isso).

| Situação | Repo | Templates GitHub |
| --- | --- | --- |
| Tela, rota, store, texto de UI, orquestração | [Rede-ENois/enois-frontend](https://github.com/Rede-ENois/enois-frontend) | Sim — `bug` / `enhancement` |
| Endpoint, regra, job, migração, auth | [Rede-ENois/enois-backend](https://github.com/Rede-ENois/enois-backend) | Sim — `bug` / `enhancement` |
| View, token, tema, componente do pacote | [Rede-ENois/enois-design-system](https://github.com/Rede-ENois/enois-design-system) | **Não** há `ISSUE_TEMPLATE` no clone lido; issue livre + plano |
| Falha de **segurança** | Não abra issue pública | Canal em `SECURITY.md` de cada repo (`contact_links` apontam para a policy) |

`blank_issues_enabled: false` no front e no backend: só pelos formulários (ou links de contato). Issue de feature **exige plano de implementação e como será provado** — a PR referencia essa issue. Trabalho sem origem rastreável não entra (CONTRIBUTING/AGENTS dos três repos).

### Labels dos templates (front e backend)

| Tipo no formulário | Label aplicada |
| --- | --- |
| Relatar um problema | `bug` |
| Sugerir uma melhoria | `enhancement` |

Outras labels de qualificação (selos de contribuição etc.) são do fluxo de mantenedores — ver `docs/CONTRIBUTION_SEALS.md` no backend e [tag-contribuinte.md](./tag-contribuinte.md).

### O que cada template pede (resumo)

**Bug (front):** o que aconteceu; passos; URL da tela (opcional); ambiente (opcional); console sem PII (opcional).

**Bug (backend):** o que aconteceu (req/res sem token); passos; endpoint/módulo (opcional); log sem PII (opcional); onde (H2 / local / produção).

**Feature (ambos):** problema (situação de quem usa); proposta; plano de implementação; como será provado. Backend opcional: impacto em dados/migrações/contrato. Front opcional: alternativas; plano cita view no DS vs container no front.

## Feature vs bugfix — nomes

| Intenção | Issue | Branch | Título de PR (convencional) |
| --- | --- | --- | --- |
| Funcionalidade / melhoria | template “Sugerir uma melhoria” → label `enhancement` | `feat/<assunto>` | `feat(...): …` |
| Correção | template “Relatar um problema” → label `bug` | `fix/<assunto>` | `fix(...): …` |
| Urgência em produção | (coordenar com mantenedores) | `hotfix/<assunto>` a partir de `main` | conforme o caso |
| Manutenção / docs / CI / deps | conforme o repo | `chore/<assunto>` (front/DS) | `chore(...): …` |
| Refactor sem mudança de comportamento | — | `refactor/<assunto>` (front/DS) | `refactor(...): …` |

- Assunto da branch: **curto, kebab-case**.
- DS: código, commits e nomes de branch em **inglês**; copy de usuário em pt-BR.
- Front: templates de PR `feature.md` / `fix.md` / `chore.md` (`?template=…` ou `gh pr create --template …`).
- Backend: título convencional (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`); descrição pelo `pull_request_template.md`.
- **Uma feature por PR** — bugfix, refactor e feature não viajam juntos.

## Branches e base

Regra de ouro: **nada entra em produção sem passar por QA.** Fluxo: **feature → `qa` → `main`**.

| Branch | Papel |
| --- | --- |
| `main` | produção |
| `qa` | validação |
| `feat/*`, `fix/*`, `chore/*`, `refactor/*` | trabalho; sem deploy próprio |
| `hotfix/*` | urgência a partir de `main` |

1. Atualize e **parta de `qa`** (nunca de `main` no fluxo normal; nunca empilhe em outra feature não mergeada).
2. Rebase na `qa` antes do PR; sem merge de `main` para dentro da feature.
3. PR **para `qa`** (não para `main`).
4. CI verde + **1 aprovação** de quem **não** empurrou o código → merge (squash no fluxo backend documentado).
5. Validar no ambiente QA.
6. PR **`qa` → `main`**: **só mantenedores**; agentes/contribuidores não abrem essa PR.
7. Hotfix: branch de `main` → PR para `main` → depois PR do hotfix → `qa` (obrigatório).

**Desalinhamento no CONTRIBUTING do front (fato):** o passo 3 do “Fluxo via fork” mostra

```bash
git fetch upstream && git checkout -b feat/minha-mudanca upstream/main
```

e, no parágrafo seguinte, manda partir sempre de `upstream/qa`. **Autoritativo para agentes e para este guia:** `AGENTS.md` + GITFLOW → branch a partir de `origin/qa` / `upstream/qa` (nunca de `main` no fluxo normal; nunca empilhar em feature não mergeada).

### Comandos típicos (clone direto)

```bash
git fetch origin
git switch qa && git pull
git switch -c feat/minha-coisa   # ou fix/..., chore/..., refactor/...
# … implementar, checks locais …
git push -u origin HEAD
# abrir PR contra qa
```

### Comandos típicos (fork — front)

```bash
git remote add upstream git@github.com:Rede-ENois/enois-frontend.git   # uma vez
git fetch upstream
git switch -c feat/minha-coisa upstream/qa
# … push no fork; PR do fork → Rede-ENois/... base qa
```

O CONTRIBUTING do front documenta **contribuição via fork** como caminho padrão externo. Clone com write access (mantenedor/agente) usa o bloco “clone direto” acima.

**Rodar o front localmente** (token + proxy) não é escopo deste doc — ver [ambiente-dev-bugfixing.md](./ambiente-dev-bugfixing.md) / [modulos-e-ambiente-dev.md](./modulos-e-ambiente-dev.md); fonte: README + CONTRIBUTING do [enois-frontend](https://github.com/Rede-ENois/enois-frontend) (`export NODE_AUTH_TOKEN=…`, `npm install`, `npm run dev`, `BACKEND_TARGET` + backend com `context-path=/api`).

**Worktree:** CONTRIBUTING/AGENTS do front pedem worktree próprio se outra pessoa/agente compartilha a cópia (`npm install`/build em paralelo na mesma árvore corrompe).

## PR, CI e proibições

**Método:** PR é o único caminho para `qa` e `main` (exceto hotfix documentado). Sem push direto nessas branches.

**Antes de empurrar (por repo):**

| Repo | Checks locais documentados |
| --- | --- |
| Backend | `./mvnw -DskipTests compile`; testes do escopo / suíte quando couber |
| Front | `npm run lint && npm run typecheck && npm test && npm run build` (+ prova visual se mudar tela) |
| DS | `npm run lint && npm run typecheck && npm test && npm run build && npm run test:dist` (após rebase em `origin/qa`) |

CI da PR deve ficar verde; merge com CI vermelho ou conflito “no olho” é proibido (GITFLOW backend). Detalhe de esteira/deploy: [gitflow-e-ambientes.md](./gitflow-e-ambientes.md).

### O que agentes e contribuidores **não** fazem

Documentado nos `AGENTS.md` (e alinhado ao GITFLOW):

- Não fazer **merge** de PR (exceto app `kof-agent-worker` com CI verde e sem `CHANGES_REQUESTED`).
- **Não dar push em `qa` nem em `main`** (dispara deploy).
- Não abrir PR de feature para `main`; não abrir `qa` → `main`.
- Não force-push em branch alheia; não empurrar trabalho de outra pessoa.
- Não subir tag / `npm publish` / disparar workflow de deploy na mão (DS: release é ação de mantenedor).
- Não reverter trabalho alheio sem decisão escrita de mantenedor.
- Não colocar segredo, token, `.env` preenchido ou dado pessoal em issue/PR/commit.
- Em correção de segurança: mensagem pública neutra (sem detalhar a falha).
- **Não** adicionar `Co-authored-by: Cursor` / `cursoragent` / trailers Cursor no commit.

IA: marcar o checkbox do template; **nunca** `Co-authored-by: Cursor`, `cursoragent`, nem qualquer trailer de bot Cursor / “Generated with” no commit (regra NIO para `aka-nio/enois_ai_docs` e clones Rede-ENois).


## Alinhamento com CONTRIBUTING (por repo)

| Tópico | Nosso doc | Fonte | Gap? |
| --- | --- | --- | --- |
| Base da branch = `qa`; PR → `qa` | Sim | Backend GITFLOW; Front/DS AGENTS + CONTRIBUTING (parágrafo qa) | Front CONTRIBUTING ainda mostra comando `upstream/main` — ver nota acima |
| Prefixos `feat/` `fix/` `chore/` `refactor/` | Sim | Front CONTRIBUTING; DS/Backend equivalentes | — |
| Issue com plano + PR referencia issue | Sim | Seis regras de PR nos três CONTRIBUTING | — |
| Templates issue `bug` / `enhancement` | Front + backend | `.github/ISSUE_TEMPLATE/` | DS **sem** ISSUE_TEMPLATE no clone |
| Templates PR front `feature`/`fix`/`chore` | Sim | Front CONTRIBUTING | — |
| Sem push `qa`/`main`; sem merge por agente | Sim | AGENTS | — |
| Fork como caminho externo (front) | Comandos “fork” | Front CONTRIBUTING § Fluxo via fork | Destacamos clone direto primeiro (uso com write access) |
| `NODE_AUTH_TOKEN` / `BACKEND_TARGET` | Só ponteiro | Front CONTRIBUTING + README | Detalhe nos docs de ambiente |

## Exemplos curtos

**1. Bug de tela (front)**  
Issue em `enois-frontend` → template “Relatar um problema” (label `bug`) → branch `fix/feed-scroll-mobile` a partir de `qa` → PR para `qa` com template `fix.md`, referenciando a issue → CI + 1 aprovação → validar QA → mantenedor promove `qa` → `main`.

**2. Feature de API (backend)**  
Issue em `enois-backend` → “Sugerir uma melhoria” (label `enhancement`) com plano e prova → branch `feat/selos-lista` de `qa` → PR para `qa` → checks Maven + revisão → QA → promoção por mantenedor.

**3. Novo componente (DS)**  
Issue em `enois-design-system` (sem template formal; incluir plano + prova) → branch `feat/empty-state` de `qa` → PR para `qa` → lint/typecheck/test/build/test:dist → release/`chore(release)` e bump no front ficam com mantenedores/fluxo de release.

**4. Hotfix**  
`hotfix/login-500` a partir de `main` → PR para `main` → depois PR do mesmo fix para `qa`.
