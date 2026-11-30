# Plano — fix #1248 (alsoCorporate / perfil social)

Issue: [Rede-ENois/enois-frontend#1248](https://github.com/Rede-ENois/enois-frontend/issues/1248)  
Branch: `fix/also-corporate-social-profile` (fork `aka-nio/enois-frontend`, base `upstream/qa`)  
Escopo: **somente plano** — sem implementação neste documento.  
Atualizado: 30/11/2026 (America/Sao_Paulo).

## 1. Causa raiz

A opção **"Publicar também no feed profissional"** (`crossPost` / copy `alsoProfessional`) deveria:

1. Publicar o post no feed/perfil **social** (tipo escolhido: INSIGHT, PROJECT, …), e  
2. Pedir ao backend uma **cópia** `BUSINESS` no feed profissional via flag `alsoCorporate: true`.

O backend já implementa isso em `PublishPostService`:  
`mirrorCorporate = alsoCorporate && type != BUSINESS` → salva o post social e, se houver conteúdo, uma cópia `BUSINESS` com `AuthorIdentity.CORPORATE`. Contrato coberto por `BusinessFeedSeparationTests.alsoCorporateMirrorsSocialPostToCorporateFeedWhenProfileIsActive`.

No front, `publishPost` em `src/routes/feed.tsx` faz o oposto do contrato:

```ts
type: replicada ? "BUSINESS" : resolvedPostType,
// alsoCorporate nunca é enviado
```

Com `type: "BUSINESS"`, o backend trata como publicação **só** corporativa (`authorIdentity = CORPORATE`) e **não** espelha. Resultado observado na #1248: post só no perfil profissional.

Agravantes:

- `CreatePostInput.alsoCorporate` existe em `create-post-input.ts` e `feedApi.create` repassa o body (`api.post("/feed/posts", data)`), mas **nenhum call site** seta `alsoCorporate`.
- Comentário em `lib/feed/cross-post.ts` (“a publicação continua sendo uma só”) e o teste `feed.cross-post.test.tsx` (“sai como BUSINESS”) **codificam o comportamento errado** da #723 residual.

## 2. Arquivos a tocar (previstos)

| Arquivo | Mudança |
| --- | --- |
| `src/routes/feed.tsx` | Em `publishPost`: manter `type: resolvedPostType` quando `crossPosting`; enviar `alsoCorporate: true`. Ajustar comentários (#723/#1248). Revisar `handlePublished(..., postType === "BUSINESS" \|\| replicada)` — pós-fix, `replicada` ainda indica “também profissional”, mas o `created` retornado é o **post social**; LinkedIn/UI que dependem de “foi BUSINESS” precisam ser conferidos. |
| `src/lib/feed/cross-post.ts` | Corrigir JSDoc: duas publicações (social + mirror BUSINESS), não “uma só”. |
| `src/routes/feed.cross-post.test.tsx` | Atualizar expectativa: payload com tipo social + `alsoCorporate: true` (não `type: "BUSINESS"`). Atualizar comentário do arquivo. |
| `src/lib/feed/cross-post.test.ts` | Opcional: se extrair helper de montagem do payload, testar lá; senão manter testes de elegibilidade de tipo. |
| `src/texts.ts` | Só se a copy “também no feed” / mensagens de erro precisarem alinhar (provavelmente **não**). |

**Fora de escopo (não mudar neste PR):**

- Backend / `PublishPostService` (já correto).
- Design system.
- Fluxo quando a identidade já é `CORPORATE` (publica `BUSINESS` direto — sem checkbox).

## 3. Passos de implementação

1. Confirmar branch limpa em `fix/also-corporate-social-profile` rebaseada em `upstream/qa`.
2. Alterar `publishPost` em `feed.tsx`:
   - `type: resolvedPostType` sempre (no caminho social com cross-post).
   - `...(crossPosting ? { alsoCorporate: true } : {})`.
   - Remover o ternário `replicada ? "BUSINESS" : …`.
3. Auditar efeitos colaterais do flag `replicada` após o mutate (reset de tipo, LinkedIn `handlePublished`, desmarcar oferta em `NO_ACTIVE_CORPORATE_PROFILE`). Manter desmarcar oferta no erro de perfil; garantir que o toast/erro ainda faça sentido quando o backend recusa o mirror.
4. Atualizar `feed.cross-post.test.tsx` e comentários em `cross-post.ts`.
5. Rodar checks locais (CONTRIBUTING/AGENTS):
   - `npm run lint && npm run typecheck && npm test` (ao menos `feed.cross-post` + `cross-post`).
   - `npm run build` antes do PR.
6. Prova manual local (stack Mac mini): modo Social → marcar opção → publicar Insight → conferir `/perfil/$user` **e** `/profissional/$user`.
7. Commit convencional **sem** `Co-authored-by: Cursor` / trailers Cursor; mensagem tipo `fix(feed): send alsoCorporate instead of forcing BUSINESS`.
8. Push no fork; PR **para `qa`** com template `fix.md`, fechando #1248.

## 4. Testes

| Camada | O quê |
| --- | --- |
| Unit / componente | `feed.cross-post.test.tsx`: checkbox marcado → `create` chamado com `type` social (ex. `INSIGHT`) e `alsoCorporate: true`; desmarcado → sem `alsoCorporate` (ou `false`/omitido) e tipo social. Manter cenário `NO_ACTIVE_CORPORATE_PROFILE` (desmarca oferta). |
| Unit | `cross-post.test.ts`: elegibilidade de tipos inalterada. |
| Backend (já existe; não reescrever) | `alsoCorporateMirrorsSocialPostToCorporateFeedWhenProfileIsActive` — referência de contrato. |
| Manual | Perfil social + profissional ativos; publicar com opção ON; verificar **duas** listas; opção OFF → só social. |

## 5. Notas de PR

- Base: **`qa`** (nunca `main`). Template: `.github/PULL_REQUEST_TEMPLATE/fix.md`.
- Título sugerido: `fix(feed): publicar também no profissional sem tirar do social`.
- Corpo: link **Closes #1248**; resumir causa (payload `BUSINESS` vs `alsoCorporate`); checklist de IA do template **sem** Co-authored-by Cursor.
- Declarar prova: testes unitários + passos manuais vistos.
- Uma correção só — sem refactor oportunista do compositor.

## 6. Riscos

| Risco | Mitigação |
| --- | --- |
| Teste antigo “protege” o bug (`expect type BUSINESS`) | Reescrever expectativa junto com o fix; CI vermelha até alinhar. |
| `handlePublished` / LinkedIn assume post BUSINESS | Revisar assinatura: pós-fix o `created` é social; LinkedIn deve continuar só para identidade profissional ou cópia — não ativar LinkedIn no perfil pessoal por engano. |
| Artigo/PAGE/POLL com mirror | Checkbox só para `FEED_CROSS_POST_TYPES`; não expandir tipos neste PR. Conteúdo vazio: backend só espelha se `saved.content()` tem texto — artigos com corpo em tabela própria: confirmar se mirror copia só `content` (limitação pré-existente; não expandir escopo sem issue). |
| Dupla invalidação de queries (social + corporate) | Após create, invalidar feeds/perfil social **e** corporate se necessário (comportamento atual de refresh). |
| Label `bug` na issue sem permissão do autor | Pedir a mantenedor; não bloqueia o PR. |

## 7. Critério de pronto

- [ ] Payload com cross-post: tipo social + `alsoCorporate: true`
- [ ] Testes de compositor atualizados e verdes
- [ ] Prova manual: post no perfil pessoal **e** no profissional
- [ ] PR fork → `Rede-ENois/enois-frontend` base `qa`, referencia #1248
- [ ] Sem trailers Cursor no commit

## Refs

- Issue: https://github.com/Rede-ENois/enois-frontend/issues/1248  
- Feature histórica: #723  
- Fluxo: [fluxo-issues-e-branches.md](./fluxo-issues-e-branches.md)  
- Setup branch: `internal/branch-1248-setup.md` · rascunho issue: `internal/draft-issue-cross-post-perfil.md`
