# Velm Backend — Guia de Instalação e Configuração

## Pré-requisitos
- Node.js 20+
- PostgreSQL 15+
- Redis (local ou Upstash)
- Conta na Evolution API (self-hosted ou cloud)
- Conta Anthropic (Claude API)
- Conta Stripe
- Conta Resend (e-mails)
- Conta AbacatePay (PIX dos clientes)

---

## 1. Instalação

```bash
git clone https://github.com/seu-usuario/velm-backend
cd velm-backend
npm install
```

---

## 2. Configuração do banco

```bash
# Criar banco PostgreSQL
createdb velm_db

# Copiar e preencher variáveis
cp .env.example .env
# Edite o .env com suas credenciais

# Rodar migrations
npx prisma migrate dev --name init

# Popular com planos e admin inicial
npm run db:seed
```

---

## 3. Configurar Stripe

### No dashboard do Stripe (https://dashboard.stripe.com):

1. Criar dois produtos:
   - **Velm Starter** → R$ 97,00/mês → copiar o Price ID → colar em `STRIPE_PRICE_STARTER`
   - **Velm Pro** → R$ 249,00/mês → copiar o Price ID → colar em `STRIPE_PRICE_PRO`

2. Configurar Webhook:
   - URL: `https://api.velm.app/webhooks/stripe`
   - Eventos a escutar:
     - `checkout.session.completed`
     - `invoice.paid`
     - `invoice.payment_failed`
     - `customer.subscription.deleted`
     - `customer.subscription.updated`
   - Copiar o **Webhook Secret** → colar em `STRIPE_WEBHOOK_SECRET`

3. Ativar Portal do Cliente:
   - Dashboard → Billing → Customer portal → Ativar
   - Configurar quais ações o cliente pode fazer (cancelar, trocar cartão)

### Teste local com Stripe CLI:
```bash
npm install -g stripe
stripe login
stripe listen --forward-to localhost:3001/webhooks/stripe
```

---

## 4. Configurar Evolution API (WhatsApp)

### Opção A — Self-hosted (VPS)

```bash
# Na sua VPS (Ubuntu 22.04):
git clone https://github.com/EvolutionAPI/evolution-api
cd evolution-api

# Copiar e configurar
cp .env.example .env
# Editar .env: definir AUTHENTICATION_API_KEY (salvar no .env do velm como EVOLUTION_API_KEY)

# Subir com Docker
docker-compose up -d

# Configurar nginx para expor na URL
# evolution.seudominio.com.br → porta 8080
```

### Opção B — Evolution API Cloud (mais simples)
- Criar conta em https://evolution.api.com
- Copiar a URL e API Key para o `.env`

### Webhook automático
O Velm cria o webhook automaticamente quando o lojista conecta o WhatsApp.
O formato da URL será: `https://api.velm.app/webhooks/whatsapp/{tenantId}`

---

## 5. Configurar domínio e HTTPS

```bash
# Cloudflare (recomendado):
# 1. Adicionar domínio ao Cloudflare
# 2. Criar registro A: api.velm.app → IP da sua VPS/Railway
# 3. Ativar proxy (nuvem laranja)
# 4. SSL/TLS → Full (strict)
```

---

## 6. Deploy em produção (Railway)

```bash
# Instalar Railway CLI
npm install -g @railway/cli
railway login

# Criar projeto
railway init

# Adicionar PostgreSQL
railway add --plugin postgresql

# Adicionar Redis
railway add --plugin redis

# Configurar variáveis de ambiente
railway variables set DATABASE_URL=... JWT_SECRET=... # (todas as variáveis do .env)

# Deploy
railway up

# Rodar migrations em produção
railway run npx prisma migrate deploy
railway run npm run db:seed
```

---

## 7. Rodar em desenvolvimento

```bash
npm run dev
# API disponível em http://localhost:3001

# Em outro terminal — escutar webhooks Stripe:
stripe listen --forward-to localhost:3001/webhooks/stripe
```

---

## Endpoints da API

### Autenticação
| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/auth/register` | Criar conta |
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/refresh` | Renovar token |
| POST | `/api/auth/logout` | Logout |
| POST | `/api/auth/forgot-password` | Solicitar reset de senha |
| POST | `/api/auth/reset-password` | Redefinir senha |
| GET | `/api/auth/verify-email` | Verificar e-mail |

