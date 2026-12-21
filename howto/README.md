# HowTo — contribuir nos projetos ÉNóis

Guia prático (português simples) para começar a contribuir. Material comunitário NIO / Project Enois — **não** substitui `CONTRIBUTING.md` / `AGENTS.md` oficiais da [Rede-ENois](https://github.com/Rede-ENois).

Atualização: 21/12/2026 (America/Sao_Paulo). Pin do DS no front `main`: **`^0.52.5`** (`qa` já está em **`^0.52.6`**).

## Como os projetos se encaixam

```mermaid
flowchart TB
  pessoa["Pessoa no browser / CLI"]
  front["enois-frontend<br/>orquestra: rotas, dados, auth"]
  ds["enois-design-system<br/>desenha: ui / patterns / domain"]
  api["enois-backend<br/>regras, sessão, DB"]
  docs["enois_ai_docs<br/>notas + HowTo NIO"]
  pkg["GitHub Packages<br/>@rede-enois/design-system"]

  pessoa --> front
  front -->|"importa pacote"| ds
  ds -->|"publica"| pkg
  pkg -->|"npm install"| front
  front -->|"HTTP /api + cookies"| api
  docs -.->|"estuda e aponta"| front
  docs -.->|"estuda e aponta"| ds
  docs -.->|"estuda e aponta"| api
```

| Projeto | O que faz | Guia HowTo |
| --- | --- | --- |
| [enois-frontend](https://github.com/Rede-ENois/enois-frontend) | App web — liga views do DS aos dados da API | [frontend.md](./frontend.md) |
| [enois-design-system](https://github.com/Rede-ENois/enois-design-system) | Pacote de UI publicado no GitHub Packages | [design-system.md](./design-system.md) |
| [enois_ai_docs](https://github.com/aka-nio/enois_ai_docs) | Notas de estudo/colaboração (este repo) | [ai-docs.md](./ai-docs.md) |
| enois-backend | API canônica (Java) | Detalhe em [modulos-e-ambiente-dev.md](../modulos-e-ambiente-dev.md) (HowTo dedicado: ainda não) |

## Fluxo mental em uma frase

Issue com plano → branch a partir de `qa` → implementar **um** assunto → checks verdes → PR para `qa` (WIP/draft ok no fluxo NIO) → revisão humana → mantenedor promove `qa` → `main`.

## Leitura complementar

- Mapa e setup longo: [modulos-e-ambiente-dev.md](../modulos-e-ambiente-dev.md)
- Issues/branches: [fluxo-issues-e-branches.md](../fluxo-issues-e-branches.md)
- Gitflow/deploy: [gitflow-e-ambientes.md](../gitflow-e-ambientes.md)
- Contrato DS: [design-system-contrato.md](../design-system-contrato.md)
- Padrões: [padroes-codigo-e-contribuicao.md](../padroes-codigo-e-contribuicao.md)
