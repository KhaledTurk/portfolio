# Copy everything below this line and paste it to Sonnet

---

Build me a fun, interactive web app called **Face-Off: Two AIs Argue**. It's a portfolio project where a visitor picks two AI personas and a topic, then watches the two characters debate each other in real time, turn by turn. Create it as plain **HTML + CSS + vanilla JavaScript** — no frameworks, no build step. It must run by double-clicking `index.html` and be ready to host on GitHub Pages.

Create these files:
- `index.html`
- `style.css`
- `script.js` — all app logic
- `personas.js` — preset persona and topic definitions
- `demo-debate.js` — a pre-scripted sample debate for visitors without an API key

## What the app does
1. **Setup screen:** the visitor picks **Debater A**, **Debater B**, and a **topic**. Each can be chosen from fun presets or typed in as custom text. They also pick the **number of rounds** (2–6, default 3).
2. **The debate:** clicking "Start the Face-Off" opens an arena where the two debaters take turns arguing. Debater A opens, Debater B responds, and they alternate for the chosen number of rounds. Each argument streams in live with a typewriter effect so it feels like they're speaking.
3. **Two ways to run it:**
   - If the visitor has entered their own Anthropic API key, the debate is generated live by the Claude API.
   - If there's **no key**, a "Watch a Demo" button plays a **pre-scripted debate** from `demo-debate.js` using the exact same animations, so keyless visitors still see how it works.

## Personas & topics (put these in `personas.js`)
Provide these preset personas, each with an emoji avatar and a distinct personality system prompt:
- 🏴‍☠️ **Pirate** — swashbuckling, says "arr", nautical metaphors
- 🎭 **Shakespeare** — flowery Elizabethan English, iambic flair
- 👨‍🍳 **Gordon Ramsay** — furious celebrity chef, cooking insults
- 🏄 **Surfer Dude** — laid-back, "dude", "gnarly", chill
- 🤖 **AI Overlord** — cold, robotic, superior
- 🧢 **Toddler** — simple words, stubborn, "because I said so"
- 🕵️ **Sherlock Holmes** — deductive, condescendingly logical
- 💪 **Motivational Coach** — relentlessly positive, hype

Provide these preset topics (plus a "Custom topic" text field):
- Is a hotdog a sandwich?
- Is cereal a soup?
- Pineapple on pizza: yes or no?
- Cats vs dogs
- Are we living in a simulation?
- Should the toilet paper roll go over or under?

## How the AI debate works (the interesting part — treat each persona as its own agent)
- Each debater is an **independent agent** with its own system prompt = its personality + the instruction "You are debating the topic '{topic}'. Stay fully in character. Keep each argument punchy — 2–4 sentences. Directly rebut your opponent's last point."
- Maintain the running transcript. On each turn, call the Claude API for the current debater, passing the topic and the opponent's previous arguments as context so they actually respond to each other.
- Alternate turns A → B → A → B … for the chosen number of rounds (one round = one argument each).

### Claude API details (important — get these right)
- Call the Anthropic Messages API directly from the browser with `fetch` to `https://api.anthropic.com/v1/messages`.
- Required headers:
  - `x-api-key: <the visitor's key>`
  - `anthropic-version: 2023-06-01`
  - `anthropic-dangerous-direct-browser-access: true`  ← required, or the browser call is blocked by CORS
  - `content-type: application/json`
- Use **streaming** (`"stream": true`) and render tokens as they arrive for the live typewriter effect. Handle the SSE stream by reading the response body reader and parsing `content_block_delta` events.
- Add a **model selector** in settings with two options: `claude-haiku-4-5-20251001` (labeled "Fast & cheap", default) and `claude-sonnet-5` (labeled "Smarter"). Set `max_tokens` to ~300 per turn.
- Gracefully handle errors (invalid key, rate limit, network) with a friendly inline message — never a raw stack trace.

### API key handling (privacy matters — be explicit)
- A **Settings** button (gear icon) opens a small panel with a password-type input for the Anthropic API key.
- Store the key **only in `localStorage`**, and show a clear note: "Your key is stored only in your browser and sent directly to Anthropic — it never touches any server."
- Provide a "Clear key" button.

## Design system (match my portfolio exactly)
**Style:** dark, modern, playful-but-polished. Use CSS custom properties in `:root`.

**Colors:**
- Background: `#0A0F0D`
- Surface/cards: `#111816`, border `1px solid #1F2B26`
- Text: `#F4F7F6`, muted `#94A39D`
- **Debater A accent (emerald):** `#10B981`
- **Debater B accent (contrast — cyan/sky):** `#38BDF8`
- Use each debater's accent color consistently: their side, their name, their speech bubbles, their avatar ring.

**Typography (Google Fonts):**
- Headings: Space Grotesk (700)
- Body: Inter
- Labels, round counter, monospace touches: JetBrains Mono

**Layout & feel:**
- **Header** with the app name "Face-Off" and a link on the right labeled "← Back to portfolio" pointing to `../Portfolio/index.html` (I'll fix the path when I host it).
- **Arena:** two debaters shown on opposing sides — Debater A on the left (emerald), Debater B on the right (cyan). Each turn appears as a speech bubble aligned to that debater's side, with their emoji avatar and name label. A "typing…" indicator shows on the active side before their text streams in.
- A **round counter** ("Round 2 of 3") in mono at the top of the arena.
- Controls: **Start**, **Stop** (interrupt mid-debate), **Rematch** (same setup again), **New Face-Off** (back to setup).
- A **"Copy transcript"** button so people can share funny debates.
- Subtle entrance animations on bubbles (fade + slide from their side). Respect `prefers-reduced-motion`.
- A soft radial emerald/cyan glow behind the arena header for flair.

## Quality bar
- Fully responsive: on mobile the two sides stack, bubbles still color-coded by debater.
- Semantic HTML, keyboard accessible, visible focus states, alt/aria labels on icon buttons.
- No console errors. Clean, well-commented, section-organized CSS and JS.
- The demo debate in `demo-debate.js` should be genuinely funny (e.g., Pirate vs. Shakespeare on "Is a hotdog a sandwich?") and play through the full animated flow with no key required.
