# Design system como contrato — Rede ÉNóis

Pacote `@rede-enois/design-system` ([enois-design-system](https://github.com/Rede-ENois/enois-design-system)), consumido por [enois-frontend](https://github.com/Rede-ENois/enois-frontend). Relido em 21/12/2026 (America/Sao_Paulo): tip DS `6290dfa8` = **0.52.6**; front `main` pin **`^0.52.5`**; front `qa` pin **`^0.52.6`**. Estilo: [padroes-codigo-e-contribuicao.md](./padroes-codigo-e-contribuicao.md). Setup npm: [modulos-e-ambiente-dev.md](./modulos-e-ambiente-dev.md). HowTo: [howto/design-system.md](./howto/design-system.md).

Catálogo (camadas/theming): [design-system-catalogo.md](./design-system-catalogo.md).  
Componentes exportados: [design-system-componentes.md](./design-system-componentes.md).  
Uso concreto no front: [design-system-uso-frontend.md](./design-system-uso-frontend.md).

## Papel

> O DS **desenha**; o front **orquestra**.

Views, layout, estilo, view models, microcopy padrão, tokens e temas moram no pacote. Rotas, queries, mutations, stores, auth e mapeamento DTO → view model moram no front. UI nova no front com layout próprio = repositório errado.

## Camadas e entrypoints

| Entrypoint | Conteúdo | Importa de |
| --- | --- | --- |
| `@rede-enois/design-system/styles.css` | Tema, paletas, reset, CSS de componentes | — |
| `@rede-enois/design-system/ui` | Primitivos (button, dialog, input, toast…) | — |
| `@rede-enois/design-system/patterns` | Composições genéricas (layouts, infinite scroll, `html-frame`/Kof…) | `ui` |
| `@rede-enois/design-system/domain` | Views Énóis (post card, notificações, jogos, carteira/economia…) | `patterns`, `ui`, outros domain |
| `@rede-enois/design-system` | `EnoisProvider`, `useMessages`, tipos de messages | — |
| `@rede-enois/design-system/kof/*` | Runtime/sandbox KofScript (`kof-runtime.mjs`, `pacote.json`, `kof-sandbox.html`); `exports` aponta para `dist/kof/*` | — |

Regra: **só importam para baixo** (`domain → patterns → ui`). Feature domain pode importar outra feature domain.

**KofScript (fato 0.52.x):** o interpretador e o quadro sandboxed vivem em `src/patterns/html-frame/kof/`. O build (`scripts/montar-kof-dist.mjs`) escreve a pasta `kof/` na **raiz do pacote** e também em `dist/kof/`. O `files` do tarball é `["dist","kof"]`. O front copia a pasta `kof/` do pacote instalado para `public/kof` antes do `vite build` (Dockerfile). O CI do front confere os três arquivos e o SHA do runtime (`scripts/check-kof-publico.mjs`). A cópia é byte a byte — não editar à mão no front. O doc `docs/kofscript-paginas.md` ainda diz que o tarball leva só `dist`; o `package.json` do pacote é o fato atual.

## Regras de consumo (front)

1. Compor pelo entrypoint público — nunca `@rede-enois/design-system/dist/...`.
2. Não reimplementar componente que o DS já tem; falta → PR no DS + bump de versão.
3. Só tokens de tema — sem hex solto, `px` arbitrário, `!important` para vencer o tema, `style=` de layout de emergência.
4. Peers: React 19, `react-dom`, `lucide-react`, Tailwind 4 — **uma** cópia compartilhada.
5. App stylesheet:

```css
@import "tailwindcss";
@import "@rede-enois/design-system/styles.css";
```

6. Provider opcional (`EnoisProvider`); sem ele valem defaults pt-BR.
7. Dados entram por props; ações saem por callbacks; hrefs e URLs de mídia vêm do app (`AppLink`, `useAdapters().resolveMediaUrl`).
8. Bump na `qa` do front: o workflow `seguir-release-ds` instala a versão publicada e commita só `package.json` + lock. Numa branch de feature, o mesmo par sai de `npm install @rede-enois/design-system@^X.Y.Z` — não regenerar o lock inteiro.
9. Código DS ainda em review: instalar `-rc` da dist-tag `next`; trocar pela versão final antes do merge.

## Regras de produção (dentro do DS)

| Tema | Contrato |
| --- | --- |
| Dados | Sem fetch, rota, store, `@tanstack/*`, `zustand`, `@/`, DTO de backend |
| Tipos | `src/types/<layer>/<feature>/`, um por arquivo |
| Imports | Relativos terminando em `.js` (CI `test:dist` carrega `dist` em Node puro) |
| Copy | Conteúdo = prop; microcopy fixa = `useMessages()` + defaults registrados |
| Tema | Dado, não código — aguenta claro/escuro e temas shippados |
| Contraste | WCAG AA; componente novo com verificação numérica |
| A11y | botão/link reais, nome acessível, foco visível, teclado; decoração `aria-hidden` |
| Responsivo | 390px e desktop; filhos flex/grid com texto → `min-w-0` |
| Export | Via `index.ts` da pasta + entrypoint da camada |
| Idioma | Código/docs/commits em inglês; copy de usuário pt-BR |
| Tamanho | Alvo ≤500 linhas/arquivo; split por responsabilidade |

Lint local (views): `no-jsx-literal-text`, `style-only-css-vars`, sem hex (exceto ilustrações), sem `dangerouslySetInnerHTML` fora de `RichText` / `html-frame`. Supressões só diminuem.

## Migração front → DS

Guia canônico: `docs/component-migration.md` do DS.

| Tipo | Destino |
| --- | --- |
| Primitivo | `src/ui/` |
| Composição genérica | `src/patterns/` |
| View de feature Énóis | `src/domain/<feature>/` |
| Hook/efeito/provider de app | permanece no front |

**Puro:** copiar, imports `.js`, `useMessages` / `AppLink` / `resolveMediaUrl`, apagar no front.

**Acoplado a dados:** split view (DS) + container (front, mesmo path/export). View model tipado; container faz query/mutation e passa props/callbacks. Se o container for pass-through puro, importe o DS direto.

Stories: um `<feature>.stories.tsx` por pasta (loading/empty/error/texto longo). Validar no Storybook e, se comportamento muda, `npm pack` + instalar no front.

Linguagem visual: `docs/visual-language.md` — mudança de shell/tokens/post card/composer só com aval de mantenedor.

## Versionamento e GitHub Packages

**Registry:** `https://npm.pkg.github.com` via `.npmrc` + `NODE_AUTH_TOKEN` (`read:packages`). Pacote público **ainda exige token** — sem ele: `E401`.

**Semver = contrato público:**

| Mudança | Versão |
| --- | --- |
| Remover/renomear export ou prop; mudar significado/default | a regra escrita pede **major** + PR coordenada no front |
| Feature compatível | minor |
| Correção sem quebrar API | patch |
| Código em review para o front | `vX.Y.Z-rc.N` → dist-tag `next` |

Na prática, o workflow **Release automatica** só incrementa o contador (patch até `.9`, depois a próxima minor). A remoção de `hasMore` em `NotificationsPanel` saiu como **0.52.2**. Quem consome o pacote precisa olhar o contrato, não só o número.

**Fluxo de release observado:**

1. Promote `qa` → `main` no DS. O workflow `release.yml` commita `chore(release): X.Y.Z` e cria a tag `vX.Y.Z`.
2. A tag dispara o publish no GitHub Packages e o aviso `ds-release` ao front.
3. O front commita o lock na `qa`. Produção só com PR `qa` → `main`.
4. Agentes **não** pusham tag, não `npm publish`, não disparam publish na mão.
5. README/AGENTS do DS ainda descrevem tag de mantenedor. O código do workflow é o caminho que está rodando.

## Checklist colaborador

- [ ] View no DS (ou variante), container no front
- [ ] Props/view model, sem DTO
- [ ] Tokens + AA + a11y + 390px
- [ ] Story + teste
- [ ] Semver consciente; consumidor atualizado no mesmo fluxo
- [ ] `test:dist` verde antes do push
