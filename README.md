# 🚀 Hashir Attari Portfolio — CI/CD Setup Guide

Auto-deploy to Railway on every `git push` to main.

---

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Run locally
uvicorn main:app --reload

# Open browser
http://localhost:8000
```

---

## CI/CD Setup (One Time)

### Step 1 — Get Railway Token
1. Go to [railway.app](https://railway.app) → Account Settings → Tokens
2. Click **Create Token** → name it `github-actions`
3. Copy the token

### Step 2 — Add to GitHub Secrets
1. GitHub repo → **Settings** → **Secrets and variables** → **Actions**
2. Click **New repository secret**
3. Name: `RAILWAY_TOKEN` | Value: paste token

### Step 3 — Add Environment Variables in Railway
1. Railway Dashboard → your project → **Variables** tab
2. Add: `GMAIL_USER` and `GMAIL_PASSWORD`

### Step 4 — Push and Watch it Deploy
```bash
git add .
git commit -m "feat: initial deploy"
git push origin main
```

Check: GitHub → **Actions** tab for live logs

---

## Project Structure

```
hashir_portfolio/
├── .github/
│   └── workflows/
│       └── deploy.yml         ← CI/CD pipeline
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── about.html
│   ├── skills.html
│   ├── projects.html
│   └── contact.html
├── static/
│   ├── css/style.css
│   ├── js/main.js
│   └── Muhammad_Hashir_Attari_Resume.pdf
├── main.py
├── requirements.txt
├── railway.toml               ← Railway config
├── vercel.json                ← Vercel config
├── Procfile                   ← Fallback start command
├── .gitignore
├── .env.example
└── portfolio_standalone.html  ← Single file version
```

---

## Pipeline Flow

```
git push origin main
        ↓
GitHub Actions triggers
        ↓
Job 1: Validate
  • Install requirements.txt
  • Check Python syntax
  • Verify all files exist
  • Test app imports correctly
        ↓ (if passed)
Job 2: Deploy
  • Railway CLI triggered
  • App rebuilt automatically
  • Live URL updated ✅
```

---

## Deploy to Vercel Instead

```bash
npm install -g vercel
vercel login
vercel --prod
```

Or connect GitHub repo at [vercel.com/new](https://vercel.com/new)

---

© 2026 Hashir Attari – AI Engineer Portfolio
