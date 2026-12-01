---
name: enois-pr-comments-review
description: >-
  Review comments and reviews on an open Rede-ENois (or aka-nio fork) pull
  request, especially feedback from the org code-review agent (kof-agent-worker)
  that NIO only sees on the PR. Use when NIO asks to review, analyze, triage, or
  act on PR comments/reviews for any Enois repo. Always produce an ephemeral
  color-coded triage .md (red→green by criticality) for NIO to read — do not
  persist it as a Project docs deliverable unless asked. The .md must be
  human-readable prose with careful formatting, never a dense bullet dump.
---

# Enois PR comments review

## Trigger

NIO asks to revise, analisar, triar ou responder comentários/reviews de um PR aberto de qualquer repo Enois (`Rede-ENois/*` ou fork `aka-nio/*`).

## Context

- Code review agent da org: **`kof-agent-worker[bot]`** (App kof-agent-worker). NIO só tem acesso a esse review via a página do PR — trate o corpo do review + comentários inline como fonte primária.
- Humanos (ex.: `melmonfre`, `lunalully`) podem endossar o kof agent sem repetir o diff; um “concordo / ajeita” conta como **pedido de mudança** se o bot listou correções.
- PRs de fork costumam ter CI em `action_required` até alguém da org aprovar workflows; vermelho de testes flaky na `qa` pode não ser do diff.

## Workflow

1. **Resolve o PR** — owner/repo + número (URL ou branch). Default org `Rede-ENois`; head pode ser `aka-nio/<repo>`.
2. **Fetch completo** (GitHub MCP / `gh`):
   - conversation comments (`list_pull_request_comments` / issue comments)
   - reviews (`list_pull_request_reviews`) — incluir `APPROVED`, `CHANGES_REQUESTED`, `COMMENTED`
   - inline review comments (`list_pull_request_review_comments`)
   - opcional: check runs / CI se o review citar vermelho
3. **Priorize autores**: kof-agent-worker → code owners / collaborators → autor do PR → bots de CI.
4. **Classifique cada item**, escala **vermelho → verde**:
   - **Must-fix** (vermelho `#DC2626`) — pedido explícito de mudança no código ou contrato
   - **Should-fix** (laranja `#EA580C`) — melhoria apontada sem bloquear merge por si só
   - **Advisory** (âmbar `#CA8A04`) — observação, risco, follow-up opcional
   - **Process/CI** (azul `#2563EB`) — rebase, approve workflows, flaky fora do diff, política de merge
   - **Noise / OK** (verde `#16A34A`) — elogio, ack, duplicata, ou ponto já resolvido
5. **Cruze humano ↔ bot** — se um humano pede para “ajeitar os pontos do kof”, mapeie cada ponto do review mais recente do bot para Must-fix / Should-fix / Process.
6. **Gere o triage `.md` efêmero** (obrigatório) — ver conteúdo + formatação abaixo. Destino: Canvas (preferido para leitura colorida) e/ou corpo da mensagem. **Não** grave em `docs/` nem no repo a menos que NIO peça para guardar.
7. **Não implemente** até NIO pedir o fix (salvo se o pedido já incluir “aplica / corrige”). PRs novos continuam com `WIP:` até NIO liberar após teste local via web.
8. **Atualize o tracker** do Project (notas do task do PR) com o resumo acionável.

## Triage `.md` — conteúdo (não resumir)

Para **cada** achado acionável (Must-fix / Should-fix / Advisory com impacto), cubra estes três blocos em prosa:

1. **Problema** — o que está errado, por que importa, contrato/código de erro, trechos citados pelo review quando existirem.
2. **Como replicar** — passos concretos na **UI real** (e API só se o review citar payload). Se a opção/controle não existir na tela descrita, diga isso de frente e marque o achado como não reproduzível pelo caminho de produto (rebaixe ou mova para Advisory/Noise), em vez de inventar um fluxo.
3. **Módulos tocados** — caminhos/arquivos, camadas (front composer, `cross-post`, backend `PublishPostService`, testes, etc.) e o que cada um precisa mudar ou já está certo.

Pontos Process/CI e Noise/OK podem ser mais curtos, mas ainda nomeiam o sintoma e o escopo (ex.: qual job/teste).

## Triage `.md` — formatação (leitura humana)

A skill **não pode** entregar Markdown com formatação ruim. O objetivo do arquivo é leitura confortável, não densidade.

**Prosa primeiro**

