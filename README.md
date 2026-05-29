# Tudo Vira Filme Experience

Landing page do evento presencial — Novembro 2026, São Paulo.

## Estrutura

```
/
├── index.html        # Landing page completa
├── assets/
│   ├── vid1.mp4      # Depoimento aluno 1
│   └── vid2.mp4      # Depoimento aluno 2
├── vercel.json       # Configuração Vercel
└── .gitignore
```

## Deploy no Vercel

### Via GitHub (recomendado)
1. Suba este repositório no GitHub
2. Acesse [vercel.com](https://vercel.com) → "Add New Project"
3. Importe o repositório
4. Clique em **Deploy** — sem configuração extra necessária

### Via Vercel CLI
```bash
npm i -g vercel
vercel --prod
```

## Deploy manual (arrastar e soltar)
1. Acesse [vercel.com/new](https://vercel.com/new)
2. Arraste a pasta inteira para a área de upload

## GitHub
```bash
git init
git add .
git commit -m "feat: landing page Tudo Vira Filme Experience"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/tudo-vira-filme.git
git push -u origin main
```
