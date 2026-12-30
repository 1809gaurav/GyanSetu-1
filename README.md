<div align="center">

<img src="docs/banner.svg" alt="Gyaansetu: knowledge should reach everyone" width="100%">

<br>

![React](https://img.shields.io/badge/React-19-d4af37?style=flat-square&logo=react&logoColor=white&labelColor=0a1633)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-d4af37?style=flat-square&logo=typescript&logoColor=white&labelColor=0a1633)
![Vite](https://img.shields.io/badge/Vite-8-d4af37?style=flat-square&logo=vite&logoColor=white&labelColor=0a1633)
![Tailwind](https://img.shields.io/badge/Tailwind-3.4-d4af37?style=flat-square&logo=tailwindcss&logoColor=white&labelColor=0a1633)
![three.js](https://img.shields.io/badge/three.js-3D-d4af37?style=flat-square&logo=threedotjs&logoColor=white&labelColor=0a1633)
![Vercel](https://img.shields.io/badge/Vercel-deploy-d4af37?style=flat-square&logo=vercel&logoColor=white&labelColor=0a1633)

### A bridge between a lecture and the student who needs it.

Gyaansetu reshapes online lectures around how you see, hear, read and move.

<br>

[**Website**](https://gyansetu-amber.vercel.app) · [**Web app**](https://gyansetu-khaki.vercel.app) · [**Extension**](https://gyaansetu-dnfe.onrender.com) · [**Architecture**](#-architecture) · [**Quick start**](#-quick-start)

<img src="docs/divider.svg" alt="" width="100%">

</div>

## ⚡ Preview

<div align="center">
<a href="https://gyansetu-amber.vercel.app"><img src="docs/live-preview.svg" alt="Slideshow of the website: Home, About, App, Extension and Contact" width="100%"></a>
<br><sub>Animated screenshots. Click to open the live site.</sub>
</div>

<img src="docs/divider.svg" alt="" width="100%">

## 🖥️ Screenshots

<table>
<tr><td width="50%" align="center"><img src="docs/screenshots/home.jpg" alt="Home section"><br><b>Home</b></td><td width="50%" align="center"><img src="docs/screenshots/about.jpg" alt="About section"><br><b>About</b></td></tr>
<tr><td width="50%" align="center"><img src="docs/screenshots/app.jpg" alt="App section"><br><b>App</b></td><td width="50%" align="center"><img src="docs/screenshots/extension.jpg" alt="Extension section"><br><b>Extension</b></td></tr>
</table>

<img src="docs/divider.svg" alt="" width="100%">

## ♿ Extension capabilities

| Capability | What it does | Status |
| --- | --- | --- |
| Read Screen | Reads the writing on a lecture frame aloud | ✅ Live |
| Voice commands | Play, pause, rewind, speed, captions, fullscreen | ✅ Live |
| Focus mode | Hides sidebar, comments and chat on YouTube | ✅ Live |
| Reading themes | High-contrast and yellow-on-black | ✅ Live |
| Large control bar | Bigger targets for player controls | ✅ Live |
| Auto captions | Turns on YouTube captions where available | ✅ Live |
| Physics Wallah and Unacademy tuning | Basic support today | 🧪 Beta |
| Dyslexia-friendly fonts | Dedicated reading face | 🗓️ Planned |
| Live captions and sound alerts | Real-time captions and audio cues | 🗓️ Planned |

**Shortcuts:** `F` focus mode · `G` voice commands · `H` read screen · `Esc` stop speaking · `?` list shortcuts

<img src="docs/divider.svg" alt="" width="100%">

## 🏗️ Architecture

<p align="center"><img src="docs/architecture.svg" alt="The marketing site on Vercel links to the web app, which uses an Express API on Render with Neon PostgreSQL and Gemini, and to the extension page on Render" width="100%"></p>

This repository holds the **marketing site** only. The web app lives in [GYAANSETU](https://github.com/1809gaurav/GYAANSETU).

<img src="docs/divider.svg" alt="" width="100%">

## 🚀 Quick start

You need Node.js 22.12 or newer.

```bash
git clone https://github.com/1809gaurav/GyanSetu-1.git
cd GyanSetu-1
npm ci
npm run dev        # http://localhost:5173
```

| Command | Does |
| --- | --- |
| `npm run build` | Type-check and production build |
| `npm test` | Unit tests |
| `npm run qa` | Playwright screenshots (needs the dev server) |
| `npm run check-links` | Checks the URLs set in environment variables |

<details>
<summary><b>Configuration</b></summary>

`VITE_APP_URL` and `VITE_EXTENSION_URL` override the default live links in `src/siteConfig.ts`. See `.env.example` for contact and social links.

</details>

<details>
<summary><b>Project structure</b></summary>

```
public/            logo, 3D model, 404
scripts/           link checker, QA
src/components/    header, dock, footer, MacBook, AeroShards
src/sections/      Hero, About, AppShowcase, Extension, Contact
src/siteConfig.ts  links and product facts
```

</details>

<img src="docs/divider.svg" alt="" width="100%">

## 📌 Good to know

- Gyaansetu is an independent project, not affiliated with Physics Wallah, Unacademy or YouTube.
- Voice features depend on browser support.