- Cada bloco (**Problema.** / **Como replicar.** / **Módulos tocados.**) começa com o rótulo em negrito numa linha própria, depois **parágrafos** com linha em branco entre eles.
- Não comprimir problema + causa + efeito numa única linha-telegráfica.
- Códigos de erro e paths em `` `backticks` ``; não gritar com CAPS fora de literais.

**Listas**

- Listas numeradas só em **Como replicar**, e só quando há ≥2 passos distintos.
- Cada item da lista é uma **frase completa** (maiúscula, verbo, ponto final). Nunca “1. Conta com perfil…” sem verbo de ação claro no passo.
- Linha em branco **antes** da lista e **depois** da lista (e entre itens se o renderer colapsar).
- Em **Módulos tocados**, preferir um parágrafo por módulo (`**path** — o que muda.`) em vez de bullet denso `- path — texto`. Se usar lista, cada bullet é uma frase completa com path em backticks.
- Proibido: parede de bullets; lista numerada colada no rótulo sem parágrafo introdutório; misturar vários achados num único `###`.

**Estrutura**

- Um `###` por achado; seções de criticidade com `<span style="color:…">`.
- Ordem: Must-fix → Should-fix → Advisory → Process/CI → Noise. Omita seções vazias.
- Cabeçalho curto (veredito, fonte, link do PR); detalhe só nos achados.
- **Próximo passo** = um parágrafo, não lista.

**Canvas**

- Mesma hierarquia e o **mesmo nível de detalhe e ritmo de prosa** (parágrafos, não cards de uma linha).
- Pills: `deleted`/`danger` → Must-fix, `warning` → Should-fix, info/âmbar → Advisory, azul → Process, `success` → Noise/OK.
- Linke o canvas na resposta curta do chat.

### Template

```markdown
# Triage — PR #<n> · <repo curto>

**Veredito:** <sim/não — há pedido de mudança?>

**Fonte:** kof-agent-worker · humanos · …

**PR:** <url>

## <span style="color:#DC2626">Must-fix</span>

### <título do achado>

**Problema.**

<parágrafo 1: o que quebra e o efeito para quem usa.>

<parágrafo 2: causa técnica, contratos e códigos de erro literais.>

**Como replicar.**

Introdução em uma frase (cenário / precondições), se ajudar.

1. Primeiro passo como frase completa.
2. Segundo passo como frase completa.
3. O que observar no fim (erro, UI, estado).

Se não for reproduzível como bug de produto, um parágrafo: “Não se aplica …” e o motivo.

**Módulos tocados.**

**`caminho/arquivo.ts`** — O que precisa mudar (ou por que já está certo), em frase completa.

**`outro/modulo`** — …

Quem: <autor> · [review](<url>)

## <span style="color:#EA580C">Should-fix</span>

### …

## <span style="color:#CA8A04">Advisory</span>

### …

## <span style="color:#2563EB">Process / CI</span>

### …

## <span style="color:#16A34A">Noise / OK</span>

### …

## Próximo passo

<um parágrafo sugerindo o que NIO pode autorizar em seguida.>
```

## Output (chat)

Entregue o triage completo (canvas e/ou bloco `.md` bem formatado). No chat, só uma linha de veredito + link do canvas/PR. Não cole o review inteiro do kof; **traduza** para problema / replicar / módulos com a formatação acima. Antes de enviar, releia o `.md`: se parecer “notas de reunião” ou lista sem ar, reescreva. Se NIO (ou a UI) contradisser a reprodução do review, **corrija o triage na hora**: reclassifique o achado e não deixe Must-fix fantasma.

## Checks

- Reviews `COMMENTED` do kof **podem** carregar Must-fix mesmo sem `CHANGES_REQUESTED`.
- `APPROVE` antigo **não** cancela um review posterior com achados.
- Cite códigos de API/erro exatamente como no review (`BUSINESS_NOT_IN_COMMUNITY`, etc.).
- Must-fix exige caminho de produto viável na UI (ou evidência de outro cliente enviando o payload). Review que assume controle inexistente na tela → Advisory/Noise após checagem.
- Sem `Co-authored-by` Cursor em commits Enois.
- Planos de implementação, se NIO pedir, em `/Users/nio/projs/asddia/Enois/planos/<tipo>-<issue>-….md`.

## References

- Preferências do Project (store-local `preferences.md`; remapear fora do Project Enois).
- Fluxo issues/branches: [`../../fluxo-issues-e-branches.md`](../../fluxo-issues-e-branches.md)
