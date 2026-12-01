# Skills de agentes — Project Enois

Estas skills são playbooks para agentes Cursor (ou compatíveis) no ecossistema Rede ÉNóis / Project Enois. As normas oficiais continuam nos `CONTRIBUTING` / `AGENTS` dos repos Rede-ENois; este material é comunitário.

| Skill | Propósito |
| --- | --- |
| [enois-pr-comments-review](./enois-pr-comments-review/SKILL.md) | Triar comentários e reviews de PRs Enois (vermelho→verde) em `.md` efêmero. |
| [enois-github-comment-draft](./enois-github-comment-draft/SKILL.md) | Rascunhar resposta em PR/issue para NIO aprovar antes de publicar. |
| [enois-open-issue](./enois-open-issue/SKILL.md) | Rascunhar e (só após confirmação) abrir issues nos repos Rede-ENois. |

## Uso fora do Project Enois

Caminhos absolutos de store (`/cursor/stores/self/...`) nas skills originais foram remapeados aqui para docs relativos deste repo quando existiam (ex.: [`fluxo-issues-e-branches.md`](../fluxo-issues-e-branches.md)). Preferências e mídia do Project continuam store-local — remapear se o agente não tiver o Context do Project.
