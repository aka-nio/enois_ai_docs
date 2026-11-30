# Ambiente local — status (Mac mini Bruno)

Atualizado: **30/11/2026 10:28 America/Sao_Paulo** (Mailpit ON + stack conforme).  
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

## Veredito

**CONFORME** (npm oficial + `BACKEND_TARGET` + `context-path=/api`) e **Mailpit ligado** para signup/verify.

## O que está rodando agora

| Serviço | URL | Notas |
| --- | --- | --- |
| Backend (H2, `context-path=/api`) | `http://localhost:8081` | mail → `localhost:1025` (sem auth/TLS) |
| Frontend (Vite) | `http://localhost:8080/` | `BACKEND_TARGET=http://localhost:8081` |
| Mailpit UI | `http://localhost:8025/` | container `rede-mailpit` |
| Mailpit SMTP | `localhost:1025` | ESMTP banner OK |

### Smoke (30/11/2026 ~10:28 America/Sao_Paulo)

- Backend health/version → **UP**
- Front home → **200**; proxy `/api/actuator/health` → **200**
- Mailpit UI → **200**; SMTP → `220 … Mailpit ESMTP Service ready`

## Mailpit (obrigatório p/ cadastro / e-mail)

```bash
cd /Users/nio/projs/asddia/Enois/enois-backend
# só mailpit — não sobe o serviço "rede" (Spring já no host)
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d mailpit
```

Backend no host precisa casar SMTP com o Mailpit (defaults do app são `:587`+STARTTLS):

```bash
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments="--server.port=8081 --server.servlet.context-path=/api \
    --spring.mail.host=localhost --spring.mail.port=1025 \
    --spring.mail.username= --spring.mail.password= \
    --spring.mail.properties.mail.smtp.auth=false \
    --spring.mail.properties.mail.smtp.starttls.enable=false \
    --spring.mail.properties.mail.smtp.starttls.required=false"
```

Fluxo: cadastrar na UI → abrir `http://localhost:8025` → link de verify → login.

## Como (re)iniciar front

```bash
export NODE_AUTH_TOKEN="$(gh auth token)"
cd /Users/nio/projs/asddia/Enois/enois-frontend
BACKEND_TARGET=http://localhost:8081 npm run dev
```

## Runtime

- **JDK:** `openjdk@25` Homebrew · **Node:** v24.15.0 · **Docker Desktop** (ligado p/ Mailpit)
- Issues/PRs Rede-ENois: não abertos
