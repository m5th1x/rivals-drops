# Rivals Drops — Deployment Guide

## Files in this folder
- `index.html` — the full website
- `server.js` — tiny Express server (required for Render)
- `package.json` — dependencies
- `render.yaml` — Render config

## How to host on Render (free, takes 5 minutes)

### Step 1 — Put files on GitHub
1. Go to github.com and create a free account
2. Click "New repository" → name it `rivals-drops` → click Create
3. Upload all 4 files from this folder into the repo

### Step 2 — Connect to Render
1. Go to render.com and sign up free (use your GitHub account)
2. Click "New" → "Web Service"
3. Connect your GitHub account and select your `rivals-drops` repo
4. Render auto-detects everything from render.yaml
5. Click "Deploy" — your site goes live in ~2 minutes

### Step 3 — Your site is live!
You'll get a free URL like: `https://rivals-drops.onrender.com`
Share it anywhere!

## Admin Panel
- Open with: Ctrl + Shift + A (secret keyboard shortcut — no visible button)
- Username: RivalsOwner
- Password: Rivals@Secure#2025!

## Security features included
- Password hashed with SHA-256 (never stored as plaintext)
- Lockout after 5 failed attempts (60 seconds, persists through refresh)
- Session auto-expires after 30 minutes
- XSS protection on all user inputs
- Admin panel hidden (no visible link)
- Image uploads limited to 2MB
- Security headers on all responses
