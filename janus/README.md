# Integrando um produto com o Janus

Guia completo de como qualquer produto (front + back próprios) integra com o
**Janus** (`../janus`) — o serviço de identidade JWT deste workspace. Documenta
exatamente o padrão usado na integração de referência **crazy-back + crazy-front**
(`../crazy-back`, `../crazy-front`), com endpoints, payloads reais e trechos de código.

> **Versão interativa:** abra [`index.html`](index.html) no navegador (duplo clique, sem servidor). Mesmo conteúdo deste arquivo, com diagrama de cada fluxo e dois modos de leitura (Dev e IA). O sistema visual está em [`MASTER.md`](MASTER.md). Ao mudar este README, atualize o `index.html` junto.

> **Regra de ouro do Janus:** ele só prova identidade (`sub` = UUID do usuário) e
> emite JWT. **Não tem roles, não tem RBAC, não redireciona nada.** Papéis, permissões e
> qualquer dado de produto vivem **no seu backend**, nunca aqui. Também guarda e verifica
> **API keys** de sistemas terceiros — e de novo devolve só identidade (§11). Ver
> `../janus/specs/00-brief.md` (escopo) e `../janus/specs/04-contracts.md` (todos os
> endpoints, status e corpos) para o contrato completo.

## Sumário

1. [Arquitetura da integração](#1-arquitetura-da-integração)
2. [Configuração e segredos](#2-configuração-e-segredos)
3. [Autenticação (login, refresh, logout, /me)](#3-autenticação-login-refresh-logout-me)
4. [Validar o JWT no seu backend (sem round-trip)](#4-validar-o-jwt-no-seu-backend-sem-round-trip)
5. [Roles: como o produto mapeia identidade → papel](#5-roles-como-o-produto-mapeia-identidade--papel)
6. [CRUD de usuários (service key)](#6-crud-de-usuários-service-key)
7. [Convite por e-mail](#7-convite-por-e-mail)
8. [Magic link de login (usuário já existente)](#8-magic-link-de-login-usuário-já-existente)
9. [Recuperação de senha](#9-recuperação-de-senha)
10. [2FA (opcional)](#10-2fa-opcional)
11. [API keys (sistemas terceiros chamando o seu backend)](#11-api-keys-sistemas-terceiros-chamando-o-seu-backend)
12. [Erros, rate limit e lockout](#12-erros-rate-limit-e-lockout)
13. [Checklist de integração](#13-checklist-de-integração)

---

## 1. Arquitetura da integração

```
┌───────────────┐       ┌──────────────────────┐       ┌────────────────┐
│ seu frontend  │──────▶│ seu backend          │──────▶│ Janus          │
│ (browser)     │  API  │ (guarda roles e      │ HTTP  │ (identidade    │
│               │◀──────│ dados de produto)    │◀──────│ + JWT)         │
└───────────────┘       └──────────────────────┘       └────────────────┘
```

**Regra central: o frontend nunca fala com o Janus diretamente.** Ele fala só com o
seu próprio backend, que é quem:

- repassa login/refresh/logout para o Janus;
- guarda a **service key** do Janus (ela nunca chega ao browser);
- guarda **roles e qualquer dado de produto** numa tabela local, indexada pelo `sub`
  (UUID) do usuário;
- valida o JWT localmente (sem chamar o Janus a cada request — ver §4);
- manda o texto dos e-mails (convite, magic link, recuperação) — o Janus não tem copy de
  produto (§7–§9);
- se tiver integrações de terceiros, verifica as API keys delas no Janus (§11).

É exatamente assim que o `crazy-back` está montado:

| Peça | Onde | Papel |
|---|---|---|
| `crazy-front` | `../crazy-front` | só chama `/api/*` do `crazy-back` |
| `crazy-back` | `../crazy-back` | chama o Janus, guarda `Profile{role}` local |
| `janus` | `../janus` | identidade + JWT + envio de e-mail, nenhuma role |

---

## 2. Configuração e segredos

Seu backend precisa destas variáveis (ver `crazy-back/internal/config/config.go`):

| Variável | Exemplo | Uso |
|---|---|---|
| `JWT_SECRET` | mesmo valor do Janus | validar o JWT localmente (HS256) |
| `JANUS_URL` | `http://localhost:8080` | base URL para as chamadas HTTP |
| `JANUS_SERVICE_KEY` | uma das `SERVICE_KEYS` do Janus | CRUD de usuários, convites, pedidos de magic link e de recuperação, API keys |

O Janus precisa ter, no seu próprio `.env`/ambiente:

```env
JWT_SECRET=<mesmo segredo usado acima — 45+ chars>
SERVICE_KEYS=chave-do-seu-produto-45+chars,chave-anterior-para-rotacao-45+chars

# E-mail (o Janus é quem envia — seu backend só manda assunto e texto)
MAILER_STUB=false                      # true = só loga o e-mail no console (dev)
APP_BASE_URL=https://app.seuproduto.com # URL do SEU front: os links dos e-mails são montados com ela
MAIL_FROM_NAME=SeuProduto
MAIL_FROM_EMAIL=conta@seudominio.com

# Provedor SMTP (padrão, MAILER_PROVIDER=smtp)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587                          # STARTTLS
SMTP_USER=conta@seudominio.com         # e-mail completo (Gmail: use "senha de app")
SMTP_PASS=xxxx xxxx xxxx xxxx

# …ou SendPulse por HTTPS, quando a porta SMTP do host estiver bloqueada
# MAILER_PROVIDER=sendpulse
# SENDPULSE_USER_ID=...
# SENDPULSE_SECRET=...
```

Quais variáveis são obrigatórias e os padrões de cada uma estão em
[E-mail](#e-mail-convite-magic-link-recuperação), logo abaixo.

**Se o Janus roda em docker compose**, o `docker-compose.yml` precisa repassar essas
variáveis ao container (listar `MAILER_*`, `SMTP_*`, `SENDPULSE_*`, `MAIL_FROM_*` e
`APP_BASE_URL` em `environment:`): o compose só repassa o que está listado. As tabelas
(`mail_outbox`, `api_keys` etc.) são criadas pelo próprio Janus ao subir, que aplica as
migrations pendentes e as registra em `schema_migrations`. **Não rode os `.sql` à mão:** a
migration fica sem registro e o próximo boot tenta criá-la de novo e falha.

**Mínimo de 45 caracteres** para o `JWT_SECRET` e **para cada** chave de `SERVICE_KEYS`: sem
`DEV_ENV=true`, o Janus recusa iniciar com segredo menor (e com `SERVICE_KEYS`
vazio). Gere com `openssl rand -base64 48`. Como o `JWT_SECRET` do seu backend precisa ser
idêntico ao do Janus, use o mesmo valor longo nos dois. `DEV_ENV=true` desliga essa
validação e serve **só para teste local** (o `docker-compose.yml` e o `.env.example` deste
workspace já o ligam); nunca em produção.

O `crazy-back` aplica a mesma regra ao próprio ambiente
(`crazy-back/internal/config/config.go:Validate`, chamado no `main.go`): sem
`DEV_ENV=true`, ele não inicia se `JWT_SECRET` ou `JANUS_SERVICE_KEY` tiverem menos de
45 caracteres. Faça o mesmo no seu backend.

`SERVICE_KEYS` é uma lista (rotação sem downtime): mantenha pelo menos duas ativas.
Nunca gere uma service key própria fora dessa env — o Janus valida por
comparação de tempo constante contra essa lista (`internal/middleware/auth.go` do
Janus, `ServiceKeyAuth()`).

### E-mail (convite, magic link, recuperação)

O Janus entrega os e-mails por uma fila (`mail_outbox`) gravada na mesma transação que cria
o token. O **texto** vem do seu backend (`subject` + `body`, ver §7–§9); o Janus só troca o
`{{link}}` do `body` pela URL com o token. Variáveis no ambiente do Janus
(`../janus/specs/03-features/feature-mailer.md`, README do Janus):

| Variável | Padrão | Uso |
|---|---|---|
| `MAILER_STUB` | `true` | `true`: o e-mail só vai para o log do Janus (`[MAILER STUB]`). `false`: entrega de verdade, por worker |
| `MAILER_PROVIDER` | `smtp` | `smtp` (`SMTP_HOST`/`SMTP_PORT`/`SMTP_USER`/`SMTP_PASS`) ou `sendpulse` (`SENDPULSE_USER_ID`/`SENDPULSE_SECRET`, HTTPS — use quando a porta SMTP do host estiver bloqueada) |
| `MAIL_FROM_EMAIL` / `MAIL_FROM_NAME` | — / `Janus` | remetente (com SendPulse, precisa ser um remetente verificado lá) |
| `APP_BASE_URL` | — (`http://localhost` se vazio) | base dos links dos e-mails |
| `MAILER_WORKER_INTERVAL` / `MAILER_MAX_ATTEMPTS` | `2s` / `5` | ritmo e tentativas do worker |

Sem `DEV_ENV=true`, `MAILER_STUB=false` exige as credenciais do provedor, `MAIL_FROM_EMAIL`
e `APP_BASE_URL`, ou o Janus não inicia.

Os links que o Janus monta são **fixos**: `{APP_BASE_URL}/invite?token=…`,
`{APP_BASE_URL}/magic-link?token=…` e `{APP_BASE_URL}/password/reset?token=…`. Aponte
`APP_BASE_URL` para o **seu frontend** e tenha nele essas três rotas: cada uma lê o
`token` da URL e chama o seu backend. Como há um `APP_BASE_URL` por instância do Janus,
produtos que precisem de domínios diferentes nos links precisam de instâncias separadas
(ou de um redirecionamento no domínio comum).

---

## 3. Autenticação (login, refresh, logout, /me)

Seu backend expõe endpoints próprios que **fazem proxy** para o janus. Referência:
`crazy-back/features/auth/handler.go`.

### Login

```
POST /api/auth/login          (seu backend)
  → POST /v1/auth/login       (janus, sem auth)
```

Payload de entrada (igual ao contrato do Janus):
```json
{ "email": "user@example.com", "password": "senha123" }
```

O Janus responde:
```json
{
  "access_token": "eyJ...",
  "refresh_token": "a1b2c3...",
  "token_type": "Bearer",
  "expires_in": 900
}
```

Seu backend deve:
1. repassar `email`/`password` pro Janus (`POST /v1/auth/login`);
2. extrair o `sub` do `access_token` retornado (mesmo segredo, dá pra decodificar sem
   round-trip — ver `crazy-back/features/auth/handler.go:subjectOf`);
3. buscar o registro local (`Profile`) por esse `sub` pra pegar a `role`;
4. devolver pro seu frontend os tokens **+ os dados de produto** (role, etc.):

```json
{
  "access_token": "eyJ...",
  "refresh_token": "a1b2c3...",
  "token_type": "Bearer",
  "expires_in": 900,
  "user": { "id": "<uuid>", "email": "...", "nome": "...", "role": "admin" }
}
```

Se `2fa_enabled` estiver ligado pro usuário, o Janus responde diferente (sem
tokens ainda) — ver [§10](#10-2fa-opcional).

**Falha de autenticação é uma só.** Usuário inexistente, usuário sem senha (convite não
aceito), senha errada e **conta desabilitada** respondem todos `401 {"error":"invalid
credentials"}` — mesmo status, mesmo código, mesmo corpo, mesmo custo de tempo (sempre uma
verificação Argon2id, com hash fictício quando não há hash real). **Não existe `account disabled` na resposta de login.** Consequências pro seu
produto:

- Seu backend **não pode** criar uma resposta diferente para "conta desativada". Se o
  `Profile` local estiver `Active=false` depois de uma senha certa, devolva o mesmo
  `401 {"error":"invalid credentials"}` (é o que `crazy-back/features/auth/handler.go`
  faz) — nunca `account disabled`, `403` ou outro texto. O mesmo vale para "senha certa mas
  sem `Profile` local": também `401 invalid credentials`, nunca `403`, para não confirmar
  que a senha estava certa.
- Não mostre no front mensagens que separem os casos; "E-mail ou senha incorretos" serve
  para todos. Avisos de desativação vão por e-mail/suporte, não pelo login.
- Senha errada conta no lockout (inclusive para conta desabilitada, e para e-mail
  inexistente — o `429 account temporarily locked` não revela se o e-mail existe). Senha
  certa em conta desabilitada não emite token e não mexe no lockout.
- O refresh de usuário desabilitado responde `401 invalid refresh token` (antes:
  `account disabled`).
- **`503 {"error":"server busy"}` com `Retry-After: 1`** (desde a 1.2.0): a fila de hash de
  senha está cheia (`PASSWORD_HASH_CONCURRENCY` slots, espera máxima `PASSWORD_HASH_WAIT`,
  padrão 2 s). É igual para e-mail existente e inexistente, **não conta no lockout** e não é
  erro de credencial: espere o `Retry-After` e tente de novo. Não mostre "senha incorreta".

**Hash de senha (1.2.0).** Senhas novas são Argon2id (m=19456 KiB, t=2, p=1 — o mínimo
OWASP), em string PHC `$argon2id$v=19$...`. Hashes bcrypt antigos continuam valendo e são
refeitos em Argon2id no próximo login bem-sucedido. Saiu o limite de 72 bytes do bcrypt.
Durante a transição, uma conta ainda em bcrypt leva ~197 ms no login contra ~20 ms dos
outros casos — limitação aceita pelo Janus até a transição acabar.

Contrato: `../janus/specs/03-features/feature-auth.md` e `../janus/specs/04-contracts.md`.

### Refresh

```
POST /api/auth/refresh  →  POST /v1/auth/refresh
```
```json
{ "refresh_token": "a1b2c3..." }
```
Resposta: novo par `access_token`/`refresh_token` (rotação automática — o antigo é
invalidado; reapresentá-lo depois disso é tratado como reuse e revoga a família inteira
de refresh tokens daquele usuário). Repasse 1:1, sem lógica extra. Erros:
`401 invalid refresh token` (inválido, reutilizado ou de usuário desabilitado) e
`401 refresh token expired` (passou de `REFRESH_TOKEN_TTL`, padrão 14 dias) — nos dois, o
front manda o usuário para o login.

### Logout

```
POST /api/auth/logout  (Bearer access_token)  →  POST /v1/auth/logout
```
Revoga os refresh tokens do usuário no janus. Repasse o header `Authorization`
recebido do seu próprio front direto pro janus.

### /me (identidade pura, sem role)

```
GET /v1/me   (Bearer access_token)
```
```json
{ "id": "<uuid>", "email": "...", "nome": "...", "2fa_enabled": false }
```

Isso é **só identidade**. Se seu produto quer expor `/api/auth/me` pro frontend com a
`role` junto, monte a resposta você mesmo a partir do `Profile` local (não precisa nem
chamar `/v1/me` de novo — o middleware do seu backend já validou o JWT e sabe o `sub`).

---

## 4. Validar o JWT no seu backend (sem round-trip)

**Não chame o Janus a cada request autenticado.** O JWT é HS256 assinado com
`JWT_SECRET` — se seu backend tem o mesmo segredo, valida localmente. Isso é o que faz
`crazy-back/internal/middleware/auth.go`:

```go
token, err := jwt.ParseWithClaims(tokenString, &Claims{}, func(token *jwt.Token) (interface{}, error) {
    if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
        return nil, jwt.ErrSignatureInvalid
    }
    return []byte(cfg.JWTSecret), nil
})
// claims.Subject == o UUID do usuário (o "sub" do JWT)
```

Claims do access token (fechado, não muda — ver `../janus/specs/03-features/feature-auth.md`):

| Claim | Sempre presente | Notas |
|---|---|---|
| `sub` | sim | UUID do usuário — é a sua chave pra tudo |
| `iat`/`exp` | sim | access token dura 15 min (`ACCESS_TOKEN_TTL`) |
| `jti` | sim | id do access, pra revoke pontual (raramente usado) |
| `2fa_verified` | sim | `true` se 2FA off ou já verificado |

**Nunca existe `roles` ou `tenant` no token.** Depois de validar a assinatura, busque a
role no seu banco pelo `sub` — nunca confie em nada além do `sub` vindo do token.

Depois de decodificar, seu middleware busca o registro local e injeta no contexto do
request (`crazy-back/internal/middleware/auth.go:JWTAuth`):

```go
var profile models.Profile
db.DB().First(&profile, "id = ?", claims.Subject)
if !profile.Active { /* 401 {"error":"invalid token"} — usuário desativado no SEU produto */ }
c.Set("user_id", profile.ID)
c.Set("role", profile.Role)
```

(Use uma mensagem genérica — `invalid token` — e não `account disabled`: ver
[§3, "Falha de autenticação é uma só"](#login).)

Um middleware `RequireAdmin()` (ou equivalente) simplesmente checa
`c.Get("role") == "admin"` — de novo, tudo local, zero chamada ao janus.

---

## 5. Roles: como o produto mapeia identidade → papel

Modelo de referência (`crazy-back/internal/models/models.go`):

```go
type Profile struct {
    ID     string // == sub do JWT == users.id do janus
    Email  string
    Nome   string
    Role   string // "admin" | "user" — só existe no SEU banco
    Active bool   // soft-disable local, independente do disabled_at do janus
}
```

Regras:
- **O `id` do `Profile` é sempre o mesmo UUID que o Janus usa.** Nunca gere um id
  próprio — isso quebraria a correlação com o JWT.
- Toda vez que você cria um usuário (via CRUD ou invite), crie o `Profile` local **na
  mesma operação**, com a role escolhida.
- Toda vez que você desativa um usuário no seu produto, desative também no Janus
  (`PATCH /v1/users/:id {"disabled_at": "..."}`) — senão o usuário continua conseguindo
  logar (identidade) mesmo estando "removido" no seu produto.

---

## 6. CRUD de usuários (service key)

Só o **seu backend** chama isso — nunca o frontend, nunca com um JWT de usuário.
Header sempre `Authorization: Bearer <service_key>`.

### Criar usuário

```
POST /v1/users
Authorization: Bearer <service_key>
```
```json
{ "email": "user@example.com", "nome": "Nome", "password": "senha123", "telefone": "opcional", "cpf": "opcional" }
```
`nome` é obrigatório e **aparado** (`TrimSpace`): vazio ou só espaços → `400`, e o valor
gravado não tem espaços nas pontas. A mesma regra vale no `PATCH /v1/users/:id` (abaixo) e
no endpoint de criação do seu próprio backend — valide/apare lá também, antes de chamar o
Janus (`crazy-back/features/admin/handler.go:CreateUser` faz isso).

`cpf`, se enviado, precisa ter 11 dígitos ou o formato `000.000.000-00`; outro formato →
`400 {"error":"invalid request","details":"cpf invalid"}` (vale também no `PATCH`). Vazio
conta como não informado.

`password` é opcional aqui — sem ela o usuário fica sem `password_hash` (útil pro fluxo
de invite: cria-se o usuário sem senha, e só o accept do invite define a senha). Se vier,
precisa ter **8+ caracteres** (`400 {"error":"password must be at least 8 characters"}`).
E-mail já cadastrado → `409 email already exists`. Com senha, a fila de hash cheia →
`503 {"error":"server busy"}` + `Retry-After: 1` (nada é gravado).
Resposta `201`:
```json
{ "id": "<uuid>", "email": "...", "nome": "...", "created_at": "..." }
```
Depois disso, seu backend cria o `Profile` local com a role e qualquer dado inicial de
produto (`crazy-back/features/admin/handler.go:CreateUser`).

### Listar / buscar por e-mail

```
GET /v1/users?page=1     # lista paginada (100 por página; usada pra idempotência)
GET /v1/users/:id
```

A listagem é **paginada, 100 usuários por página**, ordenada do mais recente para o mais
antigo. `page` começa em 1 (padrão); `page` inválido (`0`, negativo, não numérico) → `400`.
Uma página além da última volta vazia (`users: []`).

```json
{
  "users": [ { "id": "...", "email": "...", "nome": "...", "telefone": "...", "cpf": "...",
               "2fa_enabled": false, "created_at": "...", "updated_at": "...", "disabled_at": null } ],
  "page": 1,
  "page_size": 100,
  "total": 250,
  "total_pages": 3
}
```

O Janus **não tem busca por e-mail**: para achar um usuário pelo e-mail, percorra as
páginas até `page >= total_pages` comparando o campo `email` (veja
`crazy-back/internal/janus/client.go:FindUserByEmail`). Quem lê só a primeira página
enxerga apenas as 100 contas mais recentes.

### Atualizar / desativar (soft-delete)

```
PATCH /v1/users/:id
Authorization: Bearer <service_key>
```
```json
{ "disabled_at": "2026-09-17T00:00:00Z" }
```
Desativa a identidade — **não existe DELETE**, é sempre soft-disable. Para reativar,
mande `{"disabled_at": ""}`. O mesmo endpoint também aceita atualizar `email`, `nome`,
`telefone`, `cpf` (todos opcionais, manda só o que for mudar). Se mandar `nome`, ele é
aparado e não pode ficar vazio (`400`).

### Trocar e-mail de outro usuário

```json
{ "email": "novo@example.com" }
```
- E-mail já usado por outra conta → `409`.
- **Trocar o e-mail revoga todos os refresh tokens do usuário** (mesma revogação do
  bloqueio). O usuário precisa logar de novo com o e-mail novo. Os demais campos
  (`nome`, `telefone`, `cpf`) **não** revogam nada.

### Bloqueio por segurança (encerrar as sessões de um usuário)

Não existe endpoint "só revogar sessões": o bloqueio **é** o mecanismo. Use quando
suspeitar de conta comprometida, fraude ou for preciso derrubar alguém já.

```
PATCH /v1/users/:id
Authorization: Bearer <service_key>
{ "disabled_at": "2026-09-17T00:00:00Z" }
```
(qualquer valor não vazio bloqueia; o Janus grava o horário atual do servidor)

O que acontece **na hora**:
1. Todos os refresh tokens ainda ativos do usuário (todos os dispositivos) são revogados.
2. `login`, `refresh` e `magic-link/consume` passam a ser recusados para essa conta
   (login com senha correta também não emite token).

O que **não** acontece (limitação conhecida — leia):
- **Access tokens já emitidos continuam válidos até expirar** (`ACCESS_TOKEN_TTL`,
  padrão 15 min). O middleware do Janus valida só assinatura/expiração e **não**
  consulta `disabled_at` a cada request. A revogação impede apenas a *renovação* da sessão.
- Para corte **imediato** no seu produto, faça os dois: bloqueie no Janus **e** marque
  o `Profile` local como inativo (`Active=false`), checando isso no seu próprio
  middleware a cada request — como o `crazy-back` faz.

Reverter: `{"disabled_at": ""}` reativa a conta, mas os refresh tokens revogados **não**
voltam; o usuário faz login novamente.

Resumo:

| Ação (`PATCH /v1/users/:id`) | Revoga refresh tokens | Bloqueia login | Access token vigente |
|---|---|---|---|
| `disabled_at` preenchido | sim | sim | vale até expirar |
| `email` alterado | sim | não | vale até expirar |
| `nome`/`telefone`/`cpf` | não | não | — |
| `disabled_at: ""` | não | libera | — |

---

## 7. Convite por e-mail

Fluxo completo pra convidar alguém que ainda não tem conta (implementado em
`crazy-back/features/admin/handler.go:CreateInvite` +
`crazy-back/features/invite/handler.go`).

**Quem faz o quê:** o **texto** do e-mail é do seu produto; o **envio** é do Janus
(outbox + worker, por SMTP ou SendPulse). O Janus gera o token, monta o link e substitui `{{link}}` no corpo.

### 7.1 — Seu backend cria o convite

```
POST /v1/invites
Authorization: Bearer <service_key>
```
```json
{
  "email": "novo@example.com",
  "subject": "Convite para o Produto",
  "body": "Olá!\n\nVocê foi convidado. Crie sua senha aqui: {{link}}\n"
}
```

`subject` (até 200 caracteres) e `body` (até 10 000) são **obrigatórios** e são o texto do
seu produto — o Janus não tem copy própria. O `body` **precisa** conter `{{link}}`: o Janus
troca pelo link `{APP_BASE_URL}/invite?token=…` (§2). Sem o placeholder →
`422 {"error":"body must contain {{link}}"}`. Um novo convite para o mesmo e-mail invalida
os anteriores.

Resposta `201` (com `MAILER_STUB=true`, o padrão em dev):
```json
{
  "message": "invite sent",
  "email": "novo@example.com",
  "token": "a1b2c3...",
  "expires_at": "2026-09-24T16:17:21Z"
}
```

`token`/`expires_at` só existem com `MAILER_STUB=true`. Com um mailer real
(`MAILER_STUB=false`), a resposta é só `{"message":"invite sent","email":"..."}`: o
convite entra na fila e o **e-mail do Janus** leva o link `{APP_BASE_URL}/invite?token=…`
ao convidado. Nunca dependa do campo `token` em produção.

Seu backend deve:
1. guardar localmente `{ email, role escolhida, expires_at }` — é isso que permite ao
   seu backend saber **qual role** aplicar quando o convite for aceito (o Janus não tem
   esse conceito). Como em produção o token não volta, **indexe o convite local pelo
   e-mail**, não pelo hash do token. (O `crazy-back` guarda também o hash do token —
   `crazy-back/internal/models/models.go:Invite` + `HashInviteToken` — o que só funciona
   com `MAILER_STUB=true`.)
2. ter no frontend a rota `/invite` (a que o link do e-mail abre), que lê o `token` da
   URL e mostra o formulário de senha.
3. em dev (`MAILER_STUB=true`), pode montar e mostrar o mesmo link para o admin copiar.

### 7.2 — O convidado aceita (endpoint público, sem auth)

O convidado abre o link do e-mail (`<front>/invite?token=…`), define nome e senha, e o
front chama um endpoint público (sem JWT, sem service key) do seu backend:

```
POST /api/invite/accept   (seu backend, público)
```
```json
{ "token": "a1b2c3...", "password": "novaSenha123", "nome": "Nome Completo" }
```

Internamente ele:
1. (opcional) confere o convite local — já usado / expirado — **antes** de gastar uma
   chamada no Janus;
2. chama `POST /v1/invites/accept` no Janus:
   ```
   POST /v1/invites/accept
   ```
   ```json
   { "token": "a1b2c3...", "password": "novaSenha123", "nome": "Nome Completo" }
   ```
   Resposta: `{ "message": "account activated", "user_id": "<uuid>" }`. Endpoint
   **público no Janus também** (rate-limited) — o token opaco É a autenticação.
   `password` precisa ter 8+ caracteres; `nome` é opcional (vazio → o Janus usa o e-mail
   do convite). Erros: `401 invalid or expired invite` (token desconhecido, usado ou
   expirado), `409 account already exists` (o e-mail já tem conta **com senha**),
   `400 invalid request`, `503 server busy` (fila de hash de senha cheia, com
   `Retry-After: 1`; o convite não é consumido, pode tentar de novo).
3. descobre o convite local pelo `user_id` → e-mail (`GET /v1/users/:id`) e cria o
   `Profile` local (`id = user_id`, `role` = a que foi escolhida no passo 7.1), gera
   qualquer dado inicial do seu produto;
4. marca o convite local como aceito;
5. (opcional, mas é o que o `crazy-back` faz) já loga o usuário: chama
   `POST /v1/auth/login` com o e-mail + a senha que ele acabou de definir, e devolve os
   tokens pro frontend — o accept do Janus **não** loga ninguém sozinho.

Regras do Janus que valem a pena saber (`../janus/specs/03-features/feature-users.md`):
- O token é de uso único; um novo invite pro mesmo e-mail invalida os anteriores.
- Se o e-mail ainda não tem conta, o accept cria; se tem conta **sem senha** (criada pelo
  CRUD sem `password`), o accept define a senha e o `nome`; se já tem senha → `409`.
- Convite não é signup aberto: só quem tem o token entra.

---

## 8. Magic link de login (usuário já existente)

Diferente do invite (que é pra criar conta), isto é login sem senha pra quem **já tem
conta ativa e com senha definida**.

O **frontend não chama** o Janus aqui: ele pede ao seu backend, que faz o pedido com a
**service key** e manda o texto do e-mail.

```
POST /v1/auth/magic-link
Authorization: Bearer <service_key>
```
```json
{
  "email": "user@example.com",
  "subject": "Seu link de acesso",
  "body": "Entre no Produto por este link: {{link}}\n"
}
```
Mesmas regras de `subject`/`body` do convite (§7.1): sem `{{link}}` →
`422 {"error":"body must contain {{link}}"}`. Com o corpo válido, a resposta é **sempre
genérica** (não revela se o e-mail existe, se está desativado ou se ainda não tem senha):
```json
{ "message": "if the email exists, a magic link will be sent" }
```

O link do e-mail é `{APP_BASE_URL}/magic-link?token=…`. A resposta **nunca** traz o token.
Com `MAILER_STUB=true` o e-mail inteiro (com o link) vai só pro **log** do Janus
(`docker compose logs -f app`, linha `[MAILER STUB]`); com `MAILER_STUB=false` ele é entregue.

A rota `/magic-link` do seu frontend lê o `token` e manda pro seu backend, que repassa:

```
POST /v1/auth/magic-link/consume    (público, rate-limited)
```
```json
{ "token": "a1b2c3..." }
```
Resposta: mesmo shape do login (`access_token`/`refresh_token`/...), ou o desafio de 2FA
se `2fa_enabled`. Token desconhecido, usado, expirado ou de conta desativada →
`401 {"error":"invalid or expired token"}`. Magic link nunca cria conta: quem só foi
convidado e ainda não definiu senha nem recebe o link — evita conta zumbi.

---

## 9. Recuperação de senha

Como no magic link, o pedido sai do **seu backend**, com service key e o texto do e-mail:

```
POST /v1/password/forgot
Authorization: Bearer <service_key>
```
```json
{
  "email": "user@example.com",
  "subject": "Redefinição de senha",
  "body": "Para criar uma nova senha, abra: {{link}}\n"
}
```
Sem `{{link}}` → `422`. Com o corpo válido, resposta sempre genérica (mesma lógica
anti-enumeração do magic link):
```json
{ "message": "if the email exists, a recovery link will be sent" }
```
O link é `{APP_BASE_URL}/password/reset?token=…` (validade `RECOVER_TTL`, padrão 1 h). O
token não volta na API — com `MAILER_STUB=true` ele está só no log do Janus.

A rota `/password/reset` do seu frontend lê o `token`, pede a senha nova e o seu backend
repassa:

```
POST /v1/password/reset    (público, rate-limited)
```
```json
{ "token": "a1b2c3...", "new_password": "novaSenha123" }
```
`new_password` precisa de 8+ caracteres. Sucesso: `200 {"message":"password reset
successful"}`; token inválido/expirado → `401 {"error":"invalid or expired token"}`;
fila de hash cheia → `503 {"error":"server busy"}` com `Retry-After: 1` (o token **não** é
consumido: pode tentar de novo).
Troca a senha, consome o token, **revoga todas as famílias de refresh token** do
usuário (força novo login em todo lugar). Não há role/Profile envolvido aqui.

---

## 10. 2FA (opcional)

Só implemente se seu produto realmente For usar. Fluxo (ver
`janus/features/twofa/handler.go`):

1. **Ativar:** `POST /v1/me/2fa/enable` (Bearer access) sem body → devolve `secret`
   (mostrar como QR code). Chamar de novo **com** `{"code": "123456"}` (código do app
   autenticador) pra confirmar e ligar de fato.
2. **Login com 2FA ligado:** `POST /v1/auth/login` não devolve tokens — devolve
   `{"requires_2fa": true, "challenge_token": "..."}`. Seu frontend pede o código e
   chama:
   ```
   POST /v1/auth/2fa/verify
   { "challenge_token": "...", "code": "123456" }
   ```
   que aí sim devolve os tokens normais.
3. **Desativar:** `POST /v1/me/2fa/disable` com `{"password": "..."}` **ou**
   `{"code": "..."}` (reauth — sessão roubada sozinha não desliga 2FA). Com `password`,
   pode vir `503 server busy` (fila de hash cheia, `Retry-After: 1`).

Nada disso toca em `Profile`/role — é inteiramente gerenciado pelo janus.

---

## 11. API keys (sistemas terceiros chamando o seu backend)

Quando um **sistema terceiro** (ERP de um cliente, script, outra empresa) precisa chamar a
API do **seu produto** sem um usuário logado no navegador, ele usa uma **API key**. O Janus
guarda e verifica a chave; **quem autoriza é o seu backend**. Fonte:
`../janus/specs/03-features/feature-apikeys.md` e `../janus/features/apikeys/`.

```
┌──────────────────┐  Bearer jns_…  ┌──────────────────┐  verify + service key  ┌────────┐
│ sistema terceiro │───────────────▶│ seu backend      │───────────────────────▶│ Janus  │
│ (internet)       │◀───────────────│ (autoriza)       │◀───────────────────────│        │
└──────────────────┘     dados      └──────────────────┘  identidade, sem roles └────────┘
```

Regras que não mudam:

- **O terceiro nunca fala com o Janus.** Todas as rotas `/v1/api-keys*` exigem a
  **service key** (`ServiceKeyAuth()`), então só o seu backend as chama.
- **Identidade, nunca permissão.** O verify devolve `key_id`, `owner_user_id` e
  `audience` — sem escopos nem roles. O que a chave pode ver é decisão do seu produto
  (por exemplo, a partir do `Profile` do dono).
- Não confunda com a service key: a **service key** é a confiança produto ↔ Janus; a
  **API key** é a confiança terceiro ↔ seu produto.
- Sem variável de ambiente nova e sem rate limit nesse grupo.

### Conceitos

| Campo | O que é |
|---|---|
| `key` | a chave crua: `jns_` + 64 hex. **Aparece uma única vez**, no `201` do create. O Janus guarda só o hash BLAKE3 |
| `owner_user_id` | UUID do usuário dono (precisa existir e estar ativo). A chave age **em nome** dele |
| `audience` | texto (1–100) que amarra a chave a um produto/uso, ex. `"crazy-api"`. O verify só aceita a chave com a mesma `audience` |
| `audience_type` | por enquanto só `"text"` (reservado para um 2º tipo de verificação) |
| `expires_at` | `null` = nunca expira; senão `now + expires_in_days` (1–365) |
| `name` | rótulo livre (até 100). **Único campo editável** |
| `revoked_at` | preenchido pelo revoke. Revogação vale na hora no próximo verify |

Projeção `api_key` (o que list/revoke/rename devolvem — nunca a chave crua nem o hash):

```json
{
  "id": "<uuid>",
  "owner_user_id": "<uuid>",
  "name": "ERP do cliente X",
  "audience": "crazy-api",
  "audience_type": "text",
  "expires_at": "2027-11-27T12:00:00Z",
  "revoked_at": null,
  "created_at": "2026-11-27T12:00:00Z"
}
```

### 11.1 — Emitir uma chave

Seu produto expõe uma tela (para o admin ou o próprio usuário) que chama o seu backend, e
ele chama o Janus:

```
POST /v1/api-keys
Authorization: Bearer <service_key>
```
```json
{
  "owner_user_id": "<uuid do dono>",
  "audience": "crazy-api",
  "expires_in_days": 90,
  "name": "ERP do cliente X"
}
```
Resposta `201`:
```json
{
  "key": "jns_3f9c…<64 hex>",
  "api_key": { "id": "<uuid>", "owner_user_id": "<uuid>", "name": "ERP do cliente X",
               "audience": "crazy-api", "audience_type": "text",
               "expires_at": "2027-02-25T12:00:00Z", "revoked_at": null,
               "created_at": "2026-11-27T12:00:00Z" }
}
```

- Mostre a `key` **uma vez** para quem pediu copiar, e descarte. Não guarde nem logue a
  chave crua no seu banco — se perderem, emite-se outra.
- `audience_type` e `name` são opcionais; `expires_in_days` ausente/`null` = sem validade.
- Não há idempotência: duas chamadas criam duas chaves.
- Erros (todos `400`): `invalid request` (JSON ruim, `owner_user_id`/`audience` faltando,
  `audience` ou `name` > 100), `invalid owner` (não é UUID, não existe ou está desativado),
  `invalid audience_type`, `expires_in_days must be between 1 and 365`.
- Quem pode emitir chave em nome de quem é regra **do seu produto**: confira no seu backend
  antes de chamar o Janus (o Janus só valida que o dono existe e está ativo).

### 11.2 — Verificar a chave em cada chamada do terceiro

O terceiro chama o seu backend com o mesmo header de sempre:
`Authorization: Bearer jns_…`. O **prefixo** decide o caminho no seu middleware:

| Prefixo do bearer | Credencial | Como validar |
|---|---|---|
| `jns_` | API key | `POST /v1/api-keys/verify` no Janus (com cache curto) |
| `eyJ` | JWT de usuário | localmente, HS256 + `exp` (§4) — sem chamar o Janus |

```
POST /v1/api-keys/verify
Authorization: Bearer <service_key>
```
```json
{ "key": "jns_3f9c…", "audience": "crazy-api" }
```
Válida → `200`:
```json
{ "valid": true, "key_id": "<uuid>", "owner_user_id": "<uuid>", "audience": "crazy-api" }
```
Inválida → **sempre o mesmo** `401 {"error":"invalid api key"}`: sem prefixo `jns_`,
desconhecida, revogada, expirada, dono desativado ou `audience` diferente. Não tente
distinguir o motivo, e devolva ao terceiro também um `401` genérico.

O verify é praticamente só leitura (um BLAKE3, mais um SHA-256 durante a transição, e um
`SELECT` indexado), mas é um round-trip a cada chamada. A única escrita é única por chave:
uma chave criada antes da 1.2.0 (`hash_alg = 'sha256'`) é convertida para BLAKE3 no
primeiro verify válido, sem mudar nada para quem chama. Padrão recomendado
(`../janus/Janus API Key.md`):

- **Cache curto (30–60 s)** do resultado do verify, indexado por um **hash da chave**
  (SHA-256 ou BLAKE3, tanto faz no seu lado — nunca pela chave crua). Revogação passa a valer em até esse TTL.
- **Falhar fechado:** se o Janus não responder e não houver cache, devolva `503` —
  nunca libere por padrão.
- Os dois caminhos viram o mesmo "principal" antes do handler, e cada rota decide se
  aceita só usuário, só API key ou os dois:

```go
// seu middleware (Go/Gin) — esboço
type Principal struct {
    Tipo        string // "user" | "api_key"
    ID          string // sub do JWT ou key_id
    OwnerUserID string // o próprio sub, ou o dono da chave
}

func Auth(cfg *config.Config, janus *janus.Client) gin.HandlerFunc {
    return func(c *gin.Context) {
        raw := strings.TrimPrefix(c.GetHeader("Authorization"), "Bearer ")
        switch {
        case strings.HasPrefix(raw, "jns_"):
            v, err := janus.VerifyAPIKey(c, raw, "crazy-api") // cache 30–60s por sha256(raw)
            if errors.Is(err, janus.ErrInvalidAPIKey) {
                c.AbortWithStatusJSON(401, gin.H{"error": "invalid api key"}); return
            }
            if err != nil { // Janus fora e sem cache: falha fechada
                c.AbortWithStatusJSON(503, gin.H{"error": "identity service unavailable"}); return
            }
            c.Set("principal", Principal{"api_key", v.KeyID, v.OwnerUserID})
        default:
            claims, err := parseJWT(raw, cfg.JWTSecret) // §4
            if err != nil {
                c.AbortWithStatusJSON(401, gin.H{"error": "invalid token"}); return
            }
            c.Set("principal", Principal{"user", claims.Subject, claims.Subject})
        }
        c.Next()
    }
}
```

Depois disso, a autorização é toda sua: carregue o `Profile` de `OwnerUserID` (ativo? qual
role?) e decida o que a chave pode fazer. Lembre que a chave age **em nome** do dono, não
**como** ele — é comum restringir rotas sensíveis (trocar senha, emitir outras chaves) a
`Tipo == "user"`.

### 11.3 — Listar, renomear e revogar

```
GET   /v1/api-keys?owner_user_id=<uuid>&audience=crazy-api
POST  /v1/api-keys/:id/revoke          { "audience": "crazy-api" }   (body opcional)
PATCH /v1/api-keys/:id                 { "name": "novo nome", "audience": "crazy-api" }
```
(todas com `Authorization: Bearer <service_key>`)

- **Listar:** filtros opcionais, combinados com E, por igualdade exata. Inclui chaves
  revogadas e expiradas (mostre o estado na sua tela). Ordem: mais recentes primeiro.
  `200 {"api_keys":[…]}` (`[]` quando vazio, sem paginação). `owner_user_id` que não é
  UUID → `400 invalid request`.
- **Revogar:** `200 {"api_key":{…}}` com `revoked_at` preenchido. **Idempotente**:
  repetir mantém o `revoked_at` original. A `audience` no corpo restringe a busca —
  mande sempre a do seu produto, para um produto nunca revogar chave de outro. Id
  inexistente, não-UUID ou de outra `audience` → `404 api key not found`.
- **Renomear:** só `name` muda (`null` ou só espaços → sem nome). Qualquer outro campo —
  mesmo `null` — → `400 only name is editable`; corpo vazio → `400 invalid request`.
  `audience` só restringe a busca, como no revoke. Chaves revogadas/expiradas também podem
  ser renomeadas.
- **Mudar validade, dono ou audience = revogar + emitir outra.** Não há DELETE.
- Desativar o dono (`PATCH /v1/users/:id {"disabled_at":…}`) invalida **todas** as chaves
  dele no próximo verify, sem revogá-las uma a uma.

---

## 12. Erros, rate limit e lockout

- Erros do Janus vêm como `{"error": "mensagem"}` com o status HTTP apropriado
  (400/401/403/404/409/429/500/503). Repasse o `error` pro seu frontend quando fizer proxy
  (ver `crazy-back/features/auth/handler.go` — todo handler de proxy relay o body de
  erro do upstream). O proxy repassa **status e corpo** como vieram: por exemplo, o
  `429 account temporarily locked` do lockout chega ao front como 429, não como 401
  (`janus.Failure` em `crazy-back/internal/janus/client.go`).
- **Falha de login é sempre `401 {"error":"invalid credentials"}`**, seja e-mail
  inexistente, sem senha, senha errada ou conta desabilitada (ver
  [§3](#login)). Não diferencie esses casos no seu backend nem no seu front. O texto
  `account disabled` não existe mais em nenhuma resposta de login/refresh.
- Rate limit (`429 {"error":"rate limit exceeded"}`) é **por IP + rota**, em memória, no
  próprio janus. Se seu backend é o único chamador (todo tráfego sai do mesmo IP),
  ajuste `RATE_LIMIT_REQUESTS`/`RATE_LIMIT_WINDOW` no ambiente do Janus pra não se
  auto-limitar (é o que o `docker-compose.yml` deste workspace já faz).
- Lockout de conta (`LOCKOUT_THRESHOLD`/`LOCKOUT_DURATION`) é por conta+IP, também em
  memória — mesmo caveat de multi-réplica do rate limit (ver README do Janus,
  seção "Security Notes").
- Rotas com rate limit: `/v1/auth/*` (inclui `2fa/verify`), `/v1/password/*` e
  `POST /v1/invites/accept`. CRUD de usuários, `POST /v1/invites` e `/v1/api-keys*` não têm.
- E-mails: `422 {"error":"body must contain {{link}}"}` quando o `body` de convite, magic
  link ou recuperação não tem o placeholder — é bug do seu backend, não do usuário.
- API keys: `401 {"error":"invalid api key"}` para qualquer chave inválida (§11.2);
  `404 {"error":"api key not found"}` em revoke/rename; `400 {"error":"only name is
  editable"}` no rename.
- Service key errada → `401 {"error":"invalid service key"}`; sem header →
  `401 missing authorization header`. Falha inesperada → `500 {"error":"internal error"}`.

| Status | Corpo (`error`) | Quando |
|---|---|---|
| `401` | `invalid credentials` | toda falha de login |
| `401` | `invalid refresh token` / `refresh token expired` | refresh inválido, reutilizado, de usuário desabilitado, ou expirado |
| `401` | `invalid token` | JWT inválido ou `Profile` inativo no seu produto |
| `401` | `invalid or expired token` | magic link consume / password reset com token ruim |
| `401` | `invalid or expired invite` | accept de convite com token ruim |
| `401` | `invalid api key` | verify de API key (todo motivo) |
| `401` | `invalid service key` | service key errada |
| `404` | `api key not found` | revoke/rename de chave inexistente ou de outra `audience` |
| `409` | `email already exists` / `account already exists` | CRUD/troca de e-mail / accept de conta que já tem senha |
| `422` | `body must contain {{link}}` | convite, magic link ou recuperação sem `{{link}}` |
| `429` | `account temporarily locked` | lockout de conta |
| `429` | `rate limit exceeded` | rate limit por IP + rota |
| `503` | `server busy` | fila de hash de senha cheia (`Retry-After: 1`): login, `POST /v1/users` com senha, accept de convite, reset de senha, desligar 2FA com senha. Tente de novo; nada foi gravado |

---

## 13. Checklist de integração

- [ ] `JWT_SECRET` idêntico nos dois lados, com 45+ caracteres; cada `SERVICE_KEY` também 45+.
- [ ] `DEV_ENV` **não** definido (ou `false`) no Janus em produção.
- [ ] Service key do Janus só existe no seu **backend** (nunca no front, nunca em
      variável exposta ao browser).
- [ ] Middleware de auth no seu backend valida o JWT localmente (HS256, mesmo segredo) —
      nenhuma chamada ao Janus por request autenticado.
- [ ] Tabela local própria (`Profile` ou equivalente) indexada pelo `sub`/`id` do
      Janus, guardando role + qualquer dado de produto.
- [ ] CRUD de usuário no seu backend sempre faz as duas pontas: Janus (identidade)
      + tabela local (role/dados) — nunca só uma.
- [ ] Login do seu backend devolve **a mesma** resposta (`401 invalid credentials`) para
      todas as falhas, inclusive `Profile.Active=false` — nunca `account disabled`.
- [ ] Desativar usuário = desativar nos dois lados (Janus `disabled_at` + seu
      `Active=false`), sabendo que o access token já emitido some só quando expira.
- [ ] Fluxo de invite guarda localmente (por e-mail) qual role aplicar no accept (o Janus
      não tem esse conceito) — sem depender do `token`, que não volta em produção.
- [ ] `APP_BASE_URL` do Janus aponta pro seu frontend, que tem as rotas `/invite`,
      `/magic-link` e `/password/reset` lendo `?token=`.
- [ ] Convite, magic link e recuperação mandam `subject` + `body` com `{{link}}`, sempre
      pelo seu backend com a service key (o front nunca chama esses endpoints do Janus).
- [ ] Em produção, `MAILER_STUB=false` com provedor (`smtp` ou `sendpulse`),
      `MAIL_FROM_EMAIL` e `APP_BASE_URL` configurados.
- [ ] (Se usar API keys) a chave crua é mostrada uma vez e nunca gravada/logada; o
      middleware separa `jns_` (verify no Janus, com cache curto por hash da chave e falha
      fechada em `503`) de `eyJ` (JWT local); o verify manda sempre a `audience` do seu
      produto; a autorização da chave é decidida no seu backend.
- [ ] Endpoint de accept-invite do seu backend é público (sem JWT) mas o resto do
      backend continua exigindo JWT válido.
- [ ] Nenhum claim `roles`/`tenant` é esperado ou lido do JWT — role vem sempre do seu
      banco.

---

## Referência rápida de endpoints do Janus

| Método | Rota | Auth | Uso típico no seu backend |
|---|---|---|---|
| GET | `/v1/health` (e `/health`) | nenhuma | healthcheck: `{"status":"ok","version":"1.2.0","database":"ok"\|"error"}` (versão = env `VERSION`) |
| POST | `/v1/auth/login` | nenhuma | proxy direto |
| POST | `/v1/auth/refresh` | nenhuma | proxy direto |
| POST | `/v1/auth/logout` | Bearer access | proxy direto |
| GET | `/v1/me` | Bearer access | opcional (você já tem o `sub` do seu próprio JWT parse) |
| POST | `/v1/auth/magic-link` | Bearer service_key | seu backend manda `email` + `subject`/`body` com `{{link}}` |
| POST | `/v1/auth/magic-link/consume` | nenhuma | proxy direto |
| POST | `/v1/auth/2fa/verify` | nenhuma | proxy direto |
| POST | `/v1/me/2fa/enable` | Bearer access | proxy direto |
| POST | `/v1/me/2fa/disable` | Bearer access | proxy direto |
| POST | `/v1/password/forgot` | Bearer service_key | seu backend manda `email` + `subject`/`body` com `{{link}}` |
| POST | `/v1/password/reset` | nenhuma | proxy direto |
| POST | `/v1/users` | Bearer service_key | + criar `Profile` local |
| GET | `/v1/users?page=N` | Bearer service_key | listar (paginado, 100/pág) / achar por e-mail percorrendo as páginas |
| GET | `/v1/users/:id` | Bearer service_key | detalhe |
| PATCH | `/v1/users/:id` | Bearer service_key | + espelhar em `Profile` local |
| POST | `/v1/invites` | Bearer service_key | `email` + `subject`/`body` com `{{link}}`; + guardar invite local (e-mail, role) |
| POST | `/v1/invites/accept` | nenhuma | + criar `Profile` local, marcar aceito |
| POST | `/v1/api-keys` | Bearer service_key | emitir chave (crua só nesta resposta) |
| GET | `/v1/api-keys?owner_user_id=&audience=` | Bearer service_key | listar chaves (metadados) |
| POST | `/v1/api-keys/verify` | Bearer service_key | validar `jns_…` recebida de um terceiro |
| POST | `/v1/api-keys/:id/revoke` | Bearer service_key | revogar (idempotente) |
| PATCH | `/v1/api-keys/:id` | Bearer service_key | renomear (só `name`) |

Exemplos completos, testados de ponta a ponta, estão no código de `crazy-back` — em
especial `features/auth/`, `features/admin/`, `features/invite/` e
`internal/janus/client.go` (o cliente HTTP que fala com o Janus). Para API keys e para o
`subject`/`body` dos e-mails, a fonte é o próprio Janus (`../janus/specs/04-contracts.md`
e `../janus/INTEGRATION.md`).
