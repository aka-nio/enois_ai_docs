# Ambiente local — status (Mac mini Bruno)

Atualizado: **30/11/2026 10:08 America/Sao_Paulo** (auditoria conformidade README/CONTRIBUTING).  
Máquina: self-hosted worker · workspace `/Users/nio/projs/asddia/Enois`.

## Clones (absolutos)

| Repo | Path | Branch |
| --- | --- | --- |
| enois-backend | `/Users/nio/projs/asddia/Enois/enois-backend` | `qa` |
| enois-frontend | `/Users/nio/projs/asddia/Enois/enois-frontend` | `qa` |
| enois-design-system | `/Users/nio/projs/asddia/Enois/enois-design-system` | `qa` |
| enois_ai_docs | `/Users/nio/projs/asddia/Enois/enois_ai_docs` | `main` |
| Api-gateway | `/Users/nio/projs/asddia/Enois/Api-gateway` | `main` |
| enois-cli | `/Users/nio/projs/asddia/Enois/enois-cli` | `main` |

## Veredito de conformidade

| Passo oficial (README / CONTRIBUTING front + bugfixing doc) | Status |
| --- | --- |
| Backend `:8081` + `--server.servlet.context-path=/api` | **OK** — health/version UP |
| `BACKEND_TARGET=http://localhost:8081 npm run dev` | **Bloqueado** — front sem DS oficial instalado |
| `export NODE_AUTH_TOKEN=…` + `npm install` com `.npmrc` GitHub Packages | **FALHA** — `E401` sem token/`read:packages` |
| Smoke home + proxy Vite→API | **Não** (front parado após remoção do workaround) |

**Veredito: NÃO CONFORME** até NIO fornecer `NODE_AUTH_TOKEN` com scope `read:packages`.

Workaround anterior (`file:…tgz` + `.npmrc` placeholder) foi **revertido** (`git checkout` em front/DS). Repos limpos; `node_modules/@rede-enois` removido de propósito.

## O que está rodando agora

| Serviço | URL | Estado |
| --- | --- | --- |
| Backend (H2, `context-path=/api`) | `http://localhost:8081` | **UP** — smoke OK |
| Frontend Vite | `http://localhost:8080/` | **parado** (aguarda install oficial) |

Smoke backend (30/11/2026 ~10:08 America/Sao_Paulo):

- `GET http://localhost:8081/api/actuator/health` → `{"status":"UP"}`
- `GET http://localhost:8081/api/version` → `0.0.1-SNAPSHOT` / `UP`

## Prova do bloqueio oficial

```text
npm install @rede-enois/design-system@^0.48.5
→ npm error code E401
→ 401 Unauthorized - GET https://npm.pkg.github.com/@rede-enois%2fdesign-system
→ unauthenticated: User cannot be authenticated with the token provided.
```

`gh` atual (`aka-nio`): scopes `admin:public_key`, `gist`, `read:org`, `repo`, `workflow` — **sem `read:packages`**. `NODE_AUTH_TOKEN` unset no ambiente.

## Pedido a NIO (obrigatório para conformidade)

Não inventar secret. Precisamos de um destes:

1. **PAT** (classic ou fine-grained) com `read:packages`, exportado no Mac mini:
   ```bash
   export NODE_AUTH_TOKEN=<PAT>   # nunca commitar; preferir shell profile / secret do host
   ```
2. Ou refresh do `gh` com o scope e reuso do token:
   ```bash
   gh auth refresh -h github.com -s read:packages   # device flow no browser
   export NODE_AUTH_TOKEN="$(gh auth token)"
   ```

Depois, caminho oficial:

```bash
cd /Users/nio/projs/asddia/Enois/enois-frontend
npm install
BACKEND_TARGET=http://localhost:8081 npm run dev
```

Backend (se cair):

```bash
export PATH="/opt/homebrew/opt/openjdk@25/bin:$PATH"
export JAVA_HOME="/opt/homebrew/opt/openjdk@25"
cd /Users/nio/projs/asddia/Enois/enois-backend
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments="--server.port=8081 --server.servlet.context-path=/api"
```

## Runtime

- **JDK:** Homebrew `openjdk@25` (`/opt/homebrew/opt/openjdk@25`) — sem sudo
- **Node:** v24.15.0
- **sudo:** não necessário para este fluxo

Issues/PRs Rede-ENois: não abertos.
