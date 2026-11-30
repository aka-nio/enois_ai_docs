# Ambiente local — status (Mac mini Bruno)

Atualizado: **29/11/2026 23:24 America/Sao_Paulo** (ENO-8 alinhamento CONTRIBUTING/README).  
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

## O que está rodando agora

| Serviço | URL / porta | Notas |
| --- | --- | --- |
| Backend (Spring, H2, `context-path=/api`) | `http://localhost:8081` | `./mvnw spring-boot:run` + `--server.servlet.context-path=/api` |
| Frontend (Vite) | `http://localhost:8080/` | `BACKEND_TARGET=http://localhost:8081 npm run dev` |

### Smoke (ok)

- `GET http://localhost:8081/api/actuator/health` → **200** `{"status":"UP"}`
- `GET http://localhost:8081/api/version` → **200** `0.0.1-SNAPSHOT` / `UP`
- `GET http://localhost:8080/` → **200** (HTML pt-BR)
- Proxy Vite → API: `GET http://localhost:8080/api/actuator/health` → **200** `UP`

### Runtime

- **JDK:** Homebrew `openjdk@25` (`/opt/homebrew/opt/openjdk@25`) — fórmula, **sem sudo**. Temurin cask pediria `sudo` (não usado).
- **Node:** v24.15.0
- Log backend: `/tmp/enois-backend.log` (também no terminal do agent)

## Caminho oficial (README / CONTRIBUTING do front)

Fonte: [enois-frontend README — Como rodar localmente](https://github.com/Rede-ENois/enois-frontend/blob/qa/README.md) e `CONTRIBUTING.md`. **Preferir sempre este caminho.** Não inventar token; usar PAT/`gh auth token` com `read:packages`.

```bash
export NODE_AUTH_TOKEN=ghp_your_token   # placeholder — trocar pelo token real; nunca commitar
npm install
npm run dev
```

Com API local:

```bash
# backend
./mvnw spring-boot:run -Dspring-boot.run.arguments="--server.port=8081 --server.servlet.context-path=/api"

# front
BACKEND_TARGET=http://localhost:8081 npm run dev
```

## Conformidade deste bring-up (honesto)

| Passo oficial | Feito no Mac mini? |
| --- | --- |
| Backend `:8081` + `context-path=/api` | **Sim** |
| `BACKEND_TARGET=http://localhost:8081 npm run dev` | **Sim** (depois do install) |
| `export NODE_AUTH_TOKEN=…` + `npm install` com `.npmrc` oficial (GitHub Packages) | **Não** — `gh` sem scope `read:packages`; install oficial deu **E401** |
| Smoke health/version + HTML + proxy | **Sim** |

**Veredito:** stack sobe e responde, mas o **install do front não seguiu o guia oficial** — usou paliativo local (abaixo). Até existir `NODE_AUTH_TOKEN`, o ambiente **não está em conformidade** com README/CONTRIBUTING do front.

## Workarounds locais usados (não oficiais; não commitados / não PR)

Só porque faltou `NODE_AUTH_TOKEN`:

1. DS local: `npm version 0.48.5 --no-git-tag-version` + `npm run build` + `npm pack` → `rede-enois-design-system-0.48.5.tgz`
2. Front: `package.json` aponta DS para `file:../enois-design-system/rede-enois-design-system-0.48.5.tgz`
3. Front: `.npmrc` original guardado em `.npmrc.github-packages`; `.npmrc` atual é placeholder sem registry GitHub

**Restaurar o caminho oficial quando o token existir:**

```bash
export NODE_AUTH_TOKEN=ghp_your_token   # ou: export NODE_AUTH_TOKEN="$(gh auth token)" após refresh -s read:packages
cd /Users/nio/projs/asddia/Enois/enois-frontend
git checkout -- package.json package-lock.json .npmrc
cp .npmrc.github-packages .npmrc   # se .npmrc ainda estiver sujo
rm -f .npmrc.bak-local .npmrc.local-workaround
npm ci
BACKEND_TARGET=http://localhost:8081 npm run dev
```

No DS: `git checkout -- package.json package-lock.json` (versão local foi bumpada só para casar com o pin `^0.48.5` do front).

## Blockers para NIO

1. **`NODE_AUTH_TOKEN` ausente (principal)**  
   - `gh` logado como `aka-nio`, scopes atuais: `admin:public_key`, `gist`, `read:org`, `repo`, `workflow` — **falta `read:packages`**.  
   - API org packages → 403.  
   - **O que fazer:** criar PAT (classic ou fine-grained) com `read:packages`, ou `gh auth refresh -h github.com -s read:packages` (device flow no browser), depois:
     ```bash
     export NODE_AUTH_TOKEN="$(gh auth token)"   # após refresh com o scope
     # ou: export NODE_AUTH_TOKEN=<PAT>
     ```
     Preferir persistir no shell profile / secret do Mac mini (não inventar / não colar em chat).  
   - Sem isso o caminho documentado nos guides (`npm install` + `.npmrc` oficial) continua bloqueado; o workaround file:tgz acima é só paliativo local.

2. **sudo (opcional)** — não bloqueia o stack agora. Se quiser Temurin cask no `/Library/Java/...`: `brew install --cask temurin@25` precisa de senha; pedir aprovação antes. `openjdk@25` já basta com `PATH`/`JAVA_HOME`.

3. **Seed H2 (não fatal)** — no boot há `JdbcSQLDataException` em `external_jobs.description` (VARCHAR 5000, valor ~5006). App subiu mesmo assim; health/version ok. Investigar depois se vagas seed importarem.

4. **Porta Vite vs CORS** — front em `:8080`; `application-dev` lista `:5173`. Se aparecer `ORIGIN_NOT_ALLOWED`, ajustar `CORS_ALLOWED_ORIGINS` / `REDE_TRUSTED_ORIGINS` ou a porta do Vite.

## Como reiniciar

```bash
export PATH="/opt/homebrew/opt/openjdk@25/bin:$PATH"
export JAVA_HOME="/opt/homebrew/opt/openjdk@25"

# terminal 1
cd /Users/nio/projs/asddia/Enois/enois-backend
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments="--server.port=8081 --server.servlet.context-path=/api"

# terminal 2
cd /Users/nio/projs/asddia/Enois/enois-frontend
BACKEND_TARGET=http://localhost:8081 npm run dev
```

Issues/PRs na org Rede-ENois: **não abertos** nesta etapa.
