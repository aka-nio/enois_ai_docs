# Catálogo do design system — `@rede-enois/design-system`

Visão geral do pacote [enois-design-system](https://github.com/Rede-ENois/enois-design-system), consumido por [enois-frontend](https://github.com/Rede-ENois/enois-frontend).

Leitura: 21/12/2026 (America/Sao_Paulo).  
Fontes: `main` do DS em `6290dfa812affc26265fb4d90b02d21179c367c9` (`package.json` **0.52.6**); front `main` `1f9298023db620aa9a6556de11261c9175f3f29a` (dep **`^0.52.5`**). Front `qa` já pinava **`^0.52.6`**. DS `qa` ainda era **0.52.5**.

Contrato de consumo/semver: [design-system-contrato.md](./design-system-contrato.md).  
Componentes: [design-system-componentes.md](./design-system-componentes.md).  
Uso no front: [design-system-uso-frontend.md](./design-system-uso-frontend.md).

## Papel

> O DS **desenha**; o front **orquestra**.

No pacote: views, layout, estilo, view models, microcopy padrão (pt-BR), tokens e temas.  
No front: rotas, queries, mutations, stores, auth e mapeamento DTO → view model.

## Camadas

Cada camada tem entrypoint próprio e **só importa para baixo** (`domain → patterns → ui`). Feature domain pode importar outra feature domain.

```mermaid
flowchart TB
  styles["styles.css<br/>tokens / tema / CSS de componentes"]
  ui["ui<br/>primitivos"]
  patterns["patterns<br/>composições genéricas"]
  domain["domain<br/>views ÉNóis"]
  root["@rede-enois/design-system<br/>EnoisProvider / messages / adapters / cn"]
  styles --> ui
  ui --> patterns
  patterns --> domain
  root -.-> ui
  root -.-> patterns
  root -.-> domain
```

| Entrypoint | Conteúdo | Status (README do DS) |
| --- | --- | --- |
| `@rede-enois/design-system/styles.css` | Tema Tailwind v4, paletas claro/escuro, reset, utilitários e CSS que os componentes usam | shipped |
| `@rede-enois/design-system/ui` | Primitivos (button, dialog, input, toast…) | shipped |
| `@rede-enois/design-system/patterns` | Composições genéricas (shell, infinite scroll, editores, `html-frame`/Kof…) | shipped |
| `@rede-enois/design-system/domain` | Views de produto (post, perfil, jogos, vagas, carteira/economia…) | shipped |
| `@rede-enois/design-system` | `EnoisProvider`, `useMessages`, `useAdapters`, `cn`, tipos de messages/adapters | shipped |
| `@rede-enois/design-system/kof/kof-runtime.mjs` | Runtime KofScript (arquivo ESM) | shipped |
| `@rede-enois/design-system/kof/pacote.json` | Manifesto do pacote Kof (versão + SHA-256 do runtime) | shipped |
| `@rede-enois/design-system/kof/kof-sandbox.html` | Sandbox HTML do quadro, com CSP já escrita no build | shipped |

`package.json` `exports` (fato 0.52.6): `.`, `./ui`, `./patterns`, `./domain`, `./styles.css`, `./kof/kof-runtime.mjs`, `./kof/pacote.json`, `./kof/kof-sandbox.html` — os três Kof apontam para `dist/kof/*`. O tarball também inclui a pasta `kof/` na raiz (`files`: `dist` e `kof`). Tipos em `dist/*.d.ts` para as camadas React.

## Instalação

Registry GitHub Packages — token com `read:packages` **mesmo para pacote público** (senão `E401`).

`.npmrc`:

```
@rede-enois:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}
```

```bash
export NODE_AUTH_TOKEN=…   # GitHub PAT read:packages
npm install @rede-enois/design-system
```

**Peers** (app fornece uma cópia compartilhada): `react` ^19, `react-dom` ^19, `lucide-react` ^1, `tailwindcss` ^4.  
**Engines:** Node `>=22.12.0`.  
**Licença:** GPL-3.0-only (igual ao front).

Dependências internas relevantes (não peers): Radix (avatar, dialog, label, popover, slot, switch, tabs), `class-variance-authority`, `clsx`, `tailwind-merge`, `tw-animate-css`, `qrcode`, `react-easy-crop`.

Stylesheet do app (padrão canônico):

```css
@import "tailwindcss";
@import "@rede-enois/design-system/styles.css";
```

No front real (`src/styles.css`): `@import "tailwindcss" source(none);` + `@source "../src";` + o import do DS — o pacote em si faz `@source "./"` para o Tailwind do app varrer as classes do DS.

## Provider e adapters

`EnoisProvider` é **opcional**; sem ele valem defaults pt-BR e adapters “plain” (link `<a>`, URLs inalteradas).

Props (`EnoisProviderProps`): `Partial<Adapters>` + `messages?` + `revealSensitiveMedia?` + `children`.

| Adapter | Função |
| --- | --- |
| `Link` | Navegação in-app (`AppLink`); default: `<a>` |
| `resolveMediaUrl` | Path de mídia → URL carregável |
| `resolveMediaOriginalUrl` | URL do arquivo original (vídeo/áudio sem transform CDN) |
| `isOwnMediaUrl` | Se a URL é mídia própria (inline vs link no RichText) |
| `appPathOf` | Se o link é página do app → path interno; senão `null` |

Hooks do root: `useMessages()`, `useAdapters()`, utilitário `cn()`.

## Tokens e theming

Linguagem visual documentada em `docs/visual-language.md` do DS (“Boteco”): superfícies quentes, cantos suaves, identidade escuro + violeta + Manrope.

### Tokens base (`src/styles.css`)

- `@theme inline` mapeia CSS vars para cores Tailwind (`--color-primary`, `--color-surface-card`, raios, sombras…).
- `:root` (claro) e `.dark` (escuro) definem a paleta shippada.
- Exemplos claros: `--background: #f7f4fb`, `--primary: #6746f5`, `--radius: 1rem`, `--surface-card`, `--lamp`, `--shadow-table` / `--shadow-float`.
- Escuro: ground aubergine (`--background` quente, não azul-preto); cards com `--shadow-table` (inset + sombra).
- Modos econômicos: `html[data-lite]` e `html[data-batata]` cortam animação/sombra/gradiente (regras no mesmo CSS).

### Contornos semânticos

| Forma | Significa | Componente |
| --- | --- | --- |
| Círculo | pessoa | `UserAvatar` (domain) |
| Squircle (“mesa”) na cor do lugar | comunidade | `CommunityMark` (ui) |
| Ticket com entalhes | evento | `EventTicket` (ui) |

### Sinais (`Signal`, ui)

`count` (pill), `messages` (balão), `new` (ponto), `today` (tag âmbar “hoje”). Sem blink. Contraste AA coberta por testes no DS.

### Temas da galeria

Tema é **dado**, não componente: `THEME_COLLECTIONS` / presets em `src/lib/theme/` (exportados via `domain/appearance`). Motor `palette(spec)` + CSS escopado `html:root[data-theme="id"]`. Categorias (`ThemeCategory`): `casa`, `retro`, `web2000`, `jogos`, `maquinas`, `papel`.

Vitrine de perfil (`ProfileLook` / `ProfileThemeScope`): tema do perfil pode diferir do tema de navegação; CSS no container, não em `html:root`.

**Desconhecido / fora do escopo desta leitura:** inventário completo de cada coleção da galeria e contraste numérico por tema — ver testes `theme-collections*.test.ts` e `card-themes.test.ts` no DS.

## Regras (AGENTS / CONTRIBUTING)

Resumo do contrato operacional; detalhes e semver em [design-system-contrato.md](./design-system-contrato.md).

**Fazer**

- Compor só pelos entrypoints públicos.
- Dados por props; ações por callbacks; hrefs e mídia via adapters.
- Tokens de tema; contraste WCAG AA; a11y (botão/link reais, foco, teclado).
- Views ≤500 linhas/arquivo (alvo); story + teste por feature exportada.
- Microcopy fixa via `useMessages()`; conteúdo (nomes, texto de post) é prop.

**Não fazer**

- Fetch, rota, store, DTO de backend, `@tanstack/*`, `zustand`, `@/` dentro do DS.
- Hex solto / `px` arbitrário / `!important` para vencer o tema / `style=` de layout de emergência.
- Import `@rede-enois/design-system/dist/...`.
- Mudar linguagem visual (shell, post card, composer, tokens) sem mantenedor.
- Quebrar API pública em patch/minor; publicar tag / `npm publish` (só mantenedor).

## Desenvolvimento no DS

```bash
npm ci
npm run storybook   # :6006
npm run lint && npm run typecheck && npm test && npm run build && npm run test:dist
```

Release observada: merge na `main` → workflow **Release automatica** commita `chore(release): X.Y.Z`, cria a tag `vX.Y.Z` e o CI publica no GitHub Packages. O front recebe `ds-release` e atualiza o lock na `qa`. README/AGENTS ainda descrevem tag de mantenedor. Prerelease `-rc.N` na dist-tag `next`.

## Lacunas

- Catálogo de props de **cada** view domain: ver [design-system-componentes.md](./design-system-componentes.md) (props detalhadas onde o tipo estava claro; demais marcadas como “ver `src/types/...`”).
- Em 21/12/2026 o DS `main` era **0.52.6** e o front `main` pinava **`^0.52.5`**. A `qa` do front já pinava **`^0.52.6`**. Os bumps na `qa` do front usam commits `chore(deps): design system 0.52.x [skip relock]` — só `package.json` + lock, via `seguir-release-ds`.
- GitHub Releases do DS ainda listam `v0.48.7` como latest. As versões 0.49.9–0.52.6 existem como **tags**, não como objetos de Release.
