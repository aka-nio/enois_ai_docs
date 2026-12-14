# Design system como contrato — Rede ÉNóis

Pacote `@rede-enois/design-system` ([enois-design-system](https://github.com/Rede-ENois/enois-design-system)), consumido por [enois-frontend](https://github.com/Rede-ENois/enois-frontend). Relido em 10/12/2026 (America/Sao_Paulo): tip DS `f4a0fb80` = **0.49.8**; front `package.json` pin **`^0.49.8`**. Estilo: [padroes-codigo-e-contribuicao.md](./padroes-codigo-e-contribuicao.md). Setup npm: [modulos-e-ambiente-dev.md](./modulos-e-ambiente-dev.md). HowTo: [howto/design-system.md](./howto/design-system.md).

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
| `@rede-enois/design-system/kof/*` | Runtime/sandbox KofScript publicados no pacote (`kof-runtime.mjs`, `pacote.json`, `kof-sandbox.html`) | — (assets de dist) |

Regra: **só importam para baixo** (`domain → patterns → ui`). Feature domain pode importar outra feature domain.

**KofScript (fato 0.49.x):** o interpretador oficial e o quadro sandboxed vivem em `src/patterns/html-frame/kof/`; o build copia para `dist/kof/…` e o `package.json` `exports` expõe esses arquivos. O front orquestra origem/CSP e pode espelhar o runtime em `public/kof/` (cópia byte a byte — não editar à mão no front).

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
8. Bump no front: só `package.json` + lock via `npm install @rede-enois/design-system@^X.Y.Z` — não regenerar o lock inteiro.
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
| Remover/renomear export ou prop; mudar significado/default | **major** + PR coordenada no front |
| Feature compatível | minor |
| Correção sem quebrar API | patch |
| Código em review para o front | `vX.Y.Z-rc.N` → dist-tag `next` |

**Fluxo de release (mantenedor):**

1. PR `chore(release): X.Y.Z` (só version + lock) → merge.
2. Tag `vX.Y.Z` → CI publica no GitHub Packages.
3. PR no front pinando a nova versão.
4. Agentes **não** pusham tag, não `npm publish`, não disparam publish na mão.
5. Não soltar um release por microfix se já houver `chore(release)` aberto — agregar.

## Checklist colaborador

- [ ] View no DS (ou variante), container no front
- [ ] Props/view model, sem DTO
- [ ] Tokens + AA + a11y + 390px
- [ ] Story + teste
- [ ] Semver consciente; consumidor atualizado no mesmo fluxo
- [ ] `test:dist` verde antes do push
