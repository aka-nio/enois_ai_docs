---
name: enois-open-issue
description: >-
  Draft and (only after NIO confirms) open GitHub issues on Rede-ENois repos
  following CONTRIBUTING/ISSUE_TEMPLATE norms documented in Project Enois docs.
  Use when NIO asks to abrir issue, reportar bug, sugerir feature, or file work
  against enois-frontend, enois-backend, or enois-design-system.
---

# Enois open issue

## Trigger

NIO pede para **abrir issue**, reportar bug, sugerir melhoria/feature, ou formalizar trabalho rastreável em repo Rede-ENois (`enois-frontend`, `enois-backend`, `enois-design-system`) ou fork `aka-nio/*` quando aplicável.

## Fontes de norma (nessa ordem)

1. `CONTRIBUTING.md` / `AGENTS.md` / `.github/ISSUE_TEMPLATE/` do **repo alvo** (autoritativo).
2. Doc neste repo: [`../../fluxo-issues-e-branches.md`](../../fluxo-issues-e-branches.md).
3. Preferências do Project (store-local `preferences.md`; remapear fora do Project Enois): sem `Co-authored-by` Cursor; issues/PRs sem segredo/PII.

Em divergência, prevalece o repo oficial.

## Invariante

- **Rascunho primeiro** em `.md`/canvas neste Project (mesmo espírito de `enois-github-comment-draft`).
- **Não** criar issue no GitHub até NIO confirmar (“pode abrir”, “cria a issue”, “ok subir”).
- Se a API/cloud der 403 ou o worker atrasar: entregar o markdown final copiável para NIO colar/abrir no GitHub e parar o publish automático.
- Segurança: **não** abrir issue pública — apontar `SECURITY.md` / canal do repo.

## Workflow

1. **Escolher o repo** pela camada que muda:

| Situação | Repo |
| --- | --- |
| Tela, rota, store, texto de UI, orquestração | `Rede-ENois/enois-frontend` |
| Endpoint, regra, job, migração, auth | `Rede-ENois/enois-backend` |
| View, token, tema, componente do pacote | `Rede-ENois/enois-design-system` |
| Segurança | Não issue pública |

Confirme o lado com NIO se ambíguo (templates front/back pedem isso).

2. **Tipo** — `bug` (“Relatar um problema”) ou `enhancement` (“Sugerir uma melhoria”). Front/back: `blank_issues_enabled: false` → usar formulário/template. DS: issue livre **com plano + prova**.

3. **Rascunho `.md` efêmero** — prosa legível (parágrafos; listas só quando ajudam). Meta acima do `---`; corpo abaixo = candidato ao GitHub.

4. **Mostrar a NIO** — canvas e/ou bloco; esperar confirmação.

5. **Abrir** só após ok — `gh issue create` com template/`--label` adequado, ou entregar texto se publish falhar. Reportar URL.

6. **Tracker** — task do outcome; notas com URL da issue.

## Conteúdo por tipo

### Bug (front)

- O que aconteceu (efeito para quem usa).
- Passos para reproduzir (frases completas).
- URL da tela (opcional); ambiente (opcional); console **sem PII** (opcional).

### Bug (backend)

- O que aconteceu (req/res **sem token**).
- Passos; endpoint/módulo (opcional); log sem PII (opcional); onde (H2 / local / produção).

### Feature / enhancement (front e backend)

- Problema (situação de quem usa).
- Proposta.
- **Plano de implementação** (obrigatório).
- **Como será provado** (obrigatório).
- Backend opcional: impacto em dados/migrações/contrato.
- Front opcional: alternativas; se o plano cita view no DS vs container no front.

### Design system

Sem `ISSUE_TEMPLATE` formal no clone documentado: título claro + problema/proposta + plano + prova. Código/commits/branches em **inglês**; copy de usuário em pt-BR.

## Formatação do rascunho

```markdown
# Rascunho — issue <bug|enhancement> · <repo curto>

**Repo:** Rede-ENois/<repo>  
**Tipo:** bug | enhancement  
**Label:** bug | enhancement  
**Status:** só .md neste Project (não criada no Git)

---

## <Título curto da issue>

### O que aconteceu / Problema

…

### Passos para reproduzir
(só bug; omitir em feature)

1. …
2. …

### Proposta
(só feature)

…

### Plano de implementação
(feature; bug só se NIO pedir escopo de fix)

…

### Como será provado
(feature; em bug: como validar o fix / repro)

…
```

Tom: **1ª pessoa do singular** quando NIO reporta o que testou; sem agradecer bots; sem “nós” salvo pedido.

## Depois da issue (ponteiro)

Não abrir branch/PR nesta skill salvo NIO pedir. Quando for implementar: branch a partir de `qa` (`fix/…` ou `feat/…`), PR **para `qa`**, issue referenciada; ver [`fluxo-issues-e-branches.md`](../../fluxo-issues-e-branches.md). Planos longos: `/Users/nio/projs/asddia/Enois/planos/<tipo>-<n>-….md`.

## Checks

- Sem segredo, token, `.env` ou PII no corpo.
- Feature sem plano + prova → incompleta; não abrir.
- Repo errado (UI no backend ou o contrário) → corrigir antes de criar.
- Sem `Co-authored-by` Cursor em commits relacionados.

## References

- [`../../fluxo-issues-e-branches.md`](../../fluxo-issues-e-branches.md)
- [`../../padroes-codigo-e-contribuicao.md`](../../padroes-codigo-e-contribuicao.md)
- [`../enois-github-comment-draft/SKILL.md`](../enois-github-comment-draft/SKILL.md)
- Preferências do Project (store-local `preferences.md`; remapear fora do Project Enois).
