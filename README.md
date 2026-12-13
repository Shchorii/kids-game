# משחק המילים של נטע 🎮

Hebrew spelling, English vocabulary, and math games for kids.

## Stack
- **Frontend**: React 18, Vite, Tailwind CSS, Framer Motion
- **Backend**: Vercel Serverless Functions
- **Storage**: GitHub Contents API
- **TTS**: Azure Speech for Hebrew and OpenAI for English
- **Domain**: `gameapp.idanshchori.com`

## Setup

### 1. Install deps
```bash
npm install
```

### 2. Environment variables (Vercel dashboard)
- `STORAGE_REPO` and `STORAGE_TOKEN` for the GitHub storage repository
- `AZURE_SPEECH_REGION` and `AZURE_SPEECH_KEY` for Hebrew speech
- `OPENAI_API_KEY` for English speech and sentence generation

### 3. DNS
- Vercel dashboard → Domains → `idanshchori.com`
- Add record: `gameapp` → points to this project
- (Auto-handled since idanshchori.com nameservers are on Vercel)

### 4. Deploy
```bash
git push  # Vercel auto-deploys from main
```

## Local dev
```bash
npm run dev
```
Vite serves the frontend. Speech and storage require the Vercel API routes and their server-side configuration.

## Pages
| Route | Description |
|-------|-------------|
| `/` | Home — game picker |
| `/spelling` | שמע ובנה — Hebrew spelling |
| `/english` | English vocabulary game |
| `/math` | משחק חשבון — math game |
| `/admin` | Word management |
| `/leaderboard` | Scores |
