# 🚀 Tutorial — Colocar o AudioLivro Todo Dia Online

## Visão geral do sistema

```
Comprador
  └─► Cartpanda (checkout)
        └─► Webhook → N8n (cria conta) → E-mail de acesso
                                                │
Site HTML (Vercel/Netlify)                      ▼
  └─► Supabase (banco de dados)         Cliente acessa o site
        └─► N8n (envia áudios 4x/dia)       └─► WhatsApp (Evolution API)
```

---

## PARTE 1 — Subir o site (HTML)

### Opção A — Vercel (recomendado, gratuito)

1. Acesse **[vercel.com](https://vercel.com)** e crie uma conta gratuita
2. Clique em **"Add New → Project"**
3. Selecione **"Upload"** (não precisa de GitHub)
4. Arraste a pasta do projeto inteira para o upload:
   - `index.html`
   - `admin.html`
   - `lp.html`
   - `registro-vip.html`
5. Clique em **Deploy**
6. Em segundos você terá um link tipo `audiolivro-xxx.vercel.app`
7. (Opcional) Em **Settings → Domains** adicione seu domínio próprio

### Opção B — Netlify (também gratuito)

1. Acesse **[netlify.com](https://netlify.com)** e crie uma conta
2. Na tela inicial, **arraste a pasta do projeto** direto na área indicada
3. Pronto — link gerado automaticamente tipo `amazing-name-123.netlify.app`
4. Para domínio próprio: **Site Settings → Domain management → Add domain**

> **Após subir o site:** copie o link gerado (ex: `https://audiolivrotododia.vercel.app`) — você vai precisar dele para configurar o N8n.

---

## PARTE 2 — Supabase (banco de dados)

O Supabase já está configurado no projeto. Só precisa verificar uma coisa:

1. Acesse **[supabase.com](https://supabase.com)** → seu projeto `audiolivro-todo-dia`
2. Vá em **Authentication → Settings**
3. Em **Email confirmations**: **desative** "Enable email confirmations"
   - Isso garante que usuários criados pelo N8n já ficam ativos imediatamente
4. Em **Site URL**: coloque o link do seu site (ex: `https://audiolivrotododia.vercel.app`)
5. Em **Redirect URLs**: adicione também `https://audiolivrotododia.vercel.app`

### Criar conta admin

Após subir o site:
1. Acesse `seusite.com/index.html` e crie uma conta com seu e-mail (`diegotupini@gmail.com`)
2. Acesse **Supabase → SQL Editor** e rode:
   ```sql
   UPDATE profiles SET is_admin = true 
   WHERE id = (
     SELECT id FROM auth.users WHERE email = 'diegotupini@gmail.com'
   );
   ```
3. Agora você consegue acessar `seusite.com/admin.html`

---

## PARTE 3 — N8n (automações)

### Instalar o N8n

**Opção A — N8n Cloud (mais fácil, pago ~$20/mês)**
1. Acesse **[n8n.io](https://n8n.io)** → **Get started** → crie conta
2. Você terá uma URL tipo `https://seunome.app.n8n.cloud`

**Opção B — Railway (grátis nos primeiros meses)**
1. Acesse **[railway.app](https://railway.app)** e crie conta
2. Clique em **New Project → Deploy from Template**
3. Busque por **"n8n"** e selecione o template oficial
4. Aguarde o deploy — você receberá uma URL pública
5. Acesse a URL, crie seu usuário/senha do N8n

**Opção C — VPS própria**
```bash
# Em qualquer Ubuntu/Debian
npm install -g n8n
n8n start --tunnel
```

---

### Importar os 4 workflows

Para cada arquivo JSON na pasta do projeto:

1. No N8n, clique em **"+ New workflow"**
2. Clique nos **3 pontos (⋮)** no canto superior direito → **"Import from file"**
3. Selecione o arquivo e importe
4. Repita para cada workflow:

| Arquivo | Função |
|---------|--------|
| `n8n_audiolivro_despacho.json` | Envia áudios 4x/dia via WhatsApp |
| `n8n_audiolivro_venda.json` | Cria conta quando alguém compra |
| `n8n_audiolivro_aprovacao.json` | Envia e-mail quando admin aprova |
| `n8n_audiolivro_sync_drive.json` | Sincroniza áudios do Google Drive |

---

### Configurar cada workflow

#### 1. `n8n_audiolivro_despacho` (envio de áudios)

1. Abra o workflow → clique no nó **"⚙️ Configurações"**
2. Preencha:
   ```
   SUPABASE_URL  = https://vmpymlqqbgfkmuvloqck.supabase.co
   SUPABASE_KEY  = (a chave anon do Supabase)
   EVOLUTION_URL = https://SUA-EVOLUTION-API.com
   EVOLUTION_KEY = SUA-CHAVE-EVOLUTION
   INSTANCE_NAME = nome-da-sua-instancia
   ```
3. Clique em **"Save"** e depois **"Activate"** (toggle no canto superior)

#### 2. `n8n_audiolivro_venda` (webhook de compra)

1. Abra o workflow → nó **"⚙️ Configurações"**
2. Preencha:
   ```
   SUPABASE_URL      = https://vmpymlqqbgfkmuvloqck.supabase.co
   SUPABASE_SERVICE_KEY = (service_role key do Supabase — veja abaixo)
   SITE_URL          = https://SEU-SITE.vercel.app
   ```
3. Clique no nó **"📥 Webhook Venda"** → copie a **Webhook URL** gerada
4. Cole essa URL no **Cartpanda** como webhook de pós-venda
5. Configure a credencial SMTP (veja seção SMTP abaixo)
6. **Ative** o workflow

#### 3. `n8n_audiolivro_aprovacao` (e-mail de aprovação)

1. Abra o workflow → nó **"⚙️ Configurações"**
2. Preencha:
   ```
   SUPABASE_URL     = https://vmpymlqqbgfkmuvloqck.supabase.co
   SUPABASE_KEY     = (service_role key)
   SITE_URL         = https://SEU-SITE.vercel.app
   FROM_EMAIL       = seu@email.com
   ```
3. Copie a **Webhook URL** do nó **"📥 Webhook Aprovação"**
4. No painel admin (`admin.html` → aba **Aprovações**), cole essa URL no campo "URL do webhook N8n"
5. **Ative** o workflow

#### 4. `n8n_audiolivro_sync_drive` (Google Drive)

1. Abra o workflow → nó **"⚙️ Configurações"**
2. Preencha `SUPABASE_URL` e `SUPABASE_KEY`
3. No nó **"📂 Listar arquivos no Drive"**, configure a credencial Google Drive OAuth2:
   - Clique em **"Create new credential"**
   - Siga o fluxo OAuth do Google
4. **Ative** o workflow (vai rodar toda madrugada)

---

### Onde encontrar a Service Role Key do Supabase

1. **Supabase → Settings → API**
2. Em **Project API keys**, copie a **`service_role`** (a segunda chave, secreta)
3. **Nunca coloque essa chave no frontend** — só no N8n

---

### Configurar SMTP (para envio de e-mails)

No N8n, vá em **Settings → Credentials → New → SMTP**:

**Usando Gmail:**
```
Host:  smtp.gmail.com
Port:  587
User:  seuemail@gmail.com
Pass:  (senha de app — veja abaixo)
```

Para criar senha de app no Gmail:
1. Acesse myaccount.google.com → Segurança
2. Ative **Verificação em duas etapas** (se não estiver)
3. Busque **"Senhas de app"** → gere uma para "E-mail / Windows"
4. Use essa senha de 16 caracteres no campo Pass acima

**Usando outros provedores (Brevo, SendGrid, Mailgun):**
- Brevo (gratuito até 300 e-mails/dia): smtp.brevo.com, porta 587

---

## PARTE 4 — Evolution API (WhatsApp)

A Evolution API é o serviço que envia os áudios pelo WhatsApp.

### Instalar no Railway (mais fácil)

1. Acesse **[railway.app](https://railway.app)**
2. **New Project → Deploy from GitHub** → busque `EvolutionAPI/evolution-api`
3. Configure as variáveis de ambiente:
   ```
   AUTHENTICATION_API_KEY = crie-uma-chave-forte-aqui
   DATABASE_ENABLED = true
   ```
4. Aguarde o deploy e copie a URL gerada

### Conectar o WhatsApp

1. Acesse `https://SUA-EVOLUTION.railway.app/` → Swagger UI
2. **POST /instance/create** com:
   ```json
   { "instanceName": "audiolivro", "token": "SUA-CHAVE", "qrcode": true }
   ```
3. **GET /instance/connect/audiolivro** → vai gerar um QR Code
4. **Escaneie o QR** com o WhatsApp do celular que vai enviar os áudios
5. Pronto — o número está conectado

---

## PARTE 5 — Configurar o Cartpanda (webhook de venda)

1. Acesse seu painel do Cartpanda → **Configurações → Webhooks**
2. Adicione a URL do webhook do N8n (copiada na etapa do `n8n_audiolivro_venda`)
3. Evento: **Compra aprovada / Purchase completed**
4. Salve

> Cada vez que alguém comprar, o Cartpanda vai chamar o N8n, que cria a conta e envia o e-mail de acesso automaticamente.

---

## PARTE 6 — Checklist final antes de lançar

- [ ] Site no ar (Vercel/Netlify) e acessível
- [ ] Supabase com email confirmation **desativado**
- [ ] Sua conta criada e `is_admin = true` no banco
- [ ] Painel admin acessível (`/admin.html`)
- [ ] Pelo menos 1 livro cadastrado no admin com partes de áudio
- [ ] `n8n_audiolivro_despacho` ativo e testado
- [ ] `n8n_audiolivro_venda` ativo com URL no Cartpanda
- [ ] `n8n_audiolivro_aprovacao` ativo com URL no painel admin
- [ ] Evolution API conectada com WhatsApp
- [ ] Número do WhatsApp configurado no admin (aba Configurações)
- [ ] Link VIP testado: `seusite.com/registro-vip.html?key=SUA-CHAVE`
- [ ] Landing page testada (`/lp.html`)

---

## Resumo de links importantes

| O quê | Onde |
|-------|------|
| Site principal | `seusite.com/index.html` |
| Landing page | `seusite.com/lp.html` |
| Painel admin | `seusite.com/admin.html` |
| Link VIP | `seusite.com/registro-vip.html?key=SUA-CHAVE` |
| Checkout | `https://creativesistema.mycartpanda.com/checkout/210883760:1` |
| Supabase | `https://supabase.com/dashboard/project/vmpymlqqbgfkmuvloqck` |

---

*Dúvidas? Abra o Claude e descreva o problema — com os arquivos do projeto na pasta, consigo ajudar a depurar qualquer etapa.*
