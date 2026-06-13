# JCOGENIUS INFORMÁTICA — Site Institucional

Site cyberpunk/matrix single-file (HTML + CSS + JS) hospedado no **Cloudflare Pages**.

**Stack:** HTML5 semântico · CSS Custom Properties · Vanilla ES6 · Canvas Matrix Rain · Zero dependências runtime · Deploy estático

---

## 🚀 Deploy Rápido (3 opções)

### Opção A — Git + Cloudflare Pages (Recomendado, CI/CD automático)

```bash
# 1. Na pasta do projeto
cd "C:\Users\CARLOS ÓLIVER\JCOGENIUS_INFORMATICA"

# 2. Inicialize git e suba pro GitHub
git init
git add .
git commit -m "Initial: JCOGENIUS site"
# Crie repo em github.com/new (nome sugerido: jcogenius-site)
git remote add origin https://github.com/SEU_USUARIO/jcogenius-site.git
git branch -M main
git push -u origin main
```

**No Cloudflare Dashboard:**
1. **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**
2. Selecione `jcogenius-site`
3. Config:
   - **Build command:** *(vazio)*
   - **Build output directory:** `.`
   - **Root directory:** `/`
4. **Save and Deploy**

✅ Deploys automáticos a cada `git push` na `main`.

---

### Opção B — Wrangler CLI (Sem Git, direto do terminal)

```bash
# 1. Instale Wrangler
npm install -g wrangler   # ou: pnpm add -g wrangler

# 2. Login (abre browser)
wrangler login

# 3. Deploy
cd "C:\Users\CARLOS ÓLIVER\JCOGENIUS_INFORMATICA"
wrangler pages deploy . --project-name=jcogenius-site
```

URL gerada: `https://jcogenius-site.pages.dev`

**Com package.json (scripts prontos):**
```bash
pnpm install        # ou npm install
pnpm deploy         # deploy produção
pnpm deploy:preview # deploy branch preview
pnpm dev            # servidor local http://127.0.0.1:8788
```

---

### Opção C — Drag & Drop (Teste único, sem CLI)

1. Zip a pasta `JCOGENIUS_INFORMATICA` (com `index.html` na raiz)
2. Dashboard: **Workers & Pages** → **Create application** → **Pages** → **Upload assets**
3. Arraste o `.zip` → **Deploy**

---

## 🔐 Custom Domain (ex: `jcogenius.com.br`)

1. No projeto Pages → **Custom domains** → **Set up a custom domain**
2. Digite `jcogenius.com.br` (ou `www.jcogenius.com.br`)
3. Cloudflare mostra registros DNS:
   - **CNAME** `www` → `jcogenius-site.pages.dev` (proxy ON)
   - **CNAME** `@` → `jcogenius-site.pages.dev` (proxy ON) — *ou A/AAAA se apex*
4. Adicione no seu registrador (Registro.br, GoDaddy, Cloudflare Registrar, etc.)
5. Aguarde propagação (minutos a horas) → SSL automático

---

## ⚙️ Configuração CI/CD (GitHub Actions)

O workflow `.github/workflows/pages.yml` já está pronto. Precisa de **2 secrets** no repositório GitHub:

| Secret | Onde pegar |
|--------|------------|
| `CLOUDFLARE_API_TOKEN` | [Cloudflare Dashboard → My Profile → API Tokens → Create Token](https://dash.cloudflare.com/profile/api-tokens) → **Edit Cloudflare Workers** (Account + Zone resources) |
| `CLOUDFLARE_ACCOUNT_ID` | [Cloudflare Dashboard → Workers & Pages → Overview](https://dash.cloudflare.com/?to=/:account/workers) → copia o **Account ID** na lateral direita |

**No GitHub:** Settings → Secrets and variables → Actions → New repository secret (adicione os dois).

---

## 🛠️ Desenvolvimento Local

```bash
# Com Wrangler (simula Pages + Functions)
pnpm dev
# → http://127.0.0.1:8788

# Ou servidor estático simples
npx serve .
# python -m http.server 8000
```

---

## 📁 Estrutura

```
JCOGENIUS_INFORMATICA/
├── index.html           # Site completo (HTML+CSS+JS inline)
├── wrangler.toml        # Config Cloudflare Pages
├── package.json         # Scripts + wrangler dep
├── .github/
│   └── workflows/
│       └── pages.yml    # CI/CD GitHub Actions
└── README.md            # Este arquivo
```

---

## 🎨 Personalização Rápida

### Cores (edite `:root` no `index.html`)
```css
:root {
  --accent:  #00ff41;  /* Verde Matrix */
  --cyan:    #00ffff;  /* Ciano neon */
  --amber:   #ffb000;  /* Âmbar */
  --red:     #ff0033;  /* Vermelho glitch */
}
```

### E-mail do formulário (FormSubmit)
No `index.html`, busque:
```html
action="https://formsubmit.co/ajax/contato@jcogenius.com.br"
```
Troque `contato@jcogenius.com.br` pelo seu e-mail real.

### Conteúdo
- Textos: edite direto no `index.html`
- Projetos do portfólio: substitua os `<svg>` placeholders por `<img src="seu-print.png">`
- Ícones sociais: atualize URLs no footer e seção contato

---

## ♿ Acessibilidade & Performance

- ✅ `prefers-reduced-motion` respeitado (animações desligadas)
- ✅ Skip link, ARIA labels, focus visible
- ✅ Fontes `preload` + `media=print` hack
- ✅ Headers de segurança via `wrangler.toml` (CSP-ready)
- ✅ Cache agressivo para assets estáticos
- ✅ Sem JS externo, sem tracking

---

## 📞 Suporte

- **E-mail:** contato@jcogenius.com.br
- **GitHub:** github.com/jcogenius
- **LinkedIn:** linkedin.com/company/jcogenius

---

**JCOGENIUS INFORMÁTICA** — Engenharia de elite para problemas complexos.