# Sistema de pagamento / doações — Rede ÉNóis

Material de **estudo e colaboração comunitária** (NIO / Project Enois).  
**Não é documentação oficial da [Rede-ENois](https://github.com/Rede-ENois).**

Fonte: [enois-backend](https://github.com/Rede-ENois/enois-backend) (`docs/DOACOES.md`, pacote `doacoes/`, `application.properties`), [enois-frontend](https://github.com/Rede-ENois/enois-frontend) (`/apoiar`, `doacoesApi`), [enois-design-system](https://github.com/Rede-ENois/enois-design-system) (`support-us`, `doacoes`). Lido em 29/11/2026 (America/Sao_Paulo).

Contrato HTTP geral: [contrato-api.md](./contrato-api.md). Setup: [modulos-e-ambiente-dev.md](./modulos-e-ambiente-dev.md). O que o pagamento **não** concede (tag Contribuinte): [tag-contribuinte.md](./tag-contribuinte.md).

## O que existe (e o que não)

| Canal | Papel | Selo / efeito no perfil |
| --- | --- | --- |
| **Pix pessoal** (conta logada) | Único fluxo que valida doação e libera reconhecimento | **Selo Apoiador** após `CONFIRMADA` |
| Pix estático (chave CNPJ na página) | Fallback para quem **não** está logado; sem vínculo de conta | Sem selo automático |
| Wise (componente no design system) | Link externo em dólar/cartão; a UI avisa que **não** gera o comprovante do selo | Sem selo via app |
| Stripe / assinatura / billing SaaS | **Não encontrado** nos repos públicos pesquisados | — |
| Webhook de PSP / NuPay | **Não há** no módulo `doacoes` (doc e código) | — |
| Moeda interna “faíscas” | Economia de pontos (`COIN_ECONOMY`) | Não é pagamento BRL |

Apoio financeiro **não** se mistura com reputação técnica: a categoria `DONATION` existe no modelo de selos de contribuição, mas **não concede** selo hoje (`docs/CONTRIBUTION_SEALS.md`).

## Provedor e identificação do Pix

Não há integração com API de PSP. O backend monta um **BR Code** (copia-e-cola EMV) com:

1. Chave Pix (CNPJ em dígitos) configurável.
2. Nome e cidade nos campos 59/60.
3. **txid** no campo 62-05: prefixo `ENOIS` + 13 caracteres do alfabeto sem `0/1/I/O` (18 no total). É o que amarra o QR à doação aberta — **não** autentica sozinho quem pagou (qualquer um com o QR pode pagar o mesmo código).

Confirmação exige comprovante com **identificador fim a fim (E2E)** e valor igual ao gerado, ou linha de **entrada** no extrato da conta (admin), ou concessão manual.

## Endpoints

Base: mesma regra de `/api` / cookies / CSRF / origem de [contrato-api.md](./contrato-api.md). Sessão obrigatória nos endpoints de doador (exceto resumo público e selo público).

### Doador (conta logada)

| Método | Path | Função |
| --- | --- | --- |
| `GET` | `/doacoes/pix` | QR vigente; **204** se não há doação aberta |
| `POST` | `/doacoes/pix` | Abre doação; corpo `{ amountCents }`; aposenta a aberta anterior |
| `POST` | `/doacoes/{id}/comprovante` | Cola comprovante; corpo `{ comprovante }` (até 20 000 chars) |
| `GET` | `/doacoes/minhas` | `{ selo, doacoes }` — histórico **sem** linhas `MANUAL` |
| `GET` | `/doacoes/resumo` | Público: `{ confirmed }` = contagem de dinheiro confirmado (sem manuais) |
| `GET` | `/users/{username}/apoiador` | Público: `{ apoiador: boolean }` |

Cliente tipado: `doacoesApi` em `enois-frontend/src/lib/api/doacoes.ts`. Tela: `/apoiar` + `DoacaoPixPessoal`.

### Administração

| Método | Path | Função |
| --- | --- | --- |
| `GET` | `/admin/doacoes?status=&offset=&limit=` | Lista (default status `ABERTA`) |
| `POST` | `/admin/doacoes/conferir` | Extrato da conta; `{ texto, dryRun? }` |
| `POST` | `/admin/doacoes/{id}/decisao` | `{ aprovar: true\|false }` |
| `POST` | `/admin/doacoes/sele/{username}` | Selo manual; `{ reason }` obrigatório |

Throttle por conta (janela 1 h): abrir QR 10×, comprovante 20×, conferir 20×, selo manual 30×.

## Estados e origens

```mermaid
stateDiagram-v2
  [*] --> ABERTA: POST doacoes pix
  ABERTA --> CONFIRMADA: comprovante E2E ou extrato ou decisao
  ABERTA --> RECUSADA: novo QR ou decisao negativa
  CONFIRMADA --> [*]
  RECUSADA --> [*]
```

| Status | Significado |
| --- | --- |
| `ABERTA` | Código emitido; aguarda pagamento/prova |
| `CONFIRMADA` | Libera selo Apoiador |
| `RECUSADA` | Código aposentado (novo QR) ou revisão |

| Origem | Quando |
| --- | --- |
| `DOADOR` | Comprovante colado pela pessoa (valor + E2E) |
| `CONTA` | Extrato da conta / decisão admin positiva |
| `REVISAO` | Recusa administrativa |
| `MANUAL` | Selo à mão: valor **0**, não conta como dinheiro |

Valor: **R$ 1,00–R$ 5.000,00** (`MIN_AMOUNT_CENTS` / `MAX_AMOUNT_CENTS`). Janela do QR: **36 h**. Pedir código novo **recusa** o anterior.

## Validação (sem webhook)

```mermaid
flowchart TD
  A[Conta pede QR] --> B[Paga Pix do valor exato]
  B --> C{Comprovante com E2E e valor?}
  C -->|sim| D[CONFIRMADA origem DOADOR]
  C -->|nao| E[Erro 422 ou admin]
  E --> F{Admin cola extrato?}
  F -->|match valor e data| G[CONFIRMADA origem CONTA]
  F -->|sem match legivel| H[POST sele username MANUAL]
  D --> I[Selo Apoiador]
  G --> I
  H --> I
```

Regras de prova:

- Comprovante **não** é persistido (só decisão + IDs Pix em `doacoes_pix_ids`).
- Mesmo E2E em outra conta → `409 DONATION_PROOF_REUSED`.
- Valor diferente → `422 DONATION_AMOUNT_MISMATCH`.
- Sem E2E → `422 DONATION_PROOF_MISSING`.
- Extrato: ignora saída, boleto, TED, DOC, saque, estorno; casa doação aberta por valor (+ data se o extrato traz ano).
- `dryRun=true` na conferência mostra o que faria sem gravar.

Códigos de erro úteis: `DONATION_AMOUNT_REQUIRED`, `DONATION_AMOUNT_OUT_OF_RANGE`, `DONATION_NOT_FOUND`, `DONATION_ALREADY_DECIDED`, `DONATION_PROOF_MULTIPLE`, `DONATION_STATEMENT_*`, `SUPPORTER_SEAL_ALREADY_GRANTED`, `SUPPORTER_ALREADY_CONFIRMED`, `REASON_REQUIRED`, `USER_NOT_FOUND`.

## Formato do comprovante (sem OCR / upload de imagem)

**Não há** serviço de OCR nem upload de JPEG/PNG/PDF no fluxo de doações.

| Pergunta | Resposta no código |
| --- | --- |
| Formatos aceitos | **Texto** colado (JSON string `comprovante`, até 20 000 caracteres). UI: `Textarea` em `DoacaoPessoalCard` |
| JPEG / PNG | **Não** — nenhum `input type=file` / multipart em `/apoiar` ou `POST /doacoes/{id}/comprovante` |
| PDF | **Não** no módulo `doacoes` |
| O que é “extraído” | Parser local `ComprovanteTexto` / `PixStatement` / `EndToEndId`: **valor** (`amountCents`), **ID(s) fim a fim**, data opcional (`dd/MM/yyyy`). Texto **não** é gravado |
| Endpoint | `POST /doacoes/{id}/comprovante` com `{ "comprovante": "…" }` — sessão obrigatória |
| Admin | Mesma ideia: `POST /admin/doacoes/conferir` com `{ "texto": "…" }` (extrato colado) |

Fora de doações (não usado no selo Apoiador): `ResumeImportService` em `POST /me/import/resume` aceita **PDF com texto** (PDFBox) ou `.txt`/`.md` — **não** JPEG/PNG; PDF escaneado (só imagem) falha com orientação para reexportar com texto. PdfBox no módulo `media` renderiza páginas para moderação/portfólio, não extrai comprovante.

## Falha e “retry”

| Situação | Comportamento no código |
| --- | --- |
| Abrir novo QR com um aberto | Anterior → `RECUSADA`; novo `ABERTA` |
| Comprovante inválido | 422; doação permanece `ABERTA` |
| Doação já decidida | `409` / situação `DECIDIDA` no retorno |
| Recarregar `/apoiar` | `GET /doacoes/pix` retoma QR aberto (evita aposentar por acidente) |
| Trocar valor enquanto o POST voa | Front descarta QR da resposta se o valor não for mais o escolhido |
| Falha ao abrir | Front limpa QR (código antigo já aposentado no servidor) |
| Wise / Pix estático | Sem fila automática; selo só via Pix pessoal ou `sele` manual |

**Desconhecido:** política operacional de quanto tempo a equipe leva para conferir extrato; se existe alerta/job além da ação admin.

## Modelo de dados

Migração `V372__doacoes.sql`:

| Tabela | Papel |
| --- | --- |
| `doacoes` | `id`, `user_id`, `txid`, `amount_cents`, `status`, `origem`, `created_at`, `confirmed_at`, `decided_by` |
| `doacoes_pix_ids` | `(doacao_id, pix_id)` + unique em `pix_id` — trava reuso de comprovante |

IDs de doação: prefixo `dona_` + UUID sem hífens.

## Configuração (pública)

| Propriedade / env | Padrão no repo | Uso |
| --- | --- | --- |
| `rede.doacoes.pix.key-digits` / `DOACOES_PIX_KEY_DIGITS` | `51839682000161` | CNPJ da chave Pix |
| `rede.doacoes.pix.name` / `DOACOES_PIX_NAME` | `Apoie o Enois` | Nome no BR Code |
| `rede.doacoes.pix.city` / `DOACOES_PIX_CITY` | `SAO PAULO` | Cidade no BR Code |

No design system, a chave estática espelha o mesmo CNPJ (`PIX_KEY` / `PIX_KEY_DIGITS` em `domain/support-us/pix.ts`).

## Front e design system

- `/apoiar`: narrativa + `DoacaoPixPessoal` (logado) + QR/chave estática (deslogado).
- DS: `DoacaoPessoalCard`, `SupporterSeal`, `ApoieCard` / `ApoieBanner` (Pix estático), `ApoieWise` (link; mensagem `noSeal`).
- **Desconhecido / não encontrado:** `ApoieWise` **não** é importado em `apoiar.tsx` do frontend neste estado do repo; URL real da página Wise em produção não aparece no código do front.

## Privacidade

- Perfil público: só booleano `apoiador`.
- Valor e data **não** saem no endpoint público.
- Selo **não** é projetado em mensagens privadas (doc do backend).
- Feed/comentários: flag `authorApoiador` carimbada em lote.

## Lacunas

- Sem Stripe, assinatura recorrente ou gateway documentado no código público.
- Sem webhook; dependência de comprovante ou extrato manual.
- Wise: componente pronto no DS; integração na rota `/apoiar` não encontrada.
- CLI / Api-gateway: sem superfície de doação encontrada.
- Relação com tag Contribuinte: [tag-contribuinte.md](./tag-contribuinte.md).
