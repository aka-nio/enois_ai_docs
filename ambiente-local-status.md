# Ambiente local — status (Mac mini Bruno)

Atualizado: **30/11/2026 10:40 America/Sao_Paulo** (origem `localhost:8080` liberada).  
Máquina: self-hosted worker · workspace `/Users/nio/projs/asddia/Enois`.

## Clones

| Repo | Path | Branch |
| --- | --- | --- |
| enois-backend | `/Users/nio/projs/asddia/Enois/enois-backend` | `qa` (local dirty: `application-dev.properties` +`:8080`) |
| enois-frontend | `/Users/nio/projs/asddia/Enois/enois-frontend` | `qa` |
| enois-design-system | `/Users/nio/projs/asddia/Enois/enois-design-system` | `qa` |
| enois_ai_docs | `/Users/nio/projs/asddia/Enois/enois_ai_docs` | `main` |
| Api-gateway / enois-cli | sob `/Users/nio/projs/asddia/Enois/` | `main` |

## Rodando

| Serviço | URL |
| --- | --- |
| Backend | `http://localhost:8081` (`context-path=/api`, mail→1025, trusted `:8080`) |
| Frontend | `http://localhost:8080/` |
| Mailpit UI | `http://localhost:8025/` |
| Mailpit SMTP | `localhost:1025` |

## Fix: ORIGIN_NOT_ALLOWED no signup

**Causa:** Vite em `http://localhost:8080` manda `Origin` / `X-Client-Origin: http://localhost:8080`, mas `application-dev` só confiava em `http://localhost:5173`.  
**Chicken-egg:** `/developers/origins` exige sessão (`DeveloperOriginController`) — sem login não cadastra origem.

**Correção local (allowlist, caminho documentado):**
- Patch em `enois-backend/src/main/resources/application-dev.properties`: CORS + `rede.origins.trusted` incluem `http://localhost:8080` (mantém `:5173`).
- Backend reiniciado com os mesmos valores + `REDE_SECURITY_ENCRYPTION_KEY` local (signup challenge; chave em `/Users/nio/projs/asddia/Enois/.local/rede-security-encryption-key`, chmod 600 — **não** commitar).

**Prova:** `POST /api/auth/signup` com `Origin: http://localhost:8080` → **não** mais `ORIGIN_NOT_ALLOWED`; CORS `Access-Control-Allow-Origin: http://localhost:8080`. Sem captcha via curl → `SIGNUP_CAPTCHA_REQUIRED` (esperado). `GET /api/auth/config` → `captchaMode: "CHALLENGE"`.

**Não** abrir PR Rede-ENois por enquanto (pedido do Project); patch só no clone local.

## Como fazer signup na UI

1. Abrir `http://localhost:8080/entrar` (cadastro).
2. Resolver o **desafio de soma** (modo `CHALLENGE` — Turnstile off no local).
3. Enviar → tela “Confirme seu e-mail”.
4. Abrir `http://localhost:8025` → e-mail → link de verify.
5. Voltar e entrar com e-mail/senha.

Alternativa de allowlist sem editar arquivo (args/env):

```bash
export REDE_SECURITY_ENCRYPTION_KEY="$(cat /Users/nio/projs/asddia/Enois/.local/rede-security-encryption-key)"
./mvnw spring-boot:run -Dspring-boot.run.arguments="--server.port=8081 --server.servlet.context-path=/api \
  --rede.cors.allowed-origins=…,http://localhost:8080 \
  --rede.origins.trusted=…,http://localhost:8080 \
  --spring.mail.host=localhost --spring.mail.port=1025 …"
```

Issues/PRs Rede-ENois: não abertos.
