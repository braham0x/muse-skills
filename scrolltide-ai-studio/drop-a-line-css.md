# Drop a Line — source: `small-machines.css`

Detail file for `library/drop-a-line.md`. All styling: Tailwind v4 @theme tokens, scoped colours, glass, entrances, panel and grain, newsletter states, giant word, layout breakpoints.
Reproduce the file below verbatim at `src/sections/SmallMachines/small-machines.css` when building the section; the main document holds the integration rules, stack, fonts and load-bearing details.

## File: `src/sections/SmallMachines/small-machines.css`

```css
/* Small Machines — contact footer. Every class, token and keyframe is prefixed machines- so this file
   adds to the host's Tailwind theme and stylesheet without overwriting anything already there. */

@theme inline {
  --color-machines-stage: var(--machines-stage);
  --color-machines-ink: var(--machines-ink);
  --color-machines-mute: var(--machines-mute);
  --color-machines-line: var(--machines-line);
  --color-machines-rubric: var(--machines-rubric);
  --color-machines-ember: var(--machines-ember);
}

@theme {
  --font-machines-display: 'Satoshi', 'Inter', ui-sans-serif, system-ui, sans-serif;
  --font-machines-sans: 'Inter', ui-sans-serif, system-ui, sans-serif;
  --font-machines-fell: 'IM Fell English', Georgia, serif;
  --font-machines-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace;

  --text-machines-tag: 10.5px;
  --text-machines-tag--line-height: 1.2;
  --text-machines-tag--letter-spacing: 0.14em;
}

/* The section's own colours. They are custom properties scoped to the section, mapped to the
   machines-* utilities by the @theme inline block above, so nothing here touches the host page. */
.machines-contact {
  --machines-stage: #edf1f7;
  --machines-ink: #0e1830;
  --machines-mute: #0e183085;
  --machines-line: #0e183022;
  --machines-rubric: #2756d6;
  --machines-ember: #2f6bff;
  color-scheme: light;
  background: var(--machines-stage);
  color: var(--machines-ink);
  font-family: var(--font-machines-sans);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
}

/* Frosted dark glass for the small UI over the panel. */
.machines-glass-chip {
  background: linear-gradient(180deg, rgb(255 255 255 / 0.09), rgb(255 255 255 / 0.04));
  -webkit-backdrop-filter: blur(16px) saturate(1.3);
  backdrop-filter: blur(16px) saturate(1.3);
  border: 1px solid rgb(255 255 255 / 0.1);
  box-shadow:
    inset 0 1px 0 rgb(255 255 255 / 0.08),
    0 16px 36px -24px rgb(0 0 0 / 0.6);
}

/* Entrance: lines slide up out of a mask, supporting pieces rise in. --d staggers them. */
.machines-line-mask {
  display: block;
  overflow: hidden;
  padding: 0 0.12em 0.1em 0;
  margin-bottom: -0.1em;
}
.machines-reveal-line {
  display: block;
  transform: translate3d(0, 108%, 0);
  transition: transform 1.15s cubic-bezier(0.19, 1, 0.22, 1);
  transition-delay: var(--d, 0ms);
}
[data-in] .machines-reveal-line {
  transform: none;
}
.machines-rise,
.machines-rise-panel {
  opacity: 0;
  transform: translate3d(0, 18px, 0);
  transition:
    opacity 0.9s ease,
    transform 1.1s cubic-bezier(0.19, 1, 0.22, 1);
  transition-delay: var(--d, 0ms);
}
[data-in] .machines-rise,
.machines-hello-panel[data-in] .machines-rise-panel {
  opacity: 1;
  transform: none;
}
.machines-accent {
  font-size: 1.07em;
  padding-right: 0.03em;
}

.machines-pulse-dot {
  animation: machines-pulse-dot 2.2s cubic-bezier(0.2, 0.7, 0.3, 1) infinite;
}
@keyframes machines-pulse-dot {
  0% {
    box-shadow: 0 0 0 0 rgb(47 107 255 / 0.5);
  }
  70%,
  100% {
    box-shadow: 0 0 0 7px rgb(47 107 255 / 0);
  }
}
.machines-live-dot {
  animation: machines-live-dot 2.4s ease-in-out infinite;
}
@keyframes machines-live-dot {
  50% {
    opacity: 0.4;
  }
}
.machines-colon-blink {
  animation: machines-colon-blink 2s steps(1, end) infinite;
}
@keyframes machines-colon-blink {
  50% {
    opacity: 0.2;
  }
}

/* Avatars fan out a little on hover. */
.machines-avatar + .machines-avatar {
  margin-left: -9px;
  transition: margin 0.45s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.machines-avatars:hover .machines-avatar + .machines-avatar {
  margin-left: -3px;
}

/* Magnetic CTA: leans toward the pointer, ember fill grows from the entry point, arrow swaps through its corner. */
.machines-mag {
  height: 52px;
  transform: translate3d(var(--tx, 0px), var(--ty, 0px), 0);
  transition:
    transform 0.45s cubic-bezier(0.2, 0.8, 0.2, 1),
    box-shadow 0.4s ease;
}
.machines-mag[data-hover] {
  box-shadow:
    0 22px 40px -18px rgb(47 107 255 / 0.55),
    inset 0 1px 0 rgb(255 255 255 / 0.15);
}
.machines-mag-fill {
  transform: translate(-50%, -50%) scale(0);
  transition: transform 0.6s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.machines-mag[data-hover] .machines-mag-fill {
  transform: translate(-50%, -50%) scale(1);
}
.machines-mag-label {
  transition: transform 0.45s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.machines-mag[data-hover] .machines-mag-label {
  transform: translateX(-2px);
}
.machines-arrow-a,
.machines-arrow-b {
  transition: transform 0.45s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.machines-arrow-b {
  transform: translate(-130%, 130%);
}
.machines-mag[data-hover] .machines-arrow-a {
  transform: translate(130%, -130%);
}
.machines-mag[data-hover] .machines-arrow-b {
  transform: none;
}

/* The dark panel: a CSS stand-in for the silk until (or unless) WebGL paints over it. */
.machines-hello-panel {
  background:
    radial-gradient(45% 50% at 30% 20%, #6e4632 0%, transparent 70%),
    radial-gradient(35% 45% at 88% 18%, #7a3416 0%, transparent 70%),
    radial-gradient(35% 45% at 82% 80%, #4a1f9a 0%, transparent 70%),
    radial-gradient(40% 50% at 6% 92%, #05040f 0%, transparent 72%),
    #120e24;
}
.machines-mist {
  top: -48px;
  left: -48px;
  width: calc(100% + 96px);
  height: calc(100% + 96px);
  filter: blur(14px) saturate(1.08);
}
.machines-hello-panel[data-mist] .machines-mist {
  background: #0b0918;
}
.machines-panel-grain {
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='200' height='200'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.95' numOctaves='2' stitchTiles='stitch'/><feColorMatrix type='saturate' values='0'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>");
  opacity: 0.16;
  mix-blend-mode: overlay;
}

/* Frosted card with a sheen and a rim light that follow the pointer (--mx/--my set by the inspector). */
.machines-glass-card {
  background: linear-gradient(180deg, rgb(255 255 255 / 0.09), rgb(255 255 255 / 0.04));
  -webkit-backdrop-filter: blur(22px) saturate(1.4);
  backdrop-filter: blur(22px) saturate(1.4);
  border: 1px solid rgb(255 255 255 / 0.1);
  box-shadow:
    inset 0 1px 0 rgb(255 255 255 / 0.09),
    0 30px 60px -36px rgb(0 0 0 / 0.65);
}
.machines-glass-card::before,
.machines-glass-card::after {
  content: '';
  position: absolute;
  border-radius: inherit;
  pointer-events: none;
}
.machines-glass-card::before {
  inset: 0;
  background: radial-gradient(360px circle at var(--mx, -500px) var(--my, -500px), rgb(220 215 255 / 0.1), transparent 65%);
}
.machines-glass-card::after {
  inset: -1px;
  padding: 1px;
  background: radial-gradient(240px circle at var(--mx, -500px) var(--my, -500px), rgb(225 220 255 / 0.5), transparent 70%);
  -webkit-mask:
    linear-gradient(#000 0 0) content-box,
    linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
}

.machines-link-u {
  background: linear-gradient(currentColor, currentColor) 0 100% / 0% 1px no-repeat;
  padding-bottom: 1px;
  transition: background-size 0.5s cubic-bezier(0.19, 1, 0.22, 1);
}
.machines-footer-link:hover .machines-link-u {
  background-size: 100% 1px;
}

/* Newsletter: arrow, then spinner, then check; the field gives way to a thank-you. */
.machines-nl-ico {
  transition:
    opacity 0.3s ease,
    transform 0.4s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.machines-nl-spin,
.machines-nl-check {
  opacity: 0;
  transform: scale(0.6);
}
.machines-nl[data-state='busy'] .machines-nl-arrow,
.machines-nl[data-state='done'] .machines-nl-arrow {
  opacity: 0;
  transform: translateX(8px);
}
.machines-nl[data-state='busy'] .machines-nl-spin {
  opacity: 1;
  transform: none;
  animation: machines-nl-spin 0.8s linear infinite;
}
.machines-nl[data-state='done'] .machines-nl-check {
  opacity: 1;
  transform: none;
}
.machines-nl-input {
  transition: opacity 0.25s ease;
}
.machines-nl[data-state='done'] .machines-nl-input {
  opacity: 0;
}
.machines-nl-done {
  opacity: 0;
  transform: translateY(6px);
  transition:
    opacity 0.4s ease 0.1s,
    transform 0.5s cubic-bezier(0.2, 0.8, 0.2, 1) 0.1s;
}
.machines-nl[data-state='done'] .machines-nl-done {
  opacity: 1;
  transform: none;
}
.machines-nl[data-state='error'] {
  border-color: rgb(255 140 110 / 0.55);
  animation: machines-nl-shake 0.42s cubic-bezier(0.36, 0.07, 0.19, 0.97);
}
@keyframes machines-nl-shake {
  20%,
  60% {
    transform: translateX(-5px);
  }
  40%,
  80% {
    transform: translateX(5px);
  }
}
@keyframes machines-nl-spin {
  to {
    transform: rotate(360deg);
  }
}

/* Giant word: glyphs rise one by one; the inspected outline crawls like marching ants. */
.machines-gw-letter {
  transform-box: fill-box;
  transform-origin: 50% 100%;
  transform: translate3d(0, 38%, 0);
  opacity: 0;
  transition:
    transform 1.25s cubic-bezier(0.19, 1, 0.22, 1),
    opacity 0.9s ease;
  transition-delay: var(--d, 0ms);
}
.machines-gw[data-in] .machines-gw-letter {
  transform: none;
  opacity: 1;
}
.machines-gw-ants {
  animation: machines-gw-ants 1.2s linear infinite;
}
@keyframes machines-gw-ants {
  to {
    stroke-dashoffset: calc(var(--dash) * -1);
  }
}
.machines-inspect-chip {
  transition: opacity 0.25s ease;
  will-change: transform;
}

@media (prefers-reduced-motion: reduce) {
  .machines-reveal-line,
  .machines-rise,
  .machines-rise-panel,
  .machines-gw-letter {
    transition: none !important;
    transform: none !important;
    opacity: 1 !important;
  }
  .machines-gw-ants,
  .machines-pulse-dot,
  .machines-live-dot,
  .machines-colon-blink {
    animation: none;
  }
}

/* Postcard: the stamp lifts on hover; subscribing re-stamps the postmark. */
.machines-postcard .machines-stamp {
  filter: drop-shadow(0 4px 6px rgb(0 0 0 / 0.35));
  transform: rotate(4deg);
  transition: transform 0.5s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.machines-postcard:hover .machines-stamp {
  transform: rotate(-2deg) translateY(-2px) scale(1.04);
}
.machines-postcard .machines-postmark {
  transform: rotate(-12deg);
}
.machines-postcard[data-state='done'] .machines-postmark {
  animation: machines-postmark-thump 0.55s cubic-bezier(0.2, 0.9, 0.3, 1.2);
  color: rgb(232 228 255 / 0.8);
}
@keyframes machines-postmark-thump {
  0% {
    transform: rotate(-12deg) scale(1.5);
    opacity: 0;
  }
  60% {
    opacity: 1;
  }
  100% {
    transform: rotate(-12deg) scale(1);
  }
}

/* ------------------------------------------------------------------ layout
   Default (portrait / narrow windows): the light column stacks over the panel at natural height.
   Landscape from 820px: exactly one viewport. Every size reads off both vw and vh so the column fits
   any window, and the giant word scales itself (SVG "meet") into whatever the panel has left. */
.machines-contact {
  --g: clamp(8px, 1vw, 18px);
  display: flex;
  flex-direction: column;
  gap: var(--g);
  padding: var(--g);
  min-height: 100svh;
}
.machines-contact-left {
  display: flex;
  flex-direction: column;
  gap: clamp(36px, 7vh, 64px);
  min-width: 0;
  padding: clamp(44px, 9vh, 96px) clamp(12px, 4vw, 40px) clamp(4px, 1.5vh, 16px);
}
.machines-c-headline {
  margin-top: clamp(16px, 3vh, 30px);
  font-size: clamp(34px, 7.4vw, 64px);
  line-height: 0.98;
  letter-spacing: -0.045em;
}
.machines-c-lede {
  max-width: 40ch;
  font-size: clamp(14.5px, 3.6vw, 16.5px);
  line-height: 1.5;
  letter-spacing: -0.006em;
}
.machines-c-space {
  margin-top: clamp(14px, 2.4vh, 26px);
}
.machines-c-index {
  margin-top: clamp(16px, 2.6vh, 28px);
}
.machines-c-index .machines-index-link {
  font-size: clamp(13px, 3.4vw, 14.5px);
}
.machines-c-index li + li {
  margin-top: 8px;
}
.machines-c-copy {
  margin-top: clamp(16px, 2.6vh, 28px);
}
.machines-contact-panel {
  height: clamp(480px, 78svh, 860px);
}
.machines-panel-top {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  justify-content: space-between;
  gap: 18px 24px;
  padding: clamp(14px, 1.6vw, 26px);
}
.machines-postcard-slot {
  width: min(100%, 400px);
}
.machines-word-region {
  flex: 1 1 0%;
  min-height: 120px;
  margin: clamp(4px, 1vh, 12px) clamp(14px, 1.6vw, 26px) 0;
}
.machines-panel-bottom {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 8px 20px;
  padding: clamp(10px, 1.6vh, 18px) clamp(14px, 1.6vw, 26px);
  font-size: 12px;
}

@media (min-width: 820px) and (min-aspect-ratio: 23/20) {
  .machines-contact {
    display: grid;
    grid-template-columns: clamp(320px, 34vw, 600px) minmax(0, 1fr);
    height: 100svh;
    min-height: 500px;
  }
  .machines-contact-left {
    justify-content: space-between;
    gap: 0;
    min-height: 0;
    overflow: hidden;
    padding: clamp(14px, 3.4vh, 44px) clamp(14px, 2vw, 40px);
  }
  .machines-c-headline {
    margin-top: clamp(10px, 2.6vh, 30px);
    font-size: clamp(26px, min(3.4vw, 6.4vh), 68px);
  }
  .machines-c-lede {
    font-size: clamp(12.5px, min(1.02vw, 1.9vh), 16.5px);
  }
  .machines-c-space {
    margin-top: clamp(8px, 2.3vh, 26px);
  }
  .machines-c-cta .machines-mag {
    height: clamp(40px, 5.6vh, 52px);
  }
  .machines-c-index {
    margin-top: clamp(10px, 2.2vh, 26px);
  }
  .machines-c-index .machines-index-link {
    font-size: clamp(12px, min(0.95vw, 1.75vh), 14.5px);
  }
  .machines-c-index li + li {
    margin-top: clamp(2px, 0.8vh, 9px);
  }
  .machines-c-copy {
    margin-top: clamp(8px, 2.2vh, 24px);
  }
  .machines-contact-panel {
    height: auto;
    min-height: 0;
  }
  .machines-postcard-slot {
    width: clamp(270px, 26vw, 400px);
  }
  .machines-word-region {
    min-height: 0;
  }
}
/* Short landscape windows: shed the supporting copy before anything gets cramped. */
@media (min-width: 820px) and (min-aspect-ratio: 23/20) and (max-height: 620px) {
  .machines-c-lede,
  .machines-postcard-note {
    display: none;
  }
}
@media (min-width: 820px) and (min-aspect-ratio: 23/20) and (max-height: 540px) {
  .machines-c-avatars,
  .machines-c-brand-tagline,
  .machines-c-copy {
    display: none;
  }
}
```
