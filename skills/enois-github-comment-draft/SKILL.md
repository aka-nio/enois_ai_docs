---
name: enois-github-comment-draft
description: >-
  Draft a reply or comment for Rede-ENois (or aka-nio fork) GitHub PRs/issues as
  an ephemeral, human-readable .md for NIO to preview and approve before any
  post. Use when NIO asks to responder, comentar, or reply on a Rede/Enois PR
  or issue. Never publish to GitHub until NIO explicitly confirms.
---

# Enois GitHub comment draft

## Trigger

NIO pede para **responder**, **comentar** ou **subir** um comentário em PR/issue de repo Rede-ENois / fork aka-nio (ex.: após triage de reviews, ou com evidência local).

## Invariante

**Nunca** criar rascunho, draft review, nem comentário no GitHub (`gh`, API, MCP). O rascunho vive **só** em `.md`/canvas neste Project. Publicar no Git **somente** se NIO pedir de forma explícita (“pode subir”, “posta”, “confirma”, “ok enviar”).

## Workflow

1. **Resolve o alvo** — owner/repo, número do PR ou issue, e se é comentário de conversa, reply a um review, ou review comment inline.
2. **Reúna o contexto** — triage recente (`enois-pr-comments-review`), pedidos humanos (melmonfre etc.), evidências (prints em `media/`, logs). Se faltar print e NIO apontar uma URL local, capture no Mac mini e anexe ao rascunho.
3. **Formalize o rascunho `.md` efêmero** — ver formatação abaixo. Destino: Canvas e/ou bloco na mensagem. **Não** grave em `docs/` nem no repo salvo pedido.
4. **Mostre para NIO** — veredito de uma linha + link do canvas/bloco. Peça confirmação explícita para publicar.
5. **Só após confirmação** — tente publicar o texto **exatamente** como aprovado. Se cloud der 403 (sem write em `Rede-ENois`) ou o worker local demorar: **não espere** — entregue o markdown final num bloco copiável para NIO colar no GitHub e pare o publish automático.
6. **Atualize o tracker** (rascunho / publicado por NIO / URL se houver).

## Conteúdo do rascunho

Prosa em português, **primeira pessoa do singular** (NIO testou / NIO fala). Tom direto, sem formalidade vazia.

- **Não** agradecer “pelo ping”, nem tratar o kof agent como pessoa (sem “obrigado ao kof”).
- **Não** usar “nós/vamos” salvo NIO pedir; o default é “eu”.
- Só o que NIO pediu no rascunho (ex.: um parágrafo de evidência) — sem anunciar o que o PR vai ou não tratar, a menos que NIO peça.
- @ humanos quando fizer sentido; evidência de UI/API com códigos literais.

Não cole triage interno no texto público.

## Formatação do `.md` de preview (leitura humana)

Mesmo bar da skill de triage: **prosa primeiro**, formatação cuidadosa.

- Parágrafos com linha em branco entre eles.
- Listas só quando ajudam (passos ou pontos distintos); cada item = frase completa.
- Paths e códigos em `` `backticks` ``.
- Imagens no preview: path de mídia do Project (ex. store-local `media/<arquivo>.png`); remapear fora do Project. No comentário GitHub, após aprovação, anexar/upload conforme a ferramenta permitir e manter a mesma legenda.
- Cabeçalho interno do preview (não sobe ao GitHub):

```markdown
# Rascunho — comentário PR #<n> · <repo>

**Alvo:** <url do PR ou do review>  
**Tipo:** comentário de conversa | reply ao review | …  
**Status:** aguardando confirmação de NIO (não publicado)

---

<!-- corpo que será publicado a partir daqui -->

…
```

Tudo **acima** do `---` / marcador é meta do Project. Abaixo: corpo (pode ir como **citação** `>` no GitHub) e, se NIO pedir, uma seção **Sua resposta** (área em branco entre marcadores) para ele escrever direto no `.md`. No “pode subir”, empacote citação + resposta numa só mensagem.

## Canvas

Preferir **Canvas** como superfície editável: corpo em citação + **`TextArea` com `useCanvasState("reply", "")`** para NIO escrever na UI formatada (o bloco `.md` do chat **não** é editável). Linke o canvas no chat.

**Limitação:** `ReadCanvas` devolve só o source — **não** o valor de `useCanvasState`. No “pode subir”, se o `reply` não estiver no chat, **peça a NIO para colar a resposta uma vez** e só então publique. Não invente a parte dele.

## Checks

- Sem publish sem confirmação explícita.
- Sem `Co-authored-by` Cursor (irrelevante em comentário, mas commits continuam limpos).
- Não inventar UI: se o print mostra ausência de controle, diga isso; não prometa fix de fluxo inexistente.
- Repos: `Rede-ENois/*` e forks `aka-nio/*`.

## References

- Triage de reviews: [`../enois-pr-comments-review/SKILL.md`](../enois-pr-comments-review/SKILL.md)
- Preferências do Project (store-local `preferences.md`; remapear fora do Project Enois).
