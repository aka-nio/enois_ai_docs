# HowTo — enois-design-system

Setup e contribuição no [Rede-ENois/enois-design-system](https://github.com/Rede-ENois/enois-design-system) (`@rede-enois/design-system`). Fontes: README + CONTRIBUTING + AGENTS (relidos em 10/12/2026, America/Sao_Paulo). Versão tip observada: **0.49.8**.

Índice HowTo: [README.md](./README.md).

## O que você faz neste repo

- Tokens, temas, `ui` / `patterns` / `domain`
- View models, microcopy padrão (`useMessages`), stories e testes de view
- Assets KofScript publicados em `dist/kof/*` (quando a feature toca o quadro)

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
  M->>DS: merge + chore(release) X.Y.Z
  M->>DS: tag vX.Y.Z (CI publica Packages)
  Dev->>Front: npm install @rede-enois/design-system@^X.Y.Z
  Dev->>Front: PR bump (só package.json + lock) → qa
```

1. Agente/contribuidor prepara código e, se pedido, PR `chore(release): X.Y.Z` (só version + lock).
2. Mantenedor faz merge e **tag** `vX.Y.Z` (ou `vX.Y.Z-rc.N` → dist-tag `next`).
3. No front: bump com `npm install @rede-enois/design-system@^X.Y.Z` — não regenerar o lock inteiro à mão.

Semver: remover/renomear export ou mudar significado de prop = **major** + PR coordenada no front.

## Leitura complementar

- Catálogo: [design-system-catalogo.md](../design-system-catalogo.md)
- Componentes: [design-system-componentes.md](../design-system-componentes.md)
- Consumo no front: [design-system-uso-frontend.md](../design-system-uso-frontend.md)
- Issues/branches: [fluxo-issues-e-branches.md](../fluxo-issues-e-branches.md)
