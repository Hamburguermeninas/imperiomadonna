# 👑 Império Madonna — Intelligence Hub

## Estrutura

```
imperio-madonna/
├── api/
│   └── generate.js     ← Serverless function (chama a Anthropic com segurança)
├── public/
│   └── index.html      ← Frontend do app
├── vercel.json
└── .gitignore
```

## Deploy no Vercel

1. Suba o projeto no GitHub
2. Importe no [vercel.com](https://vercel.com)
3. Em **Settings → Environment Variables**, adicione:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** sua chave em [console.anthropic.com](https://console.anthropic.com)
4. Clique em **Deploy**

## Rodar localmente

```bash
npm i -g vercel
vercel dev
```

## GitHub

```bash
git init
git add .
git commit -m "🚀 Imperio Madonna Intelligence Hub"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/imperio-madonna.git
git push -u origin main
```
