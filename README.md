# PIP.DREAM.EXE

> *"I build the dreams you fall asleep inside."* — **Pip**, Junior Dream Engineer @ The Midnight Nursery

An interactive 1990s-inspired desktop operating system and bedtime narrative web experience built with React 19, Vite 8, Framer Motion, and the Web Audio API.

**Live Site:** [kunalxkumar.github.io/pip-dream-exe](https://kunalxkumar.github.io/pip-dream-exe/)

![React](https://img.shields.io/badge/React-19-61DAFB)
![Vite](https://img.shields.io/badge/Vite-8-646CFF)
![Framer Motion](https://img.shields.io/badge/Motion-Framer%20Motion-FF0055)

---

## Core Experiences

- **Project 01 — Lullaby Lab:** Procedural Web Audio API music-box synthesizer (`432 Hz`, `68 BPM` bedtime tempo) with individual chime pins and an automated wind-up lullaby player—zero external audio files and muted by default until user interaction.
- **Project 02 — Dream Delivery Routes:** Interactive SVG + Framer Motion route dispatcher tracking animated celestial dream packets.
- **Project 03 — Nightlight Collection:** Interactive desktop nightlight toggles (*Moon Bean*, *Star Pearl*, *Honey Lantern*) that shift ambient lighting and night mode.
- **Retro Desktop Side Quests:** `DREAMBOOK.TXT` guestbook (`localStorage`), bounded 16-node sparkle cursor trail, `#0042` session-aware visitor odometer, `SOURCE.TXT` viewer (`Alt+S`), and a 6-scene scroll chronicle (`23:47` to `01:03`).

---

## Accessibility & Performance

- **Zero Autoplay:** Audio remains muted until explicitly enabled via the taskbar or Lullaby Lab control.
- **Motion Safety:** Respects `prefers-reduced-motion` across cursor tracking, parallax, and particle effects.
- **Responsive Design:** Tested across mobile (`375px`–`430px`), tablet (`768px`–`1024px`), and desktop (`1440px+`) viewports.

---

## Local Development

```bash
git clone https://github.com/KunalxKumar/pip-dream-exe.git
cd pip-dream-exe

npm install
npm run dev
```

### Build & Lint

```bash
npm run build
npm run lint
```
