# Project Notes

---

## Step 1 — Repo Setup ✓

---

## Step 2 — Live Site Audit (2026-04-10)
**Tested:** https://empathar.com, /about, /roadmap

### Pages

| Page | Status |
|---|---|
| https://empathar.com | LOADS — headline, Initialize Scan CTA, HUD, legend, tips feed all present |
| https://empathar.com/about | LOADS — privacy statement, detection modules, launch CTA |
| https://empathar.com/roadmap | LOADS — 5 phases, v1.0 shipped through v1.4 planned |

### Items Requiring Live Camera Testing (UNTESTABLE via fetch)
- Camera access — does getUserMedia prompt fire and succeed?
- AR overlay render — do skeleton/battery overlays draw on video?
- Battery score changes dynamically with posture/expression/movement?
- Mobile layout and performance

### Issues Found

| Severity | Issue | Likely Origin | Type |
|---|---|---|---|
| HIGH | No `<meta name="viewport">` tag in HTML — mobile browsers render at desktop scale, breaking mobile layout | `index.html` `<head>` | Bug / missing tag |
| LOW | Debug `console.log()` statements left in production (clap detection) | JS source | Cleanup |
| INFO | Runtime model fetches from Google Storage — could fail on restricted networks (e.g., conference venue wifi) | MediaPipe setup | Deployment risk |
| INFO | Live demo URL on CODAME listing is `empath-ar.vercel.app` — should be updated to `empathar.com` | CODAME listing | Manual update needed |

### CODAME Listing — Update Required (Manual)
- **Contact CODAME** to update live demo URL from `empath-ar.vercel.app` → `empathar.com`
- Remind in Step 4 (README / final prep)

---

## CODAME Listing — https://www.codame.com/p/empathar

**Status: LIVE**

### Current Title
EmpathAR

### Current Description
"Ever wanted to read the room? EmpathAR uses your camera to detect posture, expression, and movement in real time, translating them into a live Social Battery overlay for everyone in frame."

### Category
Interactive installation

### Team
- Vanessa Cuevas — Product Designer
- Yogiti S.
- Kriti Shukla

### Technologies Listed
- MediaPipe (pose and face landmarking), JavaScript, WebGL, WebAssembly
- Vercel (deployment)
- Device camera (no additional hardware)
- AI Tools: ChatGPT, Claude Code

### Live Demo URL on listing
`empath-ar.vercel.app` ← needs to be updated to `empathar.com`

### Tags
AR, AI, computer vision, social intelligence, on-device ML, emotional awareness

---

## Repo Setup
- Phase 4: fill in README.md with full documentation
