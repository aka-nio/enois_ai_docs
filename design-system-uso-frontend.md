# Uso do design system no enois-frontend

Como [enois-frontend](https://github.com/Rede-ENois/enois-frontend) consome `@rede-enois/design-system`.

Leitura: 21/12/2026 (America/Sao_Paulo).  
Front `main` `1f9298023db620aa9a6556de11261c9175f3f29a`; dep `package.json`: **`@rede-enois/design-system`: `^0.52.5`**.  
Front `qa` `a8c3cab616254d01ac4ed6e0cbb9f10bcde57779` já pinava **`^0.52.6`**.  
DS `main` lido em paralelo: `6290dfa812affc26265fb4d90b02d21179c367c9` (v**0.52.6**).  
A contagem de imports abaixo é da leitura de 10/12/2026; não foi recontada neste SHA.

Catálogo: [design-system-catalogo.md](./design-system-catalogo.md) · Componentes: [design-system-componentes.md](./design-system-componentes.md) · Contrato: [design-system-contrato.md](./design-system-contrato.md).

## Instalação e CSS

`.npmrc` do front (igual ao DS): registry `npm.pkg.github.com` + `NODE_AUTH_TOKEN`.

`src/styles.css`:

```css
@import "tailwindcss" source(none);
@source "../src";
@import "@rede-enois/design-system/styles.css";
```

Há overrides locais pontuais (ex.: pull-to-refresh nativo, figurinhas no RichText) — o tema continua vindo do pacote.

## Entrypoints usados (contagem de imports)

Aproximação por `import { … } from "…"` em `src/**/*.{ts,tsx}` (inclui testes):

| Entrypoint | Arquivos com import (ordem de magnitude) |
| --- | --- |
| `/domain` | ~318 |
| `/ui` | ~194 |
| `/patterns` | ~25 |
| root (provider/hooks) | ~7 |

Símbolos UI mais frequentes: `useToast`, `Button`, `LoadingState`, `EmptyState`, `Input`, `Dialog*`, `PageHeader`, `Textarea`, `ConfirmDialog`.  
Patterns: `InfiniteScroll`, `CityStateField`, `ImageCropDialog`, `AppLayout`, `LocationLine`.  
Domain: espalhado; `UserAvatar` / `StyledName` aparecem em muitas rotas.

## Wiring global

```mermaid
flowchart TB
  root["routes/__root.tsx"]
  dsp["DesignSystemProvider"]
  enois["EnoisProvider DS"]
  toast["ToastProvider ui"]
  app["AppContainer"]
  auth["AuthenticatedAppContainer"]
  guest["GuestAppContainer"]
  layout["AppLayout patterns"]
  root --> dsp
  dsp --> enois
  root --> toast
  toast --> app
  app --> auth
  app --> guest
  auth --> layout
  guest --> layout
```

### `DesignSystemProvider` (`src/components/design-system-provider.tsx`)

Encapsula `EnoisProvider` com adapters do app:

- `Link` → `RouterLink` (TanStack Router; externo fica `<a>`)
- `resolveMediaUrl` → `resolveCdnUrl` (ou override)
- `resolveMediaOriginalUrl` → `withImageKitOriginal`
- `isOwnMediaUrl` / `appPathOf`
- `revealSensitiveMedia` ← `preferences.store`

### Root

`__root.tsx` envolve a árvore com `DesignSystemProvider` + `ToastProvider` (`ui`).  
`buttonVariants` do DS estiliza o CTA da página 404.

### Casca (`AppLayout`)

`AuthenticatedAppContainer` / `GuestAppContainer` importam `AppLayout` de **patterns** e preenchem slots:

| Slot | Autenticado | Visitante |
| --- | --- | --- |
| `Header` | `AuthenticatedAppHeader` (domain via container) | `GuestAppHeader` |
| `Sidebar` | `AppSidebar` (container → pattern) | — |
| `Main` | children (após conta carregar) | children |
| `Navigation` | `NavigationDrawer` + `MobileDock` | — |

`NavigationDrawer` no front: `AppBrand` (domain) + `NavigationDrawer` view (patterns).  
Tema: containers `theme-toggle` / sync usam `ThemeSwitch`/`ThemeToggle` (patterns) e helpers de theme exportados pelo **domain/appearance**.

## Padrão view + container

Regra do front (AGENTS/CONTRIBUTING): **não construir UI nova no front**; falta → PR no DS + bump.

Padrão típico:

```tsx
import { CommunityCard as CommunityCardView } from "@rede-enois/design-system/domain";
import { Button, useToast } from "@rede-enois/design-system/ui";

// container: query/mutation/auth → props/callbacks → view
```

Exemplo canônico — `src/components/post-card.tsx`:

- Importa `PostCard as PostCardView`, `PostEditDialog`, `PostPage`, `PostSealPicker` (domain).
- Orquestra React Query, selos, auth, toast (`useToast`).
- Injeta slots/containers filhos: `MediaGrid`, `PostActions`, `PostComments`, `RichText`, `PollCard`, etc. (muitos também são containers finos sobre domain).

Quando o container seria pass-through puro, a rota importa o domain **direto** (ex.: várias telas legais, feeds temáticos).

## Composição por área

### Feed e posts

| Peça | Onde |
| --- | --- |
| `ComposerLauncher`, `ComposerCrossPost`, `CaughtUpDivider`, skeletons | `routes/feed.tsx` + containers post |
| `PostCard` (+ ações, comentários, mídia, reações) | `components/post-*`, `routes/post.$postId.tsx`, perfil |
| `InfiniteScroll` | feed, vagas, canais, perfil |
| `ApoieCard` | feed; `ApoieBanner` em `routes/index.tsx` |

### Mensagens / dock

Containers em `components/messages/*` e `components/chat-dock/*` sobre `ConversationThread`, `MessageBubble`, `ChatDock`, `GroupComposer`, `E2eSetupBanner` (domain) + `Button`/`useToast` (ui).

### Conta / aparência / segurança

| Tela / componente | Domain |
| --- | --- |
| `routes/conta.tsx` | `AccountSettings` |
| diálogos email/senha/delete/block/linked | `components/*` → domain account |
| `appearance-dialog`, `profile-look-dialog` | appearance |
| seções identity / linkedin / github | `components/security/*` |
| onboarding | `OnboardingView` via `onboarding-flow.tsx` |

### Perfil / profissional / portfólio

`routes/perfil.$username.tsx` e `profissional_.$username.tsx` montam `ProfileThemeScope`, `ProfileCard` / `ProfessionalProfile`, tabs, garden/gamification (via panel container), selos, diário, carrossel, etc.  
Crop/local: `ImageCropDialog`, `LocationLine`, `InfiniteScroll` (patterns).

### Comunidades / eventos / explorar / rede

| Rota | Patterns / domain (amostra) |
| --- | --- |
| `comunidades.tsx` | `LocalCommunitiesSection`, filtros, `CityStateField` |
| `comunidades.$communityId*` | canais, spoiler, avatars; canal usa `ComposerMediaPicker` + `InfiniteScroll` |
| `eventos.tsx` | `EventCard`, recorrência, `CityStateField` |
| `explorar.tsx` | `ExploreHub` |
| `rede.tsx` | `NetworkRequests`, avatars |

### Vagas / recrutamento / bancos de talentos / empresas

| Rota | Domain |
| --- | --- |
| `vagas.tsx` | `JobCardSkeletons` + `InfiniteScroll` |
| `vagas.$jobId.tsx` | candidatura / avatars |
| `vagas.$jobId.candidaturas.tsx` | `RecruitmentBoard`, `RecruitmentTable`, `RecruitmentDetailDialog`, entrevistas |
| `bancos-de-talentos*` / `recrutador.bancos*` | discovery, editor, consent, listas/detalhe |
| `empresas.tsx` / `empresa.$slug.tsx` | directory + página + microprojetos |

### Agenda / mentoria

`agenda*` → superfícies e diálogos de calendar (domain).  
`mentoria.tsx` → `CalendarSlotPicker` + `ListRowSkeletons` (patterns).

### Jogos / cosméticos / carteira / wrapped

Containers `daily-*`, `games-*`, `wallet/*`, `wrapped/*` e rotas `games*`, `carteira` usam domain games/cosmetics/streak/wrapped/wallet. Preferências de tema no store tipam com `Theme` / `ThemeSettings` do domain.

**Economia (Dez/2026, DS ≥ 0.49.3):** a aba Economia da carteira deixa de desenhar UI na rota — o front mapeia API → props das views `EconomySummaryCard`, `EconomyRewardsList`, `EconomyTitlesList`, `TransferFeePreview` (e painel admin `AdminEconomyPanel` quando couber). Commits tipicos no front: `feat(carteira|wallet): …` + bumps `chore(deps): design system 0.49.x`.

**KofScript em páginas HTML (Dez/2026):** posts/páginas HTML passam o corpo ao quadro (`KofHtmlFrame` no DS; container `src/components/post/kof-html-frame.tsx`). O quadro busca três estáticos na **própria origem do app**: `/kof/kof-runtime.mjs`, `/kof/pacote.json` e `/kof/kof-sandbox.html`. A imagem Docker copia `node_modules/@rede-enois/design-system/kof` para `public/kof` antes do `vite build`. O CI confere esses três arquivos no pacote instalado. No git da `main`, `public/kof` hoje tem só runtime e `pacote.json`. O lint do front ignora os arquivos espelhados. A origem do quadro não fica vazia: o app injeta a origem correta.

**Notificações (DS 0.52.2):** `NotificationsPanel` usa `hasMoreByTab`. A prop `hasMore` saiu. Sem `hasMoreByTab` a página completa não mostra o botão de carregar mais.

**Outros recortes já na `main`:** `ProfileIdentitySection` em appearance; `spendReply` / `GameSpendRequest` / `GameSpendResult` em games; tipo `DisputeInvestigation` em moderation; `E2eSetupBanner` aceita `onResetEncryptionPassword` opcional. A `qa` do front (18/12) ainda tinha cargos e salários e o conserto de aviso lido que reaparecia — isso não estava na `main` nesta leitura.

### Espaços sociais

Rotas diretas ao domain: `colagem`, `colecoes`, `murais`, `confessionario`, `desabafos`, `desafios`, `papo-reto`, `termometro`, `figurinhas` (`FigurinhaComunidadeCatalogo`), `roleplay*`, `diario` (no perfil).

### Moderação / admin / legal / suporte / doar

| Área | Peças |
| --- | --- |
| `moderacao.tsx` + `components/moderation/*` | seções do workspace, `GamePlayer` em um fluxo |
| `admin.*` / `components/admin/*` | `AdminEntityPanel`, documentos legais admin |
| `termos` / `privacidade` / `sobre` / `diretrizes` / `documentos` | `LegalSection`, `LegalLastUpdated`, `DocumentoLegalMeus` |
| suporte / contribuinte | `SupportForm`, `ContributionForm`, prompts |
| `apoiar.tsx` | PIX helpers do domain `support-us` |
| doação pessoal | `DoacaoPessoalCard` via container |

### Wellbeing / PWA / notices / what’s new

Guards e banners: `HealthyUsage*`, `NightRestReminder`, `InstallPwaBanner`, `NoticeModal` (via admin notice), `WhatsNewDialog` — containers em `components/*` apontando ao domain.

## Regras do front para o DS (AGENTS)

1. Views nascem no pacote; front só orquestra.
2. Só entrypoints públicos — nunca `/dist/...`.
3. Bump: na `qa`, o workflow `seguir-release-ds` atualiza o lock sozinho. Numa feature, `npm install @rede-enois/design-system@^X.Y.Z` (só `package.json` + lock; não regenerar lock inteiro).
4. Código ainda em review no DS: instalar `-rc` da tag `next`; trocar pela final antes do merge.
5. Uma cópia dos peers (React, lucide, Tailwind).

## Lacunas

- Nem todo arquivo em `components/` listado acima foi aberto linha a linha; o mapa de rotas → imports domain foi gerado por busca estática no SHA do front.
- `TokenInput` (patterns) é documentado no README do DS para onboarding/projetos; **não** apareceu import direto no front neste SHA (pode estar encapsulado dentro de `OnboardingView` / forms domain — **não verificado** aqui).
- Versão no `package.json` do front `main`: **`^0.52.5`** (21/12/2026). A `qa` já estava em **`^0.52.6`**. O tip publicado do DS era **0.52.6**. Lockfile completo **não** foi aberto nesta passagem.
