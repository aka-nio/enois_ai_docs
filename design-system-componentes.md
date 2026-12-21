# Componentes do design system

Catálogo dos exports públicos de `@rede-enois/design-system`, por camada.  
Leitura: 21/12/2026 (America/Sao_Paulo), SHA DS `6290dfa812affc26265fb4d90b02d21179c367c9` (v**0.52.6**). A lista abaixo foi aprofundada só onde o contrato ou um export novo mudou; o restante veio da leitura de 10/12.

Visão geral: [design-system-catalogo.md](./design-system-catalogo.md).  
Contrato: [design-system-contrato.md](./design-system-contrato.md).  
Uso no front: [design-system-uso-frontend.md](./design-system-uso-frontend.md).

**Convenção:** props/variantes listadas quando o tipo ou `cva` estava explícito no fonte. Onde só consta o nome do export, o contrato está em `src/types/<layer>/<feature>/` no DS — não inventado aqui.

## Do / Don’t (AGENTS + CONTRIBUTING)

| Fazer | Não fazer |
| --- | --- |
| Importar pelo entrypoint da camada | `@rede-enois/design-system/dist/...` |
| View no DS + container no front quando há dados | UI nova com layout próprio só no front |
| Props/view model; callbacks de ação | Fetch, rota, store, DTO no DS |
| Tokens + AA + a11y + 390px | Hex, `px` arbitrário, `!important`, `style=` de emergência |
| Story + teste por view exportada | Stub / `TODO` fingindo pronto |
| Semver consciente (breaking = major) | Remover/renomear prop em patch/minor |
| `useMessages()` para microcopy fixa | String de UI hardcoded no JSX do DS |
| HTML de usuário via `RichText` / `SandboxedHtmlFrame` | `dangerouslySetInnerHTML` solto |

---

## Root — `@rede-enois/design-system`

| Export | Propósito |
| --- | --- |
| `EnoisProvider` | Injeta adapters, override de messages, `revealSensitiveMedia` |
| `useMessages` | Microcopy tipada com defaults pt-BR |
| `defaultMessages` | Objeto completo de defaults |
| `useAdapters` | `Link`, resolvers de mídia, `appPathOf` |
| `cn` | Merge de classes (`clsx` + `tailwind-merge`) |
| Tipos `Messages`, `MessagesOverride`, `EnoisProviderProps`, `Adapters`, `LinkProps`, … | Contrato de tipagem |

---

## UI — `@rede-enois/design-system/ui`

### Button / Badge

- **`Button`** — `ButtonProps` = attrs de botão + `VariantProps<buttonVariants>` + `asChild?`.  
  - `variant`: `default` \| `destructive` \| `outline` \| `secondary` \| `ghost` \| `link`  
  - `size`: `default` \| `sm` \| `lg` \| `icon`  
- **`buttonVariants`** — helper CVA para estilizar `<Link>` etc.  
- **`Badge`** / **`badgeVariants`** — `variant`: `default` \| `secondary` \| `destructive` \| `outline`.

### Formulário e texto

| Componente | Props / notas |
| --- | --- |
| `Input` | `ComponentProps<"input">` + `showCounter?` (default: mostra contador se `maxLength`) |
| `Textarea` | Campo multilinha; tipografia mobile ≥16px via helper interno `textFieldClasses` (não público) |
| `PasswordInput` | Omite `type`; exige `revealed` + `onToggle` |
| `Label` | Label Radix |
| `Select` | `ComponentProps<"select">` |
| `Switch` | Switch Radix |
| `CharCounter` | Contador de caracteres |
| `DateTextInput` | Valor ISO / parcial via `onValueChange`; `min`/`max` ISO |
| `TimeTextInput` | Valor `HH:mm` / parcial via `onValueChange` |
| `SearchField` | Controlado: `value`, `onChange`, `placeholder`, `id?` |
| `EmojiPicker` | `onPick(emoji)`, `buttonClassName`, `buttonTitle` |

### Overlay e feedback

| Componente | Notas |
| --- | --- |
| `Dialog*` | Primitivos Radix: `Dialog`, `DialogContent`, `DialogHeader`, `DialogTitle`, `DialogDescription`, `DialogFooter`, `DialogTrigger`, `DialogClose`, `DialogOverlay`, `DialogPortal` |
| `ConfirmDialog` | Confirmação com contrato próprio (há `confirm-dialog.md` no DS) |
| `Sheet*` | Gaveta; `SheetContent` tem `side?: top\|bottom\|left\|right`, `closeLabel?` |
| `Popover*` | `Popover`, `PopoverTrigger`, `PopoverContent`, `PopoverAnchor` |
| `ToastProvider` / `useToast` | `toast(message, variant?, action?)`; variantes tipadas `ToastVariant` |
| `EmptyState` | `icon?`, `title`, `description?`, `children?` (ação) |
| `LoadingState` | `label?`, `className?` |
| `Skeleton` | Placeholder `className?` |
| `PullIndicator` | Pull-to-refresh visual: `pull`, `trigger` (px) |

