# Ambiente local — status (Mac mini Bruno)

Atualizado: **30/11/2026 10:46 America/Sao_Paulo** (e-mail de signup → Mailpit OK).  
Máquina: self-hosted worker · workspace `/Users/nio/projs/asddia/Enois`.

## Rodando

| Serviço | URL |
| --- | --- |
| Backend | `http://localhost:8081` (`/api`) |
| Frontend | `http://localhost:8080/` |
| Mailpit UI | `http://localhost:8025/` |
| Mailpit SMTP | `localhost:1025` |

## Fix e-mail (Mailpit vazio)

**Causa:** no restart anterior `spring.mail.username` foi deixado **vazio** (para desligar auth SMTP). `EmailService` usa esse valor como **From** → `AddressException: Illegal address` → log `emailSent=false`, Mailpit sem mensagens. SMTP `:1025` e origem `:8080` já estavam OK.

**Correção:** From válido + SMTP Mailpit sem auth/TLS + front URL:

```bash
--spring.mail.host=localhost
--spring.mail.port=1025
--spring.mail.username=suporte@enois.ia.br   # From; NÃO deixar vazio
--spring.mail.password=
--spring.mail.properties.mail.smtp.auth=false
--spring.mail.properties.mail.smtp.starttls.enable=false
--spring.mail.properties.mail.smtp.starttls.required=false
--rede.frontend.url=http://localhost:8080
```

(+ allowlist `http://localhost:8080`, `REDE_SECURITY_ENCRYPTION_KEY` local p/ desafio de soma.)

**Prova (30/11 ~10:45 America/Sao_Paulo):** signup com challenge → `201` `emailSent=true` → Mailpit 1 mensagem, subject “Confirme seu e-mail no Énóis”, From `suporte@enois.ia.br`, link `http://localhost:8080/auth/verify?token=…`.

## Signup na UI

1. `http://localhost:8080/entrar` → cadastro + desafio de soma (≥3s).
2. Abrir `http://localhost:8025` → e-mail → “Confirmar meu e-mail”.
3. Login com e-mail/senha.

Mailpit: `docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d mailpit` (só `mailpit`).

Issues/PRs Rede-ENois: não abertos.
