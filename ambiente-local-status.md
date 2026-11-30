# Ambiente local — status (Mac mini Bruno)

Atualizado: **30/11/2026 10:17 America/Sao_Paulo** (caminho oficial com `NODE_AUTH_TOKEN` / `read:packages`).  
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

| Passo oficial (README / CONTRIBUTING) | Status |
| --- | --- |
| `NODE_AUTH_TOKEN` / `read:packages` + `.npmrc` GitHub Packages | **OK** — `gh` com `read:packages`; probe packages HTTP 200 |
| `npm install` (DS de `npm.pkg.github.com`) | **OK** — `@rede-enois/design-system@0.48.5` |
| Backend `:8081` + `--server.servlet.context-path=/api` | **OK** |
| `BACKEND_TARGET=http://localhost:8081 npm run dev` | **OK** — Vite `:8080` |
| Smoke home + proxy `/api` | **OK** |

**Veredito: CONFORME** com o caminho oficial da Rede (sem tarball/`file:`).

## O que está rodando agora

| Serviço | URL | Notas |
| --- | --- | --- |
| Backend (H2, `context-path=/api`) | `http://localhost:8081` | `./mvnw spring-boot:run` + args |
| Frontend (Vite) | `http://localhost:8080/` | `BACKEND_TARGET=http://localhost:8081 npm run dev` |

### Smoke (30/11/2026 ~10:17 America/Sao_Paulo)

- `GET http://localhost:8081/api/actuator/health` → **200** `UP`
- `GET http://localhost:8081/api/version` → **200** `0.0.1-SNAPSHOT` / `UP`
- `GET http://localhost:8080/` → **200** (HTML pt-BR)
- `GET http://localhost:8080/api/actuator/health` → **200** `UP` (proxy Vite → backend)

## Como (re)iniciar

```bash
export NODE_AUTH_TOKEN="$(gh auth token)"   # ou PAT com read:packages
export PATH="/opt/homebrew/opt/openjdk@25/bin:$PATH"
export JAVA_HOME="/opt/homebrew/opt/openjdk@25"

# backend
cd /Users/nio/projs/asddia/Enois/enois-backend
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments="--server.port=8081 --server.servlet.context-path=/api"

# front
cd /Users/nio/projs/asddia/Enois/enois-frontend
npm install
BACKEND_TARGET=http://localhost:8081 npm run dev
```

## Runtime

- **JDK:** Homebrew `openjdk@25` (`/opt/homebrew/opt/openjdk@25`) — sem sudo
- **Node:** v24.15.0
- **Auth packages:** via `gh auth token` (scope inclui `read:packages`); não commitar o valor

Nota: `package-lock.json` do front pode aparecer modificado após o install local; **não** abrir PR Rede-ENois por isso.

Issues/PRs Rede-ENois: não abertos.