### Navegação e página

| Componente | Props |
| --- | --- |
| `AppLink` | Link via adapter `Link` |
| `PageHeader` | `title`, `description?`, `icon?`, `actions?`, `children?` |
| `PageBackLink` | `href`, `children`, `icon?` |
| `MetaLine` | `children`, `align?`, `nowrap?` |
| `Tabs*` | `TabsList` aceita `rows?: "single" \| "wrap"` |
| `Pill` / `PillRow` | Filtros; `Pill`: `active?`, `size sm\|md`, `onClick?`; `PillRow`: `label` (a11y) |
| `ReadMore` | `clampClassName` literal Tailwind, `moreLabel?` / `lessLabel?` |

### Identidade visual (ui)

| Componente | Props |
| --- | --- |
| `Avatar` / `AvatarImage` / `AvatarFallback` | Radix avatar |
| `CommunityMark` | `name`, `avatar?`, `color?`, `seed?`, `size?: xs\|sm\|md` — decorativo; nome ao lado |
| `EventTicket` | `day`, `month?`, `tone?: today\|primary`, `size?: sm\|md` |
| `Signal` | `signal: SignalData` (`count` \| `messages` \| `new` \| `today`), `onIcon?` |
| `GithubIcon` / `HumanitySealIcon` | Ícones de marca |

---

## Patterns — `@rede-enois/design-system/patterns`

### App shell

| Export | Propósito |
| --- | --- |
| `AppLayout` (+ slots `Header`, `Content`, `Sidebar`, `Main`, `Navigation`) | Casca; `Main` aceita `gap` tipado |
| `AppHeaderLayout` | Layout do cabeçalho |
| `AppSidebar` | Sidebar desktop |
| `MobileDock` | Dock flutuante (itens + sinal) |
| `NavigationDrawer` | Menu gaveta (seções `you` / `community` / `work` / `explore`) |
| `ThemeSwitch` / `ThemeToggle` | Alternância de tema |

### Editor / mídia

| Export | Props / notas |
| --- | --- |
| `HtmlEditor` | Editor HTML |
| `ImageCropDialog` | Crops; fecha em `onCropComplete` resolve; rejeição mostra `imageCropDialog.saveError` |
| `RichTextToolbar` / `RichTextToolbarMenu` | Toolbar de rich text |
| `TokenInput` | Chips removíveis: `values`, `onAdd`, `onRemove`, `label`, `max`, `maxLength`, `allowMultiple?` (default true), suggestions, `ref` → `commit()` |
| `SandboxedHtmlFrame` | iframe sandboxed para HTML de usuário; helpers `contentHeight`, `syncFrameTheme`, `useFrameTheme` |

### Feedback / listas / localização

| Export | Notas |
| --- | --- |
| `ErrorBanner` | Banner de erro |
| `InfiniteScroll` | Scroll infinito (sentinel + `onLoadMore`) |
| `ModuleDisabledView` | Módulo desligado |
| `PageSkeleton` / `ListRowSkeletons` | Skeletons de página/lista |
| `CityStateField` / `LocationLine` | Cidade/UF BR; `BRAZIL_STATES`, `CITY_MAX_LENGTH`, `formatLocation`, `validateCityState` |
| `ProfilePortfolioLink` | Link de portfólio no perfil |

---

## Domain — `@rede-enois/design-system/domain`

Organizado por pasta de feature (`src/domain/<feature>/`). Abaixo: **componentes/helpers exportados** (não a lista completa de tipos).

### account

`AccountMenu`, `AccountSettings`, `AgeGate`, `BlockUserDialog`, `ChangeEmailDialog`, `ChangePasswordDialog`, `DeleteAccountDialog`, `LinkedAccountsDialog`, `LinkedInSyncPrompt`, `PushToggle`

### appearance (+ theme lib)

