# 🔥 FIRE Calculator

Track your Financial Independence, Retire Early (FIRE) position across 3 lifestyle types.

## Features
- **Lean FIRE** — Frugal lifestyle at 70% of current spend (4% rule)
- **Regular FIRE** — Same lifestyle as today (4% rule)
- **Fat FIRE** — Luxury lifestyle at 150% of current spend (3% rule)
- Shows retirement age, target corpus, safe monthly withdrawal
- "Retire Today" panel showing what you can safely spend right now

## Run Locally

### Prerequisites
- Node.js 16+ installed → https://nodejs.org

### Steps
```bash
# 1. Install dependencies
npm install

# 2. Start the app
npm start
```
App opens at http://localhost:3000

## Deploy Free in 2 Minutes

### Option A — Vercel (recommended)
1. Push this folder to GitHub
2. Go to https://vercel.com → Import repo → Deploy
3. Get a live URL like `https://fire-calc.vercel.app`

### Option B — Netlify
```bash
npm run build
```
Then drag the `build/` folder to https://netlify.com/drop

### Option C — StackBlitz (no install)
1. Go to https://stackblitz.com/fork/react
2. Replace App.jsx with src/App.jsx content
3. Click Share for an instant link

## Project Structure
```
fire-calc/
├── public/
│   └── index.html
├── src/
│   ├── App.jsx       ← Main calculator (edit this)
│   └── index.js
├── package.json
└── README.md
```

## Disclaimer
For educational purposes only. Not financial advice.
