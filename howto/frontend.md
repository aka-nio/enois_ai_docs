# HowTo — enois-frontend

Setup e contribuição no [Rede-ENois/enois-frontend](https://github.com/Rede-ENois/enois-frontend). Fontes: README + CONTRIBUTING + AGENTS (relidos em 21/12/2026, America/Sao_Paulo). Pin observado do DS: **`@rede-enois/design-system` `^0.52.5`** na `main`; na `qa` o pin já é **`^0.52.6`**. Node continua **`>=22.12`**. Base de branch continua **`upstream/qa`**; PR continua para **`qa`**.

Índice HowTo: [README.md](./README.md).

## O que você faz neste repo

- Rotas, loaders, auth, TanStack Query, stores, `src/texts.ts`
- Mapear resposta da API → view model do DS
- Containers que passam props/callbacks para views do pacote

**Não** desenhar painel/modal/página com markup próprio — isso nasce no design system.

## Setup local

```mermaid
flowchart LR
  A["1. Fork + clone"] --> B["2. remote upstream"]
  B --> C["3. NODE_AUTH_TOKEN"]
  C --> D["4. npm install"]
  D --> E["5. backend + BACKEND_TARGET"]
  E --> F["6. npm run dev"]
```

### Passo a passo

1. **Fork** `Rede-ENois/enois-frontend` e clone o seu fork (ou clone com write access, se tiver).
2. Remote do original (uma vez):

```bash
git remote add upstream git@github.com:Rede-ENois/enois-frontend.git
```

3. **Token GitHub Packages** (`read:packages`) — sem isso o `npm install` falha com `E401`:

```bash
export NODE_AUTH_TOKEN=ghp_seu_token
# ou: gh auth refresh -s read:packages && export NODE_AUTH_TOKEN=$(gh auth token)
```

4. Instalar e rodar o front:

```bash
npm install
npm run dev
```

O quadro do KofScript busca `/kof/kof-runtime.mjs`, `/kof/pacote.json` e `/kof/kof-sandbox.html` na origem do app. A imagem Docker copia a pasta `kof/` do pacote instalado para `public/kof` **antes** do `vite build`. No clone da `main`, o git hoje tem só os dois primeiros arquivos em `public/kof`; o `kof-sandbox.html` não está commitado. O README oficial não descreve um passo extra de cópia no `npm run dev`. Conferência local do pacote instalado:

```bash
node scripts/check-kof-publico.mjs
```

URL tipica: `http://localhost:8080` (veja o terminal do Vite).

5. **Backend local** (quase tudo precisa da API):

```bash
# no repositório enois-backend
./mvnw spring-boot:run -Dspring-boot.run.arguments="--server.port=8081 --server.servlet.context-path=/api"

# no front
BACKEND_TARGET=http://localhost:8081 npm run dev
```

Sem `context-path=/api` o proxy devolve 404. Cookies de sessão em `http://localhost` funcionam; em IP de rede use profile `dev` no backend (`cookie-secure=false`).

**Requisitos:** Node.js `>=22.12`, npm.

## Começar um trabalho

```mermaid
flowchart TB
  I["Issue com plano"] --> B["Branch de upstream/qa"]
  B --> C["Implementar um escopo"]
  C --> T["lint + typecheck + test + build"]
  T --> P["PR para qa"]
  P --> R["Revisão / CI"]
```

```bash
git fetch upstream
git checkout -b feat/minha-mudanca upstream/qa   # ou fix/… chore/… refactor/…
# … código …
npm run lint && npm run typecheck && npm test && npm run build
git push -u origin HEAD
# abrir PR contra qa (templates feature.md / fix.md / chore.md)
```

- Cite a issue (`Closes #…`).
- Uma feature por PR; mire em ~400 linhas (fora lock/gerado).
- Mudou tela: descreva 390px + desktop, claro/escuro.
- IA: só o checkbox do template — **sem** `Co-authored-by` / trailers Cursor.
- **Nunca** push em `qa`/`main`, merge de PR, ou PR `qa` → `main` (exceto regras de mantenedor / `kof-agent-worker`).

## Bump do design system

Na `qa`, o workflow `seguir-release-ds.yml` instala sozinho a versão que o DS acabou de publicar e commita o lock (`chore(deps): design system X.Y.Z [skip relock]`). O lock só chega na `qa` depois do conserto de 11/12/2026 (o checkout ficava em detached HEAD e o push virava no-op). Produção continua só pelo PR `qa` → `main`.

Numa branch de feature, quando você precisa de uma versão que a `qa` ainda não tem:

```bash
npm install @rede-enois/design-system@^X.Y.Z
```

Esse bump muda **só** `package.json` + `package-lock.json`. Código do DS ainda em review: use `-rc` da dist-tag `next` e troque pela final antes do merge. Fluxo completo: [design-system.md](./design-system.md#release--bump-no-front).

## Checks e docs oficiais

| Comando | Quando |
| --- | --- |
| `npm run lint` / `typecheck` / `test` / `build` | Antes de todo push |
| `npm run test:eslint-rules` | Se mudou regra de lint |
| `npm run test:scripts` | O CI do PR roda isto (baseline de lint + teste do check do Kof) |
| `node scripts/check-kof-publico.mjs` | O CI do PR confere os três estáticos do pacote instalado |
| Prova no browser | Se a pessoa vê a mudança |

Detalhe longo: [ambiente-dev-bugfixing.md](../ambiente-dev-bugfixing.md), [design-system-uso-frontend.md](../design-system-uso-frontend.md), [fluxo-issues-e-branches.md](../fluxo-issues-e-branches.md).