Views: `AppearanceDialog`, `BackgroundStylePicker`, `CollectionGrid`, `CollectionPreview`, `ContrastNotice`, `PresetRow`, `ProfileIdentitySection`, `ProfileLookDialog`, `ProfileThemeScope`, `PurchasedThemes`, `RangeField`, `ThemePreview`, `ThemeSellDialog`.  
- `ProfileIdentitySection`: nome, estilo do nome e, se houver callback, cor da tag de contribuidor.
Helpers: `THEME_COLLECTIONS`, `THEME_PRESETS`, `buildThemeCss` / `buildThemeTokens` / `clampThemeSettings`, `buildCollectionCss`, `buildProfileCss`, `themeCollectionById`, utilitários de cor/contraste, fontes de nome de perfil, `EMPTY_PROFILE_LOOK`, `hasProfileLook`, …

### auth / avatar / badges / name

- **auth:** `AuthHero`
- **avatar:** `UserAvatar`, `AvatarFrameFx`, catálogos `ANIMATED_FRAMES` / `FX_FRAMES` / `SEASONAL_*`, `isFxFrame`
- **badges:** `UserBadges`, `UserBadge`, `OfficialBadge`, `BadgeSelection`, `BADGE_ACCEPT`, `MAX_BADGES`, `isOfficialBadgeId`, …
- **name:** `StyledName`, `BirthdaySeal`, `ContributorTag`, `HumanitySeal`, `SupporterSeal`

### shell / search / pwa / notices / notifications

- **shell:** `AppBrand`, `AuthenticatedAppHeader`, `GuestAppHeader`, `ContextSwitcher`, `NavigationLinks`, `PlatformSpacesCard`
- **search:** `GlobalSearch`, `GlobalSearchResults`, `UserPicker`
- **pwa:** `InstallPwaBanner`
- **notices:** `NoticeModal`, `extractNoticeTheme`, `readableTextOn`, `NOTICE_THEME_PROPERTIES`
- **notifications:** `NotificationsPanel`, `NotificationsPopover`, `NotificationItem`, `ConnectionRequestItem`, `NotificationPreferences`, `notificationMeta`  
  - `NotificationsPanel` (0.52.2): carregar mais usa `hasMoreByTab`. A prop `hasMore` saiu. Sem `hasMoreByTab` a página completa não mostra o botão. `onLoadMore` recebe a aba.
  - `NotificationPreferences` pode mostrar inscrição em projetos comunitários via `communityProjects` / `onCommunityProjectsChange` / `communityProjectsPending` (opcional; omitir esconde a seção)

### post (feed / composer / mídia / reações)

Principais: `PostCard`, `PostCardSkeletons`, `PostPage`, `PostActions`, `PostComments`, `CommentItem`, `ComposerLauncher`, `ComposerMediaPicker`, `ComposerCrossPost`, `ComposerDraftStatus`, `MentionTextarea`, `RichText`, `MediaGrid`, `InlineMedia`, `LinkPreviews`, `EmbedPlayer`, `ImageLightbox`, `GifPickerDialog`, `RepostDialog`, `ReportDialog`, `PostEditDialog`, `PostDestinosDialog`, `PostOwnerMenu`, `PostSealPicker`, `PostNotes`, `ReactionPicker`, `ReactionsDialog`, `ReactionsSummary`, `SealsDialog`, spoilers (`SpoilerText`/`Media`/`Preview`), `CaughtUpDivider`, `HashtagPicker`, `QuestionComposerHint`, `QuestionStatusFilter`, parsers de rich text, helpers de reação.

Notas de contrato (README):

- `PostComments` dono do layout do composer; slot `composerField` só o campo.
- `ComposerMediaPicker`: `transport` opcional por draft (`sending` / `awaiting-response` / `failed`).
- `MentionTextarea`: contenteditable; `stickers`, `insertAtCaret` via ref; `showCounter?`; respeita `maxLength`.

### messages

`ChatDock`, `ChatDockWindow`, `ConversationHeader`, `ConversationItem`, `ConversationThread`, `ConversationTopicFilter`, `ConversationListSkeletons`, `MessageBubble`, `MessageSkeletons`, `E2eSetupBanner`, `GroupComposer`, `GroupAdminSection`, `GroupTopic*`, `GroupTopicsView`, helpers de erro de tópico.

- `MessageBubble`: `onReplyQuoteClick?`; `id="message-{id}"` quando há `message.id`.
- `ConversationThread`: auto-scroll no `newestMessageId`; `suppressAutoScroll`; `messagesScrollRef`.
- `E2eSetupBanner`: `onResetEncryptionPassword?` redefine a senha que protege as mensagens num aparelho que já tem o par de chaves. Sem essa prop, quem esqueceu a senha antiga não tem caminho no formulário.

### profile / portfolio / portfolio-explore