### Lojista (requer auth)
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/tenant/profile` | Perfil do lojista |
| PATCH | `/api/tenant/profile` | Atualizar perfil |
| GET | `/api/tenant/dashboard` | Métricas do painel |
| GET | `/api/tenant/plan` | Plano atual + faturas |
| POST | `/api/tenant/plan/checkout` | Criar checkout Stripe |
| POST | `/api/tenant/plan/portal` | Portal de gerenciamento |
| GET | `/api/tenant/whatsapp/status` | Status WhatsApp |
| POST | `/api/tenant/whatsapp/connect` | Gerar QR code |
| DELETE | `/api/tenant/whatsapp/disconnect` | Desconectar |

### Cardápio
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/menu/` | Listar categorias e itens |
| POST | `/api/menu/categories` | Criar categoria |
| POST | `/api/menu/items` | Criar item |
| PATCH | `/api/menu/items/:id` | Atualizar item |
| PATCH | `/api/menu/items/:id/toggle` | Ativar/pausar item |
| DELETE | `/api/menu/items/:id` | Deletar item |
| GET | `/api/menu/public/:slug` | Cardápio público |

### Pedidos
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/orders/` | Listar pedidos |
| GET | `/api/orders/:id` | Detalhes do pedido |
| PATCH | `/api/orders/:id/status` | Atualizar status |
| POST | `/api/orders/:id/cancel` | Cancelar pedido |
| POST | `/api/orders/:id/pix` | Gerar link PIX |
| GET | `/api/orders/reports/summary` | Relatório de vendas |

### Admin (requer role admin)
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/admin/dashboard` | Dashboard do SaaS |
| GET | `/api/admin/tenants` | Listar todos os lojistas |
| GET | `/api/admin/tenants/:id` | Detalhes de um lojista |
| PATCH | `/api/admin/tenants/:id/status` | Ativar/suspender |
| GET | `/api/admin/mrr-history` | Histórico MRR 12 meses |
| GET | `/api/admin/churn-risk` | Lojas em risco |
| GET | `/api/admin/invoices/issues` | Pagamentos com problema |

---

## Fluxo completo de pagamento do lojista

```
1. Lojista clica "Assinar Pro" no painel
2. Frontend chama POST /api/tenant/plan/checkout {planSlug: "pro"}
3. Backend cria Customer no Stripe (se não existir)
4. Backend cria Checkout Session e retorna checkoutUrl
5. Frontend redireciona para checkoutUrl (página Stripe)
6. Lojista insere cartão e confirma
7. Stripe chama webhook POST /webhooks/stripe
8. Backend verifica HMAC da assinatura
9. Evento "checkout.session.completed" → ativa o plano
10. Backend envia e-mail de confirmação
11. Frontend verifica /api/tenant/plan → planStatus = "active"
```

## Fluxo PIX dos clientes finais

```
1. Cliente pede via WhatsApp e escolhe PIX
2. Agente detecta pedido confirmado → cria Order no banco
3. Agente chama POST /api/orders/{id}/pix
4. Backend chama AbacatePay API → retorna link + QR code
5. Agente envia link para o cliente no WhatsApp
6. Cliente paga
7. AbacatePay chama webhook POST /webhooks/abacatepay
8. Backend atualiza Order.paymentStatus = "paid"
9. Backend notifica lojista (push) e cliente (WA) automaticamente
```

---

## Segurança — checklist de produção

- [ ] JWT_SECRET é aleatório e tem 64+ bytes
- [ ] ENCRYPTION_KEY é aleatório e tem 32 bytes exatos
- [ ] .env não está no repositório (.gitignore)
- [ ] HTTPS ativo em todas as rotas (Cloudflare)
- [ ] Webhook Stripe validando assinatura HMAC
- [ ] Rate limiting ativo no login (5 tentativas/15min)
- [ ] Erros internos não retornam stack trace em produção
- [ ] Backups automáticos do PostgreSQL ativados
- [ ] Sentry configurado para alertas de erros
- [ ] 2FA ativado no admin do SaaS
