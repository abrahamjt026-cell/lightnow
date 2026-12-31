# LightNow — Household Power Priority Planner
[**Try LightNow live**](https://vercel-lightnow.vercel.app/)



https://github.com/user-attachments/assets/985a5f93-0f4c-4042-81e4-b48e67d7c017


**LightNow** helps households navigating unpredictable electricity decide **what to run first** when power returns — or pre-queue critical chores calmly during outages — using plain **English** or **Nigerian Pidgin**.

Built as a self-contained static web app (`index.html` + local visual assets) with zero build steps or external backend dependencies.

---

## Key Features

- **Outage Pre-Queueing (`Save for when light comes`)**: Pick quick chore chips (`Water`, `Phone`, `Iron`, `Laptop`, `Fridge`, `Lamp`), load the 1-click **Load Pidgin sample** / **Try in Planner →** demo flow, or type household needs while power is off. Jobs are ranked and saved locally in `localStorage`.
- **Live Power Session (`Light don come`)**: Lights the session indicator, starts a persisted session timer, displays an animated completion bar, and highlights the highest-priority task.
- **Fair Household Rotation (Owner-Preserved)**: Balances tasks round-robin across everyone listed in **Who is at home?** while keeping each person's assigned tasks intact as chores are checked off.
- **Carry Over Across Blackouts (`Light don go`)**: Clears completed chores and safely keeps unfinished jobs ready for the next power window.
- **Hybrid Planning Engine (Offline + Optional Gemini AI)**:
  - Runs instantaneously offline out of the box using built-in urgency rules.
  - Supports an optional Google Gemini API key (configured locally in **Settings**, defaulting to `gemini-3.1-flash-lite` with automatic `503` overload retry and Flash model fallback) for natural-language English and Pidgin planning.
- **Audible Queue Readout (`Read plan aloud`)**: Speaks remaining tasks using local TTS audio (when served with `/tts`), the browser Web Speech API, or Gemini TTS fallback, paired with a live visual readout banner.
- **Route-Aware Transitions & Charger Detection**: Distinct transition choreography across **Home**, **Planner**, **Settings**, and **How it works**, optional Battery API charger detection in supported browsers, and a direct **Source ↗** link to `https://github.com/abrahamjt026-cell/lightnow`.

---

## Project Structure

```text
lightnow/
├── index.html          # Complete single-file application (HTML, CSS, JS)
├── README.md           # Project documentation
└── assets/
    ├── hero-on.jpg     # Grid-on neighborhood illustration
    ├── hero-off.jpg    # Outage-mode neighborhood illustration
    └── home-calm.jpg   # Household priority desk scene
```

---

## Running Locally or Deploying

- **Open locally**: Open `index.html` directly in Chrome, Edge, or any modern browser, or serve the folder over HTTP (`http://localhost:4173/index.html`).
- **GitHub Pages**: Push these files to `https://github.com/abrahamjt026-cell/lightnow` and enable **Settings → Pages → Deploy from a branch (`main` / `/root`)**.

---

## Evidence & Disclosure

- **Built & working**: Priority planner, outage pre-queueing, offline keyword rules + optional Gemini fallback, audible readout with visual banner, and charger detection in supported browsers.
- **Not yet proven**: Multi-week field testing with real households across repeated outage and restoration cycles.
- **AI disclosure**: Built with help from Claude and Antigravity.

---

*Built by JT (`abrahamjt026-cell`).*