- **profile:** `EditProfileDialog`, `ProfessionalProfile`, `ProfileContentTabs`, `ProfileGamificationPanel`, `ProfileGarden` (+ `gardenStyleOf`, `PROFILE_GARDEN_STYLES`), `ProfileCard` está em cosmetics, `ProfileSeals`, `ProfileQuickComposer`, `ProfileCommunityShelf`, `ProfileExperiencesSection`, `ProfileProjectsSection`, `ProjectsManager`, `ProjectFormDialog`, diálogos de bio/banner/cidade/rede/currículo, `BirthdayCelebration`, imports GitHub, `RecruiterModeSwitch`, …
- **portfolio:** `PortfolioEditor`, `PortfolioShowcase`
- **portfolio-explore:** `PortfolioCard`, `PortfolioEntryCard`, `PortfolioFeedEntry`, `PortfolioExploreSection`, `PortfolioExploreError`, `PortfolioPointer`

### communities / companies / events / explore / network

- **communities:** `CommunityCard`, `CommunityCardSkeletons`, `CommunityChannels`, `CommunityFavoriteButton`, `CommunityLocationFilter`, `LocalCommunitiesSection`
- **companies:** `CompanyDirectory`, `CompanyPageView`, diálogos de microprojeto / criar empresa
- **events:** `EventCard`, `EventRecurrenceControl`, `EventRecurrenceField`, `EventRitualsFilter`
- **explore:** `ExploreHub`
- **network:** `NetworkRequests`, `NetworkJoinDialog`, `NetworkNodesSection`, `MyNetworkNodes`, `NetworkDashboardStrip`, `NetworkNodeDetail`, `NetworkNodeObservability`, `NetworkProvisionTokenDialog`

### jobs / talent-banks / calendar / marketplace

- **jobs:** candidatura (`ApplyJobDialog`, `ApplyFreelanceDialog`, `ApplyExternalJobDialog`, `ApplyByEmailButton`), `JobEditDialog`, `JobInterviewActions`, `JobCardSkeletons`, `RecruitmentBoard`, `RecruitmentTable`, `RecruitmentDetailDialog`, `RecruitmentScoreLine`, empresa (`CompanyEditDialog`, `CompanyTeamSection`, …), `ProfessionalSignature`, …
- **talent-banks:** `TalentBankDiscovery`, `TalentBankEditor`, `TalentBankConsent`, `TalentBankCandidateList`, `TalentBankCandidateDetail`, `TalentBankMyEnrollments`, `useTalentBankSharedFields`
- **calendar:** superfícies agenda/disponibilidade, views mês/semana/dia/lista, diálogos de entrada/import/entrevista, `CalendarSlotPicker`, `CalendarReminderSelector`, `CalendarSubscriptionCard`, helpers de período
- **marketplace:** `MarketplaceContentDialog`, `MarketplaceSellDialog`

### games / cosmetics / wallet / streak / wrapped / wellbeing

- **games:** diários (`DailyBlocks`, `DailyMaze`, `DailyWord`, `DailyGamesPanel`, `DailyRanking`), `GameDetail`, `GamePlayer`, `GameEditorDialog`, `GameCommentsSection`, `GameReviewsSection`, `GameAnalyticsCard`, `TodayGamesCard`, `GameIcon`, constantes/protocolo do player (`spendReply`, `GameSpendRequest`, `GameSpendResult`)
- **cosmetics:** `CosmeticShop`, `CosmeticItemArt`, `ProfileCard`, `ProfileMiniCard`, `Nameplate`, `OfficialBanner`, `ProfileEffect`, `LookScene`, `cardTheme`, SACI (`SaciHalloweenDuel`, `HiddenSaci`, …)
- **wallet (0.49.3+):** `FrameShop` + economia — `EconomySummaryCard`, `EconomyRewardsList`, `EconomyTitlesList`, `TransferFeePreview`, `AdminEconomyPanel` (tipos em `src/types/domain/wallet/*` e messages `WalletEconomyMessages`)
- **streak:** `StreakCard`, `streakWeek`
- **wrapped:** `WrappedExperience`, `WrappedSection`, `WrappedStat`
- **wellbeing:** `HealthyUsageDialog`, `HealthyUsageReminder`, `NightRestReminder`

### KofScript / html-frame (patterns)

