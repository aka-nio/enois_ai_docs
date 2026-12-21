# HowTo — enois-design-system

Setup e contribuição no [Rede-ENois/enois-design-system](https://github.com/Rede-ENois/enois-design-system) (`@rede-enois/design-system`). Fontes: README + CONTRIBUTING + AGENTS (relidos em 21/12/2026, America/Sao_Paulo). Versão tip observada na `main`: **0.52.6** (tag `v0.52.6`). A `qa` ainda está em **0.52.5**. Node continua **`>=22.12`**. Branch de feature continua saindo da **`qa`**; PR continua para **`qa`**.

Índice HowTo: [README.md](./README.md).

## O que você faz neste repo

- Tokens, temas, `ui` / `patterns` / `domain`
- View models, microcopy padrão (`useMessages`), stories e testes de view
- Assets KofScript: o build monta `kof/` na raiz do pacote **e** `dist/kof/` (os `exports` apontam para `dist/kof/*`). O `files` do `package.json` inclui `kof`. O front copia a pasta `kof/` da raiz.

**Não** buscar API, navegar, ler store Zustand/TanStack, nem importar DTO do backend.

## Setup local

```mermaid
flowchart LR
  A["clone / fork"] --> B["npm ci"]
  B --> C["npm run storybook"]
  C --> D["http://localhost:6006"]
```

```bash
git clone git@github.com:Rede-ENois/enois-design-system.git
cd enois-design-system
npm ci
npm run storybook        # galeria em :6006
```

**Requisitos:** Node.js `>=22.12`. Código/commits/branches em **inglês**; copy de usuário em pt-BR.

## Começar um trabalho

```bash
git fetch origin
git switch qa && git pull
git switch -c feat/minha-view   # inglês, kebab-case
```

Antes do push (árvore final, rebase em `origin/qa`):

```bash
npm run lint && npm run typecheck && npm test && npm run build && npm run test:dist
```

- Mudou lint: `npm run test:eslint-rules`
- Mudou stories: `npm run build-storybook`
- Mudou comportamento: `npm run build && npm pack` → instalar o `.tgz` num worktree do front e rodar typecheck/lint/test + olhar a tela

PR **para `qa`**, um assunto, issue com plano, story + teste por view exportada. Sem merge / tag / `npm publish` por agente.

## Camadas (lembrete)

```mermaid
flowchart TB
  ui["ui"] --> patterns["patterns"]
  patterns --> domain["domain"]
  styles["styles.css"] -.-> ui
```

Só importam **para baixo**. Detalhe: [design-system-contrato.md](../design-system-contrato.md).

## Release → bump no front

```mermaid
sequenceDiagram
  participant Dev as Contribuidor
  participant DS as enois-design-system
  participant M as Mantenedor
  participant Front as enois-frontend

  Dev->>DS: PR feat/fix → qa
  M->>DS: promote qa → main
  DS->>DS: Release automatica (versão + tag)
  DS->>Front: aviso ds-release
  Front->>Front: lock na qa (seguir-release-ds)
  M->>Front: PR qa → main
```

O código observado (workflow `release.yml`, desde 24/11/2026) é este:

1. Merge na `main` do DS dispara **Release automatica**. O workflow escolhe a próxima versão, commita `chore(release): X.Y.Z [skip release]`, cria a tag `vX.Y.Z` e avisa o front.
2. O contador anda em patch até `.9` e então abre a próxima minor (`0.52.9` → `0.53.0`). Uma quebra de prop recente saiu como **0.52.2**, não como major.
3. O front recebe `ds-release`, espera o pacote aparecer no registry e commita o lock na `qa`. Em 11/12/2026 isso passou a chegar de verdade na `qa`.
4. Agente **não** empurra tag, **não** dá `npm publish` e **não** dispara publish na mão.

README e AGENTS do DS ainda descrevem o caminho antigo (PR `chore(release)` e tag de mantenedor). Em divergência, o código dos workflows vale. Prerelease `-rc.N` continua na dist-tag `next`.

Numa branch de feature do front, o bump manual continua `npm install @rede-enois/design-system@^X.Y.Z` — não regenerar o lock inteiro à mão.

## Leitura complementar

- Catálogo: [design-system-catalogo.md](../design-system-catalogo.md)
- Componentes: [design-system-componentes.md](../design-system-componentes.md)
- Consumo no front: [design-system-uso-frontend.md](../design-system-uso-frontend.md)
- Issues/branches: [fluxo-issues-e-branches.md](../fluxo-issues-e-branches.md)
