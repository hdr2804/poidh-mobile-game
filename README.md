# 📸 PICS OR IT DIDN'T HAPPEN — a poidh mobile game

An endless, touch-first browser game built for
[poidh bounty #1584 — "Make the best poidh mobile game 🕹️"](https://poidh.xyz/base/bounty/1584).

**▶ Play it live: https://hdr2804.github.io/poidh-mobile-game/**

Words are cheap. Pics are proof. Proof is falling from the sky — photos,
receipts, location pins, clips — and it's your job to capture it before it
hits the ground. Just watch out for the fakes: anything that smells like
"trust me bro" costs you a heart.

## How to play

- 👆 **Tap the proof** — 📸 🖼️ 📍 🧾 🎥 📷 🔎 🗺️ are worth **10 points** each.
  A rare golden 🌟 is worth **50**.
- 🔥 **Chain captures** to build your combo — every 8 combo raises your
  multiplier, up to **×5**.
- 💬 **Never tap "trust me bro"** — fake claims cost **1 of your 3 hearts**.
- 💔 **Dropped proof costs a heart too** — proof (golden included) that hits
  the ground drains a heart and resets your combo.
- ❤️ **Rare heart drops heal you** — a glowing heart falls now and then
  (~4% of spawns); tap it to win a heart back, or **+50 points** if your
  hearts are already full. Missing it costs nothing.
- ♾️ **No clock, no score cap** — the run ends only when all 3 hearts are
  gone. Speed ramps up the whole run — spawns get faster, fakes get sneakier.
- ⏸️ **Pause anytime** with the HUD button (or by switching tabs) and resume
  right where you left off.

Works on any phone browser (portrait, one thumb) and on desktop. No installs,
no accounts, no downloads.

## Tech

- A single self-contained `index.html` — vanilla HTML/CSS/JS, zero
  dependencies, zero external assets (emoji + CSS art only).
- `requestAnimationFrame` game loop with delta-time physics, combo/multiplier
  scoring, lives, an endless survival loop with a rising difficulty ramp,
  pause/resume, and tiny WebAudio sound effects (mutable, no audio files).
- High score kept in `localStorage`. OG/Twitter cards wired to `og.png`.

## License

[MIT](LICENSE) — free to use, modify, host, and redistribute, including
commercially. Built for poidh, in the spirit of the bounty.