Não é feature `domain`: vive em `src/patterns/html-frame/kof/` (`KofHtmlFrame`, protocolo/ponte, runtime ESM). Assets publicados via entrypoints `@rede-enois/design-system/kof/*`. O build monta `kof/` na raiz do pacote e `dist/kof/`. Doc de produto no DS: `docs/kofscript-paginas.md`. O front tem container `src/components/post/kof-html-frame.tsx` e serve `/kof/*` na origem do app (runtime, `pacote.json` e `kof-sandbox.html`). O tema do quadro acompanha o tema do app. Scripts do autor podem usar o namespace `ui` para o DOM da própria página.

### espaços sociais (colagem, coleções, murais, feeds temáticos)

| Feature | Exports principais |
| --- | --- |
| colagem | `ColagemComposer`, `ColagemPhotoGrid`, `ColagemPhotoDialog`, `ColagemComments` |
| colecoes | `ColecoesLista`, `ColecaoQuadro`, `ColecaoFormulario`, `ColecaoPostCartao` |
| murais | `MuraisLista`, `MuralQuadro`, `MuralFormulario`, `MuralContribuicaoCartao` |
| confessionario | `ConfessionarioFeed`, `ConfessionarioCard`, `ConfessionarioComposer`, `ConfessionarioComments` |
| desabafos | `DesabafosFeed`, `DesabafosCard`, `DesabafosComposer`, `DesabafosComments` |
| desafios | `DesafiosFeed`, `DesafiosCard`, `DesafiosComposer`, `DesafiosDetalhe`, `DesafiosParticipacoes`, `DesafiosAuthor` |
| enquetes | `EnqueteCard`, `EnqueteComposer` |
| diario | `DiarioLinhaTempo` |
| paporeto | `PapoPanel`, `PapoTimeline`, `PapoPublicacoesRelacionadas` |
| termometro | `TermometroPanel`, `TermometroWindow` |

### blog / legal / support / support-us / doacoes / onboarding / whats-new / developers / study-pairs / roleplay / moderation / security / emotes

- **blog:** `BlogEditorDialog`, `BlogPostEditor`, `ContinueWriting`
- **legal:** `LegalLayout`, `LegalSection`, `LegalLastUpdated`, `DocumentoLegalAdmin`, `DocumentoLegalPublicarConfirmacao`, `DocumentoLegalMeus`
- **support:** `SupportForm`, `ContributionForm`, `MySupportRequests`, `ContributorLinkStatus`, `VerifiedContributorPrompt`
- **support-us:** `ApoieBanner`, `ApoieCard`, `ApoieWise`, constantes PIX + `pixCopiaECola`
- **doacoes:** `DoacaoPessoalCard`
- **onboarding:** `OnboardingView`
- **whats-new:** `WhatsNewDialog`, `ReleaseNotesEditor`
- **developers:** `DeveloperOriginsSection`
- **study-pairs:** `StudyPairsView`, `StudyPairProposals`
- **roleplay:** `RoleplayDirectory`, `RoleplayCampaignPage`, painéis chat/dice/sheet/tables/world, `CreateCampaignDialog`, …
- **moderation:** `SanctionsView`, `ModeratorWorkspace`, seções (appeals, disputes, monitoring, panic, reports, tickets, …), `AdminEntityPanel`, tipo `DisputeInvestigation`, …
- **security:** `GitHubLinkCard`, `IdentitySection`, `IdentityVerificationSection`, `LinkedinContactsSection`, `LinkedinImportSection`, `resolveIdentityReleaseView`
- **emotes:** `FigurinhaComunidadeCatalogo`, `FigurinhaComunidadeEnvio`, `FigurinhaComunidadeGrid`/`Card`/`Row`/`Pagination`, `EmotePickerDialogView`, `EmotePickerTriggerButton`, `EmotePickerIcon`, `EmoteActionDialogView`, `EmoteCell`, `ComposerStickerSuggestions`, `EMOTE_ACTION_MOTIVO_MINIMO`

### Props domain — onde aprofundar

Tipos em `src/types/domain/<feature>/` (um arquivo por tipo). Exemplos já documentados no README do DS: `TokenInput`, `ImageCropDialog`, `NoticeModal`, `Recruitment*`, `SanctionsView`, `ProfileGamificationPanel` + garden, transporte do `ComposerMediaPicker`, stickers do `MentionTextarea`.

**Desconhecido sem abrir cada arquivo de tipo:** lista exata de props obrigatórias de cada view; este catálogo não substitui o Storybook (`npm run storybook`) nem os `.d.ts` do pacote instalado.

---

## Verificação

- Exports conferidos nos `index.ts` / `index.tsx` das camadas no SHA acima.
- Variantes Button/Badge conferidas em `button-variants.ts` / `badge-variants.ts`.
- Props UI conferidas em `src/types/components/ui/*`.
