# HowTo — enois_ai_docs

Como contribuir neste repositório ([aka-nio/enois_ai_docs](https://github.com/aka-nio/enois_ai_docs)): notas de estudo e colaboração do Project Enois / NIO. **Não** é documentação oficial da Rede-ENois.

Índice HowTo: [README.md](./README.md).

## O que é este repo

| Pasta / arquivo | Papel |
| --- | --- |
| `*.md` na raiz | Notas aprofundadas (arquitetura, DS, gitflow, pagamento…) |
| `howto/` | Guias práticos de setup/contribuição (esta pasta) |
| `skills/` | Playbooks espelhados para agentes (issues, reviews, comentários) |

Fontes de verdade dos produtos: `CONTRIBUTING` / `AGENTS` / código dos repos Rede-ENois. Em divergência de data, preferir os repos oficiais e marcar lacunas como **desconhecido**.

Cópias no Project store (`/cursor/stores/…/docs/`) são espelhos de trabalho — **o git deste repo é autoritativo** para as AI docs.

## Setup local

```bash
git clone git@github.com:aka-nio/enois_ai_docs.git
cd enois_ai_docs
# só Markdown — sem npm
```

## Começar um trabalho (fluxo NIO)

```mermaid
flowchart LR
  M["Branch de main"] --> E["Editar notas / HowTo"]
  E --> C["Commit sem trailers Cursor"]
  C --> P["PR WIP: … (draft)"]
  P --> R["NIO revisa / remove WIP"]
```

```bash
git fetch origin
git checkout -b cursor/assunto-curto origin/main   # ou o prefixo que o agente usar
# … editar …
git add -A
git commit -m "docs: descrição curta do que mudou"
git push -u origin HEAD
```

Preferências do Project:

- Título de PR começa com **`WIP:`**; draft quando o forge permitir.
- **Nunca** `Co-authored-by: Cursor` / `cursoragent` / trailers de bot Cursor.
- Preferir editar notas existentes a duplicar conteúdo.
- Não inventar comportamento de produto — citar SHA/versão ou marcar desconhecido.
- Skills sob `skills/`: manter espelho; não inventar playbook novo sem pedido.

## O que costuma entrar numa sync

1. Relê commits recentes de `enois-frontend` / `enois-design-system` (e AGENTS/CONTRIBUTING).
2. Atualiza versões pinadas, entrypoints, fluxos e desalinhamentos nas notas.
3. Estende `howto/` se o caminho de contribuição mudou.
4. Changelog curto no corpo da PR.

## Links úteis

- Índice geral: [../README.md](../README.md)
- Status de sync no Project (quando existir): `docs/ai-docs-sync-status.md` no store do Project
