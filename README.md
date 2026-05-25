# Pomodoro Timer

A focused, minimal Pomodoro timer I built as a frontend assessment. Single HTML file — no dependencies, no build step, just open and use.

**Live demo:** [https://Great-Leadres.github.io/pomodoro](https://willowy-frangipane-821c18.netlify.app/)

---

## How to run

Clone the repo and open the file:

```bash
git clone https://github.com/Great-Leadres/pomodoro.git
cd pomodoro
open index.html
```

Or serve it locally:

```bash
python3 -m http.server 8080
# → http://localhost:8080
```

No installs needed. Works in any modern browser.

---

## Stack & design choices

I went with vanilla HTML, CSS, and JS — single file, zero dependencies. The assessment asks to "open your app in a browser and use it like a real user," so the most honest delivery is something that just works without npm install or a bundler. For a self-contained UI with no data fetching, a framework would've added friction for no gain.

**Decision 1 — Large ring, large type.**
The timer ring takes up ~72% of the card width (clamped to 280px max). A Pomodoro timer gets glanced at during deep work — you look away and look back. I needed the countdown readable from arm's length, so the numerals scale with the viewport using `clamp(3.8rem, 16vw, 6rem)`. On the smallest phones that means ~60px text, which is readable without squinting. The SVG ring gives analog-style progress at a glance — a nearly-complete arc communicates "almost done" faster than reading digits.

**Decision 2 — Two color temperatures, not just labels.**
The whole UI shifts between warm amber (#e8a04a) during focus and cool teal (#4ab8c8) during break — the ring, glow, badge, borders, all of it via one CSS variable swap. I did this because color is pre-attentive: you feel it before you read it. Amber feels like a focused desk lamp; teal feels restful. When the phase switches, you know immediately without reading a word.

---

## Responsive & accessibility

**360px phone:** Ring clamps to 72vw (~259px), countdown scales down via clamp(), card padding tightens, settings grid stays 2-column so both inputs fit side by side. Nothing overflows.

**1440px laptop:** Layout caps at 560px and centers. Ring hits its 280px max, countdown sits at 6rem, generous padding gives it room without sprawling.

**Accessibility I handled:** Full keyboard support — Space to start/pause, R to reset. Every button has an aria-label so screen readers announce "Start timer", "Reset timer", "Skip to next phase" instead of reading symbols. The countdown div has `role="timer"` but `aria-live="off"` — announcing every second aloud would be unusable. The settings region has `role="region"` and `aria-label`. The toggle tracks `aria-expanded` state.

**Accessibility I skipped:** No `prefers-reduced-motion` media query. The ring progress, color transitions, and history slide-in animation would still run for users who have that enabled. With more time I'd wrap animations in `@media (prefers-reduced-motion: no-preference)` and fall back to instant transitions.

---

## AI usage

I used Github_Capilot for parts of the initial scaffold — described the layout and color scheme I wanted and used that as a starting point.

**What I changed:**
The generated SVG ring started the countdown from 3 o'clock (default SVG start) and used a hardcoded circumference based on r=50. I changed the radius to r=46 so the ring has visible breathing room from the SVG edge, recalculated the circumference as `2 × π × 46 ≈ 289.03`, and added `transform: rotate(-90deg)` to start depletion from 12 o'clock — the conventional position for countdown rings.

The AI also gave me a single-beep session end. I rewrote the audio as a three-note ascending major triad (C5 → E5 → G5, staggered 180ms) for focus-complete and a descending version for break-end. The ascending chord feels like an accomplishment; the descending one signals a return without urgency.

For the settings panel open/close, the generated code used display:none toggling. I replaced it with a `grid-template-rows: 0fr → 1fr` CSS transition — smooth slide with no JS height calculation and no max-height hack with an arbitrary large number.

---

## Honest gap

The skip button logs sessions the same way completed ones are logged. If you skip a 25-minute focus block after 3 minutes, the history shows "25:00 focus" — which isn't accurate.

With another day I'd track elapsed time per session and log what was actually worked, e.g. "3:12 focus (partial)". I'd also visually distinguish skipped entries in the history — dimmer text, a different icon — so the pattern is honest rather than partial sessions masquerading as completions.

---

## Features

- Configurable focus and break durations (default 25 min / 5 min)
- Start, pause, resume, reset, and skip
- Countdown ticks in mm:ss with SVG ring progress
- Audible chime on session end (Web Audio API — no audio files)
- Amber → teal full-UI color shift between focus and break
- Daily session history — survives page reload, resets on a new calendar day
- Keyboard shortcuts: Space (start/pause), R (reset)
