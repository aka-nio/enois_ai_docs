# Padrões de código e contribuição — Rede ÉNóis

Síntese dos `CONTRIBUTING.md` + `AGENTS.md` de [enois-backend](https://github.com/Rede-ENois/enois-backend), [enois-frontend](https://github.com/Rede-ENois/enois-frontend) e [enois-design-system](https://github.com/Rede-ENois/enois-design-system). Fonte relida em 21/12/2026 (America/Sao_Paulo): CONTRIBUTING/AGENTS do front e do DS **não** mudaram depois de 10/12; o que mudou foi código, pin e workflows. Setup local: [modulos-e-ambiente-dev.md](./modulos-e-ambiente-dev.md). Branches: [gitflow-e-ambientes.md](./gitflow-e-ambientes.md). Issues/branches: [fluxo-issues-e-branches.md](./fluxo-issues-e-branches.md). HowTo: [howto/](./howto/README.md).

## Princípios comuns (casa)

1. **Uma feature por PR** — bugfix, refactor e feature não viajam juntos; mire em ~400 linhas alteradas (fora lockfile/gerado/assets).
2. **Issue com plano** — PR referencia origem rastreável; trabalho sem origem não entra.
3. **Prova, não promessa** — teste/lint/build executados; descreva na PR o que rodou e o que viu na tela.
4. **Zero slop** — sem comentário narrando o óbvio, sem scaffolding em massa, sem dependência nova sem justificativa, sem refatoração “já que eu estava aqui”.
5. **IA ok com regras** — marque o checkbox do template; **nunca** acrescente `Co-authored-by: Cursor` / `cursoragent` / trailers de bot Cursor (nem “Generated with”); quem submete responde por cada linha; merge exige aprovação de quem não empurrou. (Regra NIO também em `aka-nio/enois_ai_docs`.)
6. **Segurança pública** — commit/PR dizem *o que* mudou, nunca *como* uma falha foi corrigida; sem segredo, PII ou `.env` preenchido.
7. **Design system é contrato** — ver [design-system-contrato.md](./design-system-contrato.md).
8. **Autorização no backend** — a tela pede; o servidor decide (limites, propriedade, permissão).

## Onde cada código mora

| Camada | Repo | Faz | Não faz |
| --- | --- | --- | --- |
| Domínio / regras | `enois-backend` | Hexagonal, auth, escrita, migrações | UI |
| Orquestração | `enois-frontend` | Rotas, queries, mutations, stores, mapear DTO → view model, `texts.ts` | Markup/layout novo; reimplementar DS |
| Desenho | `enois-design-system` | Tokens, `ui` / `patterns` / `domain`, stories, view models | Fetch, rota, store, DTO de API |
| CLI | `enois-cli` | TUI Kof no mesmo contrato HTTP | Inventar endpoints |

## Backend (Java / Spring)

**Antes da PR:** `./mvnw -DskipTests compile`; testes do escopo (`./mvnw -Dtest=…`); suíte quando o escopo pedir. Worktree separado se outra pessoa/agente compartilha o mesmo `target/`.

**Layout:** pacote por funcionalidade — `domain/` → `application/` (+ `port/out`) → `adapters/in/web` e `adapters/out/*`. Detalhe: [arquitetura-e-design-patterns.md](./arquitetura-e-design-patterns.md).

**Regras que quebram a casa:**

- Escrita: `currentUserResolver.resolve(...)` (lança sem sessão). Leitura pública: `viewerId` tolerante.
- Escritas com `Idempotency-Key` + hash; erro via `ApiException(status, "CODIGO", "mensagem em português")`.
- Migração Flyway aditiva, número novo, charset/collation explícitos; **não editar** migração já aplicada.
- Contadores e hot rows: ver `docs/CONCURRENCY.md` do backend (UPDATE relativo, lock pai antes do filho).
- Idioma do código/docs/mensagens: português (como o resto do repo).
- Tamanho: alvo ≤500 linhas/classe; ≥600 bloqueia merge.

**Gates Q0–Q7** (AGENTS): causa-raiz + teste que falha no código antigo; compile verde; casos-limite; sem stub/`TODO` fingindo conclusão; erro explícito com código próprio.

## Frontend (React / TanStack)

**Antes da PR:** `npm run lint && npm run typecheck && npm test && npm run build`. Mudança na tela: olhar 390px e desktop, claro/escuro, e descrever na PR.

**Lint que bloqueia (CI + pre-commit):**

| Regra | Efeito |
| --- | --- |
| `local/no-front-markup` | Sem HTML cru / `className` / `style` em `src/**/*.tsx` — só compor DS |
| `local/type-boundaries` | Um tipo por arquivo em `src/types/**` |
| `local/jsx-content-spacing` | Irmãos com conteúdo separados por linha em branco |
| Sem `eslint-disable` / `@ts-ignore` / `as any` novo | `noInlineConfig`; corrija a regra ou o código |
| Supressões legadas | `eslint-suppressions.json` só diminui (`--prune-suppressions`); baseline recusa arquivo novo e troca de dívida (Dez/2026) |
| Sem cor hex solta; sem `console.log`/`debug`; storage só via `src/stores/` | — |
| Import só pelos entrypoints do DS | nunca `@rede-enois/design-system/dist/...` |
| Artefatos Kof espelhados | `public/kof/*` (runtime, `pacote.json`, sandbox) é cópia do pacote — fora do lint. O CI confere os três no pacote instalado |

**Stack observada (21/12/2026, `package.json` do front `main`):** Node `>=22.12`; React `^19.3.1`; TanStack Router `1.171.0` / Start `1.170.1`; Vite `^8.4.0`; Tailwind 4; Vitest `^5.1.2`; `@rede-enois/design-system` **`^0.52.5`** (`qa`: **`^0.52.6`**).

**Convenções:** texto de tela em `src/texts.ts`; comentário explica *porquê*; prettier 100 colunas / aspas duplas — rode só nos arquivos tocados; rota mãe precisa de `<Outlet/>` quando a filha casa.

**Cliente OpenAPI/Orval:** `npm run generate:api` exige documento real com paths; hoje o backend **não** publica OpenAPI útil — ver [contrato-api.md](./contrato-api.md).

## Design system

**Antes da PR:** `npm run lint && npm run typecheck && npm test && npm run build && npm run test:dist` (+ `test:eslint-rules` / `build-storybook` se mexeu nisso). Comportamento novo: `npm pack` + instalar o `.tgz` no front e typecheck/lint/testar.

**Regras:** camadas `domain → patterns → ui` (só importam para baixo); sem fetch/rota/store/`@tanstack`/`zustand`/`@/`; view models, não DTOs; copy fixa via `useMessages()`; tokens, não hex/`px`/`!important`; story + teste por view exportada; código/commits/branch em **inglês**, copy de usuário em pt-BR.

**Release:** o caminho observado é o workflow **Release automatica** depois do merge na `main` (versão, tag, publish, aviso ao front). AGENTS ainda descreve tag de mantenedor. Agente não dá `npm publish` nem push de tag. Prerelease `-rc` continua na dist-tag `next`.

## Commits e templates

- Imperativo + escopo: `feat(selos): …`, `fix(blog): …`.
- Corpo: o que estava errado e o que muda (não narrar o diff).
- Migração no mesmo commit que a usa (backend), com número no corpo.
- Front: template `feature.md` / `fix.md` / `chore.md` conforme o tipo.
- Selos de contribuição (org): ver `docs/CONTRIBUTION_SEALS.md` do backend e <https://enois.ia.br/selos>.

## Checklist rápido por repo

| | Backend | Front | DS |
| --- | --- | --- | --- |
| Branch base | `qa` | `qa` | `qa` |
| PR alvo | `qa` | `qa` | `qa` |
| Checks | compile + testes | lint + tsc + vitest + build | lint + tsc + test + build + test:dist |
| Extra | Flyway OK; MariaDB se schema | prova visual 390px/desktop | story + contraste AA |

## Docs mortas / desalinhamentos

- Front `CONTRIBUTING` (Dez/2026) já manda `upstream/qa` no fluxo via fork — alinhado ao AGENTS/GITFLOW.
- Backend README ainda cita Swagger em `:8081` — contrato vivo em [contrato-api.md](./contrato-api.md).
- `FRONTEND_INTEGRATION.md` tem exemplos com `localStorage`/`X-User-Id` — históricos; preferir `api-client.ts`.
- README do front ainda lista “Pendências” históricas (infra/produto); tratar como backlog, não como estado atual de cada item.
