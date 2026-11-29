# Tag Contribuinte — Rede ÉNóis

Material de **estudo e colaboração comunitária** (NIO / Project Enois).  
**Não é documentação oficial da [Rede-ENois](https://github.com/Rede-ENois).**

Fonte: [enois-backend](https://github.com/Rede-ENois/enois-backend) (`docs/CONTRIBUTION_SEALS.md`, `contributions/`, `contributors/`, `cosmetics/`), [enois-frontend](https://github.com/Rede-ENois/enois-frontend) (Aparência, selos), [enois-design-system](https://github.com/Rede-ENois/enois-design-system) (`ContributorTag`). Lido em 29/11/2026 (America/Sao_Paulo).

Pagamento / selo Apoiador: [sistema-pagamento.md](./sistema-pagamento.md). Estilo e selos de contribuição no guia: [padroes-codigo-e-contribuicao.md](./padroes-codigo-e-contribuicao.md).

## Aviso importante: pagamento ≠ Contribuinte

No código público, **pagamento Pix validado concede o selo Apoiador**, não a tag **Contribuinte**.

| Sinal no perfil | Origem | Quem dispara |
| --- | --- | --- |
| Selo **Apoiador** | Doação `CONFIRMADA` (ou `MANUAL` admin) | Doador (comprovante), admin (extrato/`sele`) — ver [sistema-pagamento.md](./sistema-pagamento.md) |
| Tag **Contribuinte** | Selo de contribuição **ativo** (GitHub / admin de selos) | Sync GitHub, worker, admin grant; UI só escolhe a **cor** |
| Emblemas por nível (`AJUDANTE`, `CONTRIBUINTE_SERIO`, …) | Contagem de PRs/issues verificados | Recálculo após sync/revisão |

A doc oficial do backend: *“apoio financeiro nunca se mistura com reputação técnica”*. Categoria `DONATION` no enum de selos **não concede** selo hoje.

Se a expectativa de produto for “pagou → vira contribuinte”, isso **não** está implementado nos repos lidos — o reconhecimento pós-pagamento é **Apoiador**.

## O que é a tag

Pill abaixo do nome com o texto **Contribuinte** (`messages.contributorTag.label`). Cor opcional (`contributorTagColor` no perfil; `null` = cor padrão do tema / `--primary` no DS).

Aparece quando as projeções do feed/comentário/post encontram:

1. Identidade social do autor, e
2. `userSeals.hasActiveSeal(authorId)` → então `ContributorTagView.from(profile)`.

Quem **escolhe a cor** já precisa ser contribuinte verificado (`VerifiedContributorReader.find`); senão `403 CONTRIBUTOR_NOT_VERIFIED`.

## Quem “ganha” a tag (fluxo)

```mermaid
flowchart TD
  A[Vincula GitHub OAuth] --> B[Sync de PRs e issues]
  B --> C{Evidencia VALIDATED?}
  C -->|sim| D[Recalcula nivel e user seals]
  C -->|nao| E[PENDING ou revisao admin]
  E --> D
  D --> F{Tem selo ACTIVE?}
  F -->|sim| G[Tag Contribuinte nas projecoes]
  F -->|nao| H[Sem tag]
  G --> I[Opcional: PUT cosmetics contributor-tag]
```

Gatilhos de sync (backend):

1. Após vínculo GitHub (async).
2. `POST /me/github/sync` (limite por usuário).
3. `POST /admin/contributors/sync` ou worker a cada 10 min se `GITHUB_SYNC_ENABLED=true`.

Painel: quem tem selo ativo entra automaticamente como contribuinte verificado (`source=GITHUB_VERIFIED`, status `APPROVED`), mesmo antes do formulário de dados. Landing pública continua com fila manual.

Concessão/revogação manual (admin): `POST /admin/contributors/seals/{userId}/grant|revoke` — auditada; revogação manual **não** é desfeita pela sync.

## Quem dispara o quê

| Ação | Ator | Efeito na tag |
| --- | --- | --- |
| Pagar Pix e confirmar | Doador / sistema `doacoes` | **Não** cria tag Contribuinte; cria Apoiador |
| Sync GitHub / merge PR / issue qualificada | Worker, usuário, admin | Pode criar/atualizar selos → tag aparece |
| `PUT /cosmetics/profile/contributor-tag` | Própria conta (já verificada) | Só cor |
| Grant/revoke admin de selo | Admin | Liga/desliga elegibilidade da tag |
| `POST /admin/doacoes/sele/{username}` | Admin | Só Apoiador |

## Modelo de dados (tag e pré-requisitos)

| Peça | Onde | Papel |
| --- | --- | --- |
| `users.contributor_tag_color` | `V184__contributor_tag_color.sql` | Hex opcional da cor |
| `user_seals` / `user_seal_events` | selos de contribuição | ACTIVE → elegível à tag |
| `github_identities`, `github_contributions`, … | sync | Evidências |
| `contributor_applications` (+ `user_id`, `source`) | `V183__verified_contributors.sql` | Painel / formulário |
| `doacoes` | pagamento | **Independente** da tag |

Níveis CODE (ex.: `CONTRIBUINTE_SERIO` = 11–50 PRs) e ISSUES: ver `docs/CONTRIBUTION_SEALS.md` do backend e [padroes-codigo-e-contribuicao.md](./padroes-codigo-e-contribuicao.md). Emblemas são outra UI (`public/seals/…`), não a pill “Contribuinte”.

## API relevante

| Endpoint | Uso |
| --- | --- |
| `GET /users/{username}/seals` | Níveis ativos |
| `GET /contributors/me` | Verificado? confirmou dados? |
| `POST /contributors/applications/verified` | Confirma dados (já aprovado pelo GitHub) |
| `PUT /cosmetics/profile/contributor-tag` | `{ "color": "#rrggbb" }` ou `null` |
| `GET /admin/contributors/panel` | Candidaturas + verificados |

Front: `cosmeticsApi.setContributorTagColor`; diálogo de Aparência só expõe a opção se `contributor` for verdadeiro.

## Casos de borda

| Caso | Comportamento |
| --- | --- |
| Doou e é apoiador, sem PR | Tem Apoiador; **sem** tag Contribuinte |
| Tem selo ativo, cor nunca escolhida | Tag com cor padrão |
| Perdeu todos os selos (revert / revoke) | Tag some das projeções; cor pode ficar no perfil sem efeito |
| Revogação manual do selo | Sync **não** restaura; precisa grant admin de novo |
| Cor inválida | `400 INVALID_CONTRIBUTOR_TAG_COLOR` |
| Não verificado tenta mudar cor | `403 CONTRIBUTOR_NOT_VERIFIED` |
| Conta empresa / não social no post | Sem `authorContributor` |
| Categoria `DONATION` no modelo | Sem critério → sem selo → sem tag por doação |
| Wise / Pix estático | Sem Apoiador automático; sem Contribuinte |

## Desconhecido

- Se produto pretende unificar “contribuinte” na linguagem de marketing com “apoiador” — só o código distingue.
- Se CLI mostra a tag: não encontrado módulo de doação/tag no `enois-cli` nesta leitura.
- Detalhe completo de critérios, labels e secrets GitHub: preferir `docs/CONTRIBUTION_SEALS.md` no backend (fonte mais longa).
