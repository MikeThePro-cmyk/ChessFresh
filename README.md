/* Fresh Chess — Inspired by gisfresh.me visual theme & motion system */
:root {
  --night: #0e211b;
  --topbar: #10251f;
  --forest: #14302a;
  --deep: #132c27;
  --brand: #203e32;
  --moss: #486e57;
  --paper: #eef2ea;
  --paper-2: #e4eadf;
  --card: #fcfdf9;
  --rule: #d3dbcf;
  --lime: #e4eeb2;
  --bx-lime: #dcef9f;
  --peach: #f6bb83;
  --bx-gold: #f3c77a;
  --cream: #f6efd8;
  --sage: #9bb39b;
  --ink: #172b23;
  --muted: #475a51;
  --on-dark: #f3f6ea;
  --on-dark-2: #c3d3c6;
  --radius: 1.1rem;
  --sheet: clamp(20px, 2.4vw, 32px);
  --ease-out: cubic-bezier(0.22, 1, 0.36, 1);
  --ease-spring: cubic-bezier(0.3, 1.5, 0.5, 1);
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
  background: var(--night);
}

body.fresh-home {
  margin: 0;
  color: var(--ink);
  background: var(--night);
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
  overflow-x: hidden;
}

a {
  color: inherit;
  text-decoration: none;
}

button {
  font: inherit;
  color: inherit;
  cursor: pointer;
}

.tabular {
  font-variant-numeric: tabular-nums;
}

.serif {
  font-family: Georgia, "Times New Roman", serif;
}

.container {
  width: min(1220px, calc(100% - clamp(28px, 5vw, 64px)));
  margin-inline: auto;
}

/* =========================================================
   Sticky Header (.site-header)
   ========================================================= */
.site-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 40;
  height: 64px;
  display: flex;
  align-items: center;
  background: var(--topbar);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  transition: background-color 0.35s ease, border-color 0.35s ease, backdrop-filter 0.35s ease;
}

.site-header.is-top {
  background: rgba(16, 37, 31, 0);
  border-bottom-color: transparent;
}

.topbar-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 0.65rem;
  color: var(--on-dark);
  font-weight: 800;
  font-size: 1.1rem;
  letter-spacing: -0.02em;
}

.brand-mark {
  width: 32px;
  height: 32px;
  border-radius: 0.6rem;
  background: linear-gradient(145deg, #274a3c, #14302a);
  border: 1px solid rgba(228, 238, 178, 0.3);
  display: grid;
  place-items: center;
  box-shadow: 3px 3px 0 rgba(10, 24, 19, 0.55);
  transition: transform 0.3s var(--ease-spring);
}

.brand:hover .brand-mark {
  transform: rotate(-6deg) scale(1.06);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: clamp(0.9rem, 2.2vw, 1.8rem);
  color: var(--on-dark-2);
  font-size: 0.92rem;
  font-weight: 600;
}

.nav-links a {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.35rem 0;
  transition: color 0.2s ease;
}

.nav-links a:hover {
  color: var(--on-dark);
}

.nav-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--peach);
  box-shadow: 0 0 8px rgba(246, 187, 131, 0.65);
}

.gisp-pill {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.36rem 0.8rem;
  border-radius: 999px;
  background: #effcf7;
  border: 1px solid #a2ddc8;
  color: #133d34;
  font-size: 0.84rem;
  font-weight: 750;
  box-shadow: 0 6px 18px -10px rgba(0, 0, 0, 0.55);
  transition: transform 0.25s var(--ease-spring), box-shadow 0.25s ease;
}

.gisp-pill:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 22px -10px rgba(0, 0, 0, 0.65);
}

.gisp-star {
  color: #087458;
  font-size: 0.95rem;
}

/* =========================================================
   Hero Section (.hero)
   ========================================================= */
.hero {
  position: relative;
  min-height: min(100svh, 980px);
  padding: 104px 0 112px;
  background:
    radial-gradient(60rem 36rem at 76% 32%, rgba(72, 110, 87, 0.32), transparent 68%),
    radial-gradient(48rem 30rem at 14% 20%, rgba(228, 238, 178, 0.08), transparent 65%),
    linear-gradient(160deg, var(--forest) 0%, var(--deep) 48%, var(--night) 100%);
  color: var(--on-dark);
  display: flex;
  align-items: center;
  overflow: hidden;
}

.hero::before {
  content: "";
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(to right, rgba(255, 255, 255, 0.035) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(255, 255, 255, 0.035) 1px, transparent 1px);
  background-size: 32px 32px;
  mask-image: radial-gradient(ellipse 80% 70% at 55% 45%, #000 30%, transparent 100%);
  pointer-events: none;
  z-index: 1;
}

#hero-sky {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  display: block;
  z-index: 0;
  pointer-events: none;
}

.hero-grid {
  position: relative;
  z-index: 3;
  display: grid;
  grid-template-columns: 1.08fr 0.92fr;
  gap: clamp(2rem, 5vw, 4.5rem);
  align-items: center;
}

.hero-kicker {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.35rem 0.85rem;
  border-radius: 999px;
  border: 1px solid rgba(228, 238, 178, 0.26);
  background: rgba(16, 37, 31, 0.55);
  color: var(--lime);
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  margin-bottom: 1.15rem;
  animation: fh-rise 0.7s var(--ease-out) both;
}

.hero h1 {
  margin: 0 0 1.25rem;
  font-family: inherit;
  font-size: clamp(2.85rem, 6.2vw, 5.4rem);
  font-weight: 900;
  line-height: 0.95;
  letter-spacing: -0.055em;
  color: #fbfcf4;
  perspective: 700px;
}

.hero h1 .line {
  display: block;
}

.hero h1 .fh-ch {
  display: inline-block;
  text-shadow:
    1px 1px 0 #dfe7d4,
    2px 2px 0 #c1ceb2,
    3px 3px 0 #a3b695,
    4px 4px 0 #869f7d,
    5px 5px 0 #6b8a69,
    0 14px 26px rgba(11, 28, 22, 0.45);
  animation: fh-letter 0.8s var(--ease-out) both;
  animation-delay: calc(0.1s + var(--i, 0) * 28ms);
}

.hero h1 em {
  position: relative;
  display: inline-block;
  font-style: italic;
  font-family: Georgia, "Times New Roman", serif;
  color: var(--bx-lime);
  padding-right: 0.08em;
}

.hero h1 em .fh-ch {
  text-shadow:
    1px 1px 0 #d3dea0,
    2px 2px 0 #b7c785,
    3px 3px 0 #9bb06d,
    4px 4px 0 #80975c,
    5px 5px 0 #677f4d,
    0 14px 26px rgba(11, 28, 22, 0.5);
}

.hero-swoosh {
  position: absolute;
  left: -2%;
  right: -2%;
  bottom: -0.18em;
  width: 104%;
  height: 0.34em;
  overflow: visible;
  pointer-events: none;
}

.hero-swoosh path {
  fill: none;
  stroke: var(--peach);
  stroke-width: 7;
  stroke-linecap: round;
  stroke-dasharray: 420;
  stroke-dashoffset: 420;
  animation: fh-stroke 0.9s var(--ease-out) 0.85s forwards;
}

.hero-lede {
  margin: 0 0 1.65rem;
  max-width: 48ch;
  color: var(--on-dark-2);
  font-size: clamp(1rem, 1.3vw, 1.14rem);
  line-height: 1.58;
  animation: fh-rise 0.75s var(--ease-out) 0.35s both;
}

.finder {
  margin-bottom: 1.25rem;
  max-width: 520px;
  animation: fh-rise 0.8s var(--ease-out) 0.48s both;
}

.finder-field {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  padding: 0.42rem 0.45rem 0.42rem 1.1rem;
  border-radius: 1rem;
  background: #fbfcf6;
  color: var(--ink);
  box-shadow:
    0 0 0 1px rgba(255, 255, 255, 0.15),
    0 0 0 6px rgba(228, 238, 178, 0.06),
    0 24px 48px -22px rgba(0, 0, 0, 0.8);
  transition: box-shadow 0.28s ease;
}

.finder-field:focus-within {
  box-shadow:
    0 0 0 3px var(--lime),
    0 0 0 9px rgba(228, 238, 178, 0.15),
    0 24px 48px -22px rgba(0, 0, 0, 0.85);
}

.finder-field input {
  flex: 1;
  border: 0;
  background: transparent;
  outline: none;
  font: inherit;
  font-size: 0.97rem;
  color: var(--ink);
  min-width: 0;
}

.finder-field input::placeholder {
  color: #6b7d74;
}

.finder-go {
  border: 0;
  border-radius: 0.75rem;
  padding: 0.65rem 1.05rem;
  background: var(--brand);
  color: var(--on-dark);
  font-weight: 700;
  font-size: 0.9rem;
  transition: background-color 0.2s ease, transform 0.2s var(--ease-spring);
}

.finder-go:hover {
  background: #2b5243;
  transform: translateY(-1px);
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.85rem;
  animation: fh-rise 0.85s var(--ease-out) 0.62s both;
}

.btn-lime {
  display: inline-flex;
  align-items: center;
  gap: 0.55rem;
  padding: 0.78rem 1.25rem;
  border: 0;
  border-radius: 0.9rem;
  background: var(--lime);
  color: #0d1f19;
  font-weight: 800;
  font-size: 0.94rem;
  box-shadow: 0 12px 26px -12px rgba(228, 238, 178, 0.55);
  transition: transform 0.25s var(--ease-spring), background-color 0.2s ease;
}

.btn-lime:hover {
  background: #edf5c5;
  transform: translateY(-2px);
}

.btn-ghost-dark {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.1rem;
  border-radius: 0.9rem;
  border: 1px solid rgba(255, 255, 255, 0.18);
  background: rgba(255, 255, 255, 0.05);
  color: var(--on-dark);
  font-weight: 650;
  font-size: 0.92rem;
  transition: background-color 0.2s ease, border-color 0.2s ease, transform 0.2s ease;
}

.btn-ghost-dark:hover {
  background: rgba(255, 255, 255, 0.11);
  border-color: rgba(228, 238, 178, 0.4);
  transform: translateY(-2px);
}

/* Hero Right: Art Tile + 3D Orbit Chips */
.hero-art {
  position: relative;
  height: clamp(320px, 42vw, 440px);
  display: grid;
  place-items: center;
  user-select: none;
}

.orbit-stage {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.orbit-chip {
  position: absolute;
  top: 50%;
  left: 50%;
  padding: 0.34rem 0.68rem;
  border-radius: 999px;
  border: 1px solid rgba(228, 238, 178, 0.26);
  background: rgba(16, 37, 31, 0.82);
  backdrop-filter: blur(6px);
  color: var(--cream);
  font-family: Georgia, "Times New Roman", serif;
  font-size: 0.88rem;
  font-weight: 700;
  white-space: nowrap;
  box-shadow: 0 8px 20px -10px rgba(0, 0, 0, 0.7);
  will-change: transform, opacity;
}

.orbit-chip.is-gold {
  border-color: rgba(246, 187, 131, 0.42);
  color: var(--peach);
}

.art-tile {
  position: relative;
  z-index: 2;
  width: clamp(148px, 16vw, 186px);
  aspect-ratio: 1;
  border-radius: 2.1rem;
  background: linear-gradient(145deg, #274a3c 0%, #17342b 58%, #10251f 100%);
  border: 1.5px solid rgba(228, 238, 178, 0.35);
  display: grid;
  place-items: center;
  transform: rotate(-7deg);
  box-shadow:
    12px 13px 0 rgba(12, 30, 24, 0.4),
    20px 24px 42px rgba(12, 30, 24, 0.5);
  transition: transform 0.35s var(--ease-spring);
  animation: fh-pop 0.7s var(--ease-spring) 0.45s both;
}

.hero-art:hover .art-tile {
  transform: rotate(-3deg) scale(1.04);
}

.art-tile-inner {
  width: 68%;
  height: 68%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: 1fr 1fr;
  border-radius: 0.9rem;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.14);
  position: relative;
}

.art-sq-light {
  background: rgba(238, 242, 234, 0.16);
}

.art-sq-dark {
  background: rgba(14, 33, 27, 0.55);
}

.art-knight-overlay {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
}

.art-index {
  position: absolute;
  bottom: 12%;
  right: 8%;
  z-index: 5;
  padding: 0.55rem 0.95rem;
  border-radius: 0.95rem;
  background: rgba(16, 37, 31, 0.92);
  border: 1px solid rgba(228, 238, 178, 0.3);
  color: var(--on-dark);
  font-size: 0.82rem;
  font-weight: 650;
  box-shadow: 0 14px 30px -12px rgba(0, 0, 0, 0.7);
  animation: fh-pop 0.6s var(--ease-spring) 0.95s both;
}

.art-index b {
  color: var(--lime);
  font-size: 1.05rem;
  margin-right: 0.25rem;
}

/* Crossed Slanted Ticker Ribbons */
.hero-ticker {
  position: absolute;
  left: -4%;
  right: -4%;
  bottom: 34px;
  z-index: 2;
  pointer-events: none;
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.ticker-band {
  overflow: hidden;
  white-space: nowrap;
  padding: 0.36rem 0;
  font-size: 0.76rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  border-block: 1px solid rgba(255, 255, 255, 0.08);
}

.ticker-band.band-a {
  background: rgba(20, 48, 42, 0.78);
  color: var(--lime);
  transform: rotate(-1.6deg);
}

.ticker-band.band-b {
  background: rgba(14, 33, 27, 0.85);
  color: var(--peach);
  transform: rotate(1.1deg);
}

.ticker-track {
  display: inline-block;
  animation: fh-marquee 34s linear infinite;
}

.band-b .ticker-track {
  animation-direction: reverse;
  animation-duration: 40s;
}

/* =========================================================
   Paper Sheet: Directory & Curriculum (.directory)
   ========================================================= */
.paper-sheet {
  position: relative;
  z-index: 5;
  margin-top: calc(-1 * var(--sheet));
  background:
    radial-gradient(50rem 22rem at 85% 0%, #dfe8d6, transparent 70%),
    var(--paper);
  border-radius: var(--sheet);
  padding: clamp(2.8rem, 5vw, 4.5rem) 0 clamp(3rem, 5vw, 4.5rem);
  box-shadow: 0 -24px 60px -24px rgba(0, 0, 0, 0.55);
}

.dir-head {
  position: relative;
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  justify-content: space-between;
  gap: 1.5rem;
  margin-bottom: 1.75rem;
}

.dir-title-wrap {
  position: relative;
}

.dir-ghost {
  position: absolute;
  top: -0.35em;
  left: -0.05em;
  font-size: clamp(6rem, 13vw, 10.5rem);
  font-weight: 900;
  line-height: 0.8;
  color: transparent;
  -webkit-text-stroke: 1.5px rgba(72, 110, 87, 0.16);
  pointer-events: none;
  user-select: none;
}

.dir-eyebrow {
  position: relative;
  display: inline-block;
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--moss);
  margin-bottom: 0.35rem;
}

.directory h2 {
  position: relative;
  margin: 0;
  font-family: inherit;
  font-size: clamp(2.1rem, 4.3vw, 3.4rem);
  font-weight: 900;
  line-height: 1.02;
  letter-spacing: -0.05em;
  color: var(--ink);
}

.dir-controls {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.75rem;
}

.dir-search {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 0.9rem;
  border-radius: 999px;
  border: 1px solid var(--rule);
  background: var(--card);
  min-width: 240px;
}

.dir-search input {
  border: 0;
  outline: none;
  background: transparent;
  font: inherit;
  font-size: 0.9rem;
  color: var(--ink);
  width: 100%;
}

.dir-search:focus-within {
  border-color: var(--brand);
  box-shadow: 0 0 0 3px rgba(32, 62, 50, 0.12);
}

.filter-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 0.55rem;
  margin-bottom: 1.85rem;
}

.filter-pill {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.5rem 0.95rem;
  border-radius: 999px;
  border: 1px solid var(--rule);
  background: var(--card);
  color: var(--muted);
  font-size: 0.86rem;
  font-weight: 700;
  transition: background-color 0.2s ease, color 0.2s ease, border-color 0.2s ease, transform 0.2s var(--ease-spring);
}

.filter-pill:hover {
  transform: translateY(-2px);
  border-color: #aebda9;
  color: var(--ink);
}

.filter-pill.is-active {
  background: var(--brand);
  border-color: var(--brand);
  color: var(--on-dark);
}

.filter-pill .count {
  padding: 0.08rem 0.42rem;
  border-radius: 999px;
  background: rgba(23, 43, 35, 0.08);
  font-size: 0.75rem;
}

.filter-pill.is-active .count {
  background: rgba(228, 238, 178, 0.2);
  color: var(--lime);
}

/* Lesson Card Grid */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.25rem;
}

.card {
  --tint: #d9ead0;
  --accent: #5d7d45;
  --gx: 50%;
  --gy: 50%;
  position: relative;
  display: flex;
  flex-direction: column;
  padding: 1.35rem;
  border-radius: var(--radius);
  border: 1px solid var(--rule);
  border-top: 4px solid var(--accent);
  background: var(--card);
  box-shadow:
    0 1px 0 #ffffff inset,
    0 6px 16px -14px rgba(32, 62, 50, 0.25);
  overflow: hidden;
  opacity: 0;
  transform: translateY(22px);
  transition:
    opacity 0.65s ease var(--wait, 0ms),
    transform 0.75s var(--ease-out) var(--wait, 0ms),
    box-shadow 0.28s ease,
    border-color 0.25s ease;
  cursor: pointer;
}

.card.in {
  opacity: 1;
  transform: translateY(0);
}

.card::after {
  content: "";
  position: absolute;
  inset: 0;
  background: radial-gradient(24rem circle at var(--gx) var(--gy), var(--tint), transparent 65%);
  opacity: 0;
  transition: opacity 0.3s ease;
  pointer-events: none;
  z-index: 0;
}

.card.is-lit::after {
  opacity: 0.45;
}

.card:hover {
  transform: translateY(-3px);
  border-color: #a9b8a6;
  border-top-color: var(--accent);
  box-shadow: 0 18px 36px -20px rgba(32, 62, 50, 0.45);
}

.card.is-selected {
  box-shadow:
    0 0 0 2px var(--brand),
    0 18px 36px -20px rgba(32, 62, 50, 0.48);
}

.card > * {
  position: relative;
  z-index: 1;
}

.card[data-cat="openings"] {
  --tint: #d9ead0;
  --accent: #5d7d45;
}
.card[data-cat="gambits"] {
  --tint: #f8e1c9;
  --accent: #a8683a;
}
.card[data-cat="tactics"] {
  --tint: #e3e1f6;
  --accent: #6c5e98;
}
.card[data-cat="exercises"] {
  --tint: #d8e8f1;
  --accent: #3e6f8a;
}

.card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  margin-bottom: 1rem;
}

.symbol {
  width: 44px;
  height: 44px;
  border-radius: 0.75rem;
  background: var(--tint);
  color: var(--accent);
  display: grid;
  place-items: center;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 1.35rem;
  font-weight: 800;
  transition: transform 0.3s var(--ease-spring);
}

.card:hover .symbol {
  transform: rotate(-6deg) scale(1.06);
}

.code-pill {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.22rem 0.65rem;
  border-radius: 999px;
  border: 1px solid var(--rule);
  background: #f5f8f2;
  color: var(--muted);
  font-size: 0.76rem;
  font-weight: 700;
}

.code-pill.is-done {
  background: #e2f3e8;
  border-color: #93c9a7;
  color: #165e38;
}

.card h3 {
  margin: 0 0 0.45rem;
  font-size: 1.2rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  color: var(--ink);
}

.card p {
  margin: 0 0 1.05rem;
  color: var(--muted);
  font-size: 0.94rem;
  line-height: 1.5;
  flex: 1;
}

.card-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin-bottom: 1.15rem;
}

.tag {
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  background: var(--paper-2);
  color: var(--muted);
  font-size: 0.76rem;
  font-weight: 650;
}

.card-link {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 0.85rem;
  border-top: 1px solid var(--rule);
  font-weight: 750;
  font-size: 0.9rem;
  color: var(--ink);
}

.card-arrow {
  width: 30px;
  height: 30px;
  border-radius: 999px;
  border: 1px solid var(--rule);
  display: grid;
  place-items: center;
  transition: background-color 0.2s ease, color 0.2s ease, transform 0.25s var(--ease-spring);
}

.card:hover .card-arrow {
  background: var(--brand);
  border-color: var(--brand);
  color: var(--on-dark);
  transform: translateX(2px);
}

/* =========================================================
   Interactive Chess Studio (.beyond-card on paper)
   ========================================================= */
.beyond {
  margin-top: clamp(2.8rem, 5vw, 4.2rem);
}

.beyond-card {
  position: relative;
  border-radius: 1.75rem;
  padding: clamp(1.4rem, 3.2vw, 2.5rem);
  background: linear-gradient(155deg, #18382c 0%, #112a21 52%, #0c1f18 100%);
  color: var(--on-dark);
  border: 1px solid rgba(228, 238, 178, 0.16);
  box-shadow:
    0 40px 80px -44px rgba(11, 28, 22, 0.8),
    inset 0 1px 0 rgba(255, 255, 255, 0.08);
  overflow: hidden;
}

.beyond-card::before {
  content: "";
  position: absolute;
  inset: -25%;
  background:
    radial-gradient(36rem 24rem at 18% 20%, rgba(220, 239, 159, 0.12), transparent 65%),
    radial-gradient(32rem 24rem at 88% 80%, rgba(243, 199, 122, 0.1), transparent 65%);
  animation: bx-drift 14s ease-in-out infinite alternate;
  pointer-events: none;
}

.beyond-grid {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: 0.96fr 1.04fr;
  gap: clamp(1.5rem, 3.5vw, 2.75rem);
  align-items: start;
}

.studio-kicker {
  display: inline-flex;
  align-items: center;
  gap: 0.55rem;
  padding: 0.34rem 0.85rem;
  border-radius: 999px;
  border: 1px solid rgba(220, 239, 159, 0.28);
  background: rgba(13, 31, 25, 0.55);
  color: var(--bx-lime);
  font-size: 0.76rem;
  font-weight: 750;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  margin-bottom: 0.95rem;
}

.live-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--bx-gold);
  animation: bb-live 1.6s ease-in-out infinite;
}

.beyond h2 {
  margin: 0 0 0.7rem;
  font-family: inherit;
  font-size: clamp(2rem, 3.9vw, 3.1rem);
  font-weight: 900;
  line-height: 1.02;
  letter-spacing: -0.045em;
  background: linear-gradient(125deg, #fbfcf4 15%, var(--bx-lime) 62%, var(--bx-gold) 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.studio-desc {
  margin: 0 0 1.2rem;
  color: #c9d8cf;
  font-size: 0.98rem;
  line-height: 1.55;
}

/* Coach Feedback Banner */
.coach-box {
  padding: 1rem 1.1rem;
  border-radius: 1rem;
  background: rgba(11, 28, 22, 0.7);
  border: 1px solid rgba(255, 255, 255, 0.1);
  margin-bottom: 1.15rem;
  transition: border-color 0.25s ease, background-color 0.25s ease;
}

.coach-box.is-good {
  border-color: rgba(220, 239, 159, 0.5);
  background: rgba(26, 58, 44, 0.75);
}

.coach-box.is-warn {
  border-color: rgba(246, 187, 131, 0.65);
  background: rgba(58, 38, 24, 0.55);
}

.coach-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  margin-bottom: 0.45rem;
}

.coach-badge {
  font-size: 0.76rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--bx-gold);
}

.coach-step {
  font-size: 0.8rem;
  color: var(--on-dark-2);
  font-weight: 700;
}

.coach-text {
  margin: 0;
  font-size: 0.96rem;
  color: #f3f6ea;
  line-height: 1.48;
}

.coach-sub {
  margin: 0.45rem 0 0;
  font-size: 0.85rem;
  color: #a9bdb2;
}

/* Progress Bar inside Studio */
.studio-progress {
  height: 7px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.1);
  overflow: hidden;
  margin-bottom: 1.15rem;
}

.studio-progress-bar {
  height: 100%;
  width: 0%;
  border-radius: 999px;
  background: linear-gradient(90deg, var(--bx-lime), var(--bx-gold));
  transition: width 0.4s var(--ease-out);
}

/* Move History Strip */
.moves-panel {
  padding: 0.85rem 1rem;
  border-radius: 1rem;
  background: rgba(10, 26, 20, 0.65);
  border: 1px solid rgba(255, 255, 255, 0.08);
  margin-bottom: 1.15rem;
}

.moves-label {
  font-size: 0.74rem;
  font-weight: 750;
  letter-spacing: 0.09em;
  text-transform: uppercase;
  color: #a9bdb2;
  margin-bottom: 0.5rem;
}

.moves-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
  min-height: 28px;
}

.move-chip {
  padding: 0.18rem 0.52rem;
  border-radius: 0.5rem;
  background: rgba(255, 255, 255, 0.06);
  color: var(--on-dark-2);
  font-size: 0.82rem;
  font-weight: 650;
}

.move-chip.is-current {
  background: rgba(220, 239, 159, 0.2);
  color: var(--bx-lime);
  border: 1px solid rgba(220, 239, 159, 0.35);
}

/* Controls Row */
.studio-controls {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  margin-bottom: 1rem;
}

.ctrl-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.58rem 0.9rem;
  border-radius: 0.85rem;
  border: 1px solid rgba(255, 255, 255, 0.14);
  background: rgba(255, 255, 255, 0.06);
  color: var(--on-dark);
  font-size: 0.85rem;
  font-weight: 700;
  transition: transform 0.2s var(--ease-spring), background-color 0.2s ease, border-color 0.2s ease;
}

.ctrl-btn:hover {
  transform: translateY(-2px);
  background: rgba(255, 255, 255, 0.12);
  border-color: rgba(228, 238, 178, 0.35);
}

.ctrl-btn.is-primary {
  background: var(--bx-lime);
  border-color: var(--bx-lime);
  color: #0d1f19;
}

.ctrl-btn.is-primary:hover {
  background: #eaf6bf;
}

.ctrl-btn.is-active {
  background: rgba(243, 199, 122, 0.18);
  border-color: rgba(243, 199, 122, 0.55);
  color: var(--bx-gold);
}

/* Right Column: Chessboard Frame (.beyond-board) */
.beyond-board {
  position: relative;
  border-radius: 1.25rem;
  padding: 1rem;
  background:
    linear-gradient(to right, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(170deg, rgba(15, 42, 32, 0.94), rgba(10, 29, 22, 0.96));
  background-size: 32px 32px, 32px 32px, 100% 100%;
  border: 1px solid rgba(220, 239, 159, 0.18);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.06);
}

.board-topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  margin-bottom: 0.8rem;
  font-size: 0.84rem;
  color: var(--on-dark-2);
}

.board-turn {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  font-weight: 700;
  color: var(--on-dark);
}

.turn-swatch {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  border: 1.5px solid rgba(255, 255, 255, 0.4);
}

.turn-swatch.w {
  background: #fbfcf4;
}

.turn-swatch.b {
  background: #172b23;
}

.board-shell {
  position: relative;
  flex: 1;
  width: 100%;
  max-width: 500px;
  aspect-ratio: 1;
  border-radius: 0.85rem;
  overflow: hidden;
  border: 2px solid rgba(228, 238, 178, 0.25);
  box-shadow: 0 22px 44px -18px rgba(0, 0, 0, 0.85);
  touch-action: none;
  user-select: none;
}

.eval-board-row {
  display: flex;
  align-items: stretch;
  justify-content: center;
  gap: 0.7rem;
}

.eval-bar-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 34px;
  flex-shrink: 0;
}

.eval-bar {
  position: relative;
  width: 100%;
  flex: 1;
  border-radius: 0.55rem;
  overflow: hidden;
  background: linear-gradient(180deg, #0b1914 0%, #162e25 100%);
  border: 1.5px solid rgba(228, 238, 178, 0.25);
  box-shadow: 0 12px 26px -14px rgba(0, 0, 0, 0.85);
}

.eval-fill {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 50%;
  background: linear-gradient(180deg, #fbfcf4 0%, #e4eeb2 100%);
  transition: height 0.52s var(--ease-out);
}

.eval-bar.is-flipped .eval-fill {
  top: 0;
  bottom: auto;
}

.eval-midline {
  position: absolute;
  left: 0;
  right: 0;
  top: 50%;
  height: 1.5px;
  background: rgba(246, 187, 131, 0.55);
  pointer-events: none;
  z-index: 2;
}

.eval-label-top,
.eval-label-bottom {
  position: absolute;
  left: 0;
  right: 0;
  text-align: center;
  font-size: 0.65rem;
  font-weight: 850;
  letter-spacing: -0.02em;
  line-height: 1;
  padding: 5px 2px;
  pointer-events: none;
  z-index: 3;
}

.eval-label-top {
  top: 2px;
  color: #f3f6ea;
}

.eval-label-bottom {
  bottom: 2px;
  color: #12261e;
}

.eval-bar.is-flipped .eval-label-top {
  color: #12261e;
}

.eval-bar.is-flipped .eval-label-bottom {
  color: #f3f6ea;
}

.eval-pill {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  background: rgba(11, 25, 20, 0.72);
  border: 1px solid rgba(228, 238, 178, 0.24);
  color: var(--bx-lime);
  font-size: 0.76rem;
  font-weight: 750;
}

.chess-grid {
  position: absolute;
  inset: 0;
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  grid-template-rows: repeat(8, 1fr);
}

.sq {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.2s ease;
}

.sq.light {
  background: #e6ecdf;
}

.sq.dark {
  background: #476e57;
}

.sq.is-last-from {
  box-shadow: inset 0 0 0 999px rgba(228, 238, 178, 0.36);
}

.sq.is-last-to {
  box-shadow: inset 0 0 0 999px rgba(228, 238, 178, 0.48);
}

.sq.is-selected {
  box-shadow: inset 0 0 0 4px rgba(246, 187, 131, 0.9);
}

.sq.is-hint-dest::before {
  content: "";
  position: absolute;
  inset: 12%;
  border-radius: 50%;
  border: 3px dashed rgba(246, 187, 131, 0.95);
  animation: sq-pulse 1.5s ease-in-out infinite;
  pointer-events: none;
  z-index: 2;
}

.sq.is-drop-hover {
  box-shadow: inset 0 0 0 4px #f6bb83, inset 0 0 0 999px rgba(246, 187, 131, 0.25);
}

.sq.is-check {
  background: radial-gradient(circle, rgba(240, 88, 70, 0.92) 0%, rgba(200, 48, 42, 0.72) 60%, transparent 100%), #476e57;
}

.sq-coord {
  position: absolute;
  font-size: 0.65rem;
  font-weight: 800;
  line-height: 1;
  pointer-events: none;
  opacity: 0.72;
}

.sq.light .sq-coord {
  color: #345441;
}

.sq.dark .sq-coord {
  color: #eef2ea;
}

.sq-coord.file {
  right: 4px;
  bottom: 3px;
}

.sq-coord.rank {
  left: 4px;
  top: 3px;
}

.legal-dot {
  position: absolute;
  width: 28%;
  height: 28%;
  border-radius: 50%;
  background: rgba(16, 37, 31, 0.28);
  pointer-events: none;
  z-index: 2;
}

.legal-dot.is-capture {
  width: 82%;
  height: 82%;
  background: transparent;
  border: 4px solid rgba(16, 37, 31, 0.28);
}

/* Piece Layer & Animations */
.pieces-layer {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 4;
}

.piece-el {
  position: absolute;
  width: 12.5%;
  height: 12.5%;
  left: 0;
  top: 0;
  display: grid;
  place-items: center;
  pointer-events: auto;
  cursor: grab;
  will-change: transform;
  filter: drop-shadow(0 3px 4px rgba(10, 22, 17, 0.35));
}

.piece-el:active {
  cursor: grabbing;
}

.piece-el svg {
  width: 82%;
  height: 82%;
  display: block;
  pointer-events: none;
  transition: transform 0.16s var(--ease-spring);
}

.piece-el.is-dragging {
  z-index: 30;
  cursor: grabbing;
  filter: drop-shadow(0 14px 18px rgba(6, 15, 12, 0.55));
}

.piece-el.is-dragging svg {
  transform: scale(1.16);
}

.piece-el.is-wrong {
  animation: piece-shake 0.34s ease;
}

/* Destination Ripple Effect */
.move-ripple {
  position: absolute;
  width: 12.5%;
  height: 12.5%;
  pointer-events: none;
  z-index: 3;
  display: grid;
  place-items: center;
}

.move-ripple::after {
  content: "";
  width: 68%;
  height: 68%;
  border-radius: 50%;
  border: 2.5px solid var(--bx-lime);
  animation: move-ripple-out 0.45s var(--ease-out) forwards;
}

/* Arrow Overlay SVG */
.arrow-layer {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 5;
}

.guide-arrow-shaft {
  fill: none;
  stroke: rgba(246, 187, 131, 0.92);
  stroke-width: 13;
  stroke-linecap: round;
  filter: drop-shadow(0 3px 6px rgba(0, 0, 0, 0.45));
  transition: stroke-dashoffset 0.38s var(--ease-out);
}

.guide-arrow-head {
  fill: rgba(246, 187, 131, 0.96);
  filter: drop-shadow(0 3px 6px rgba(0, 0, 0, 0.45));
}

.guide-arrow-halo {
  fill: none;
  stroke: rgba(228, 238, 178, 0.35);
  stroke-width: 22;
  stroke-linecap: round;
}

/* =========================================================
   Night Drill Band (.s58 — Since 1851: Immortal)
   ========================================================= */
.s58 {
  position: relative;
  margin-top: calc(-1 * var(--sheet));
  padding: calc(var(--sheet) + clamp(3.5rem, 6vw, 5.5rem)) 0 clamp(4rem, 7vw, 6rem);
  background: linear-gradient(#10251f, #050b09 22%, #040907 70%, #0f2620);
  color: var(--on-dark);
  overflow: hidden;
  z-index: 2;
}

.s58::before {
  content: "";
  position: absolute;
  top: var(--sheet);
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(228, 238, 178, 0.4), rgba(246, 187, 131, 0.4), transparent);
  pointer-events: none;
}

#s58-sky {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  display: block;
  pointer-events: none;
}

.s58-inner {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: clamp(2rem, 5vw, 4rem);
  align-items: center;
}

.s58-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.35rem 0.85rem;
  border-radius: 999px;
  border: 1px solid rgba(214, 203, 255, 0.25);
  background: rgba(16, 37, 31, 0.45);
  color: #d6cbff;
  font-size: 0.76rem;
  font-weight: 750;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  margin-bottom: 1rem;
}

.s58-title {
  margin: 0 0 1rem;
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(3rem, 7.6vw, 6.4rem);
  font-weight: 900;
  line-height: 0.88;
  letter-spacing: -0.055em;
}

.s58-since {
  display: block;
  font-size: 0.42em;
  background: linear-gradient(90deg, #f3f6ea, #e4eeb2, #f6bb83, #f3f6ea);
  background-size: 220% auto;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: s58-sheen 7s linear infinite;
}

.s58-beyond {
  display: block;
  font-size: 0.3em;
  letter-spacing: 0.46em;
  text-transform: uppercase;
  color: #d6cbff;
  text-shadow: 0 0 24px rgba(183, 156, 255, 0.55);
  margin-top: 0.4rem;
}

.s58-lede {
  margin: 0 0 1.5rem;
  max-width: 46ch;
  color: var(--on-dark-2);
  font-size: 1rem;
}

.s58-stats {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
  margin-bottom: 1.8rem;
}

.s58-stat b {
  display: block;
  font-size: 1.8rem;
  font-weight: 900;
  color: var(--lime);
  line-height: 1.05;
}

.s58-stat span {
  font-size: 0.84rem;
  color: var(--on-dark-2);
}

/* Conic-ring Launch Button */
@property --s58a {
  syntax: "<angle>";
  initial-value: 0deg;
  inherits: false;
}

.s58-launch-wrap {
  position: relative;
  display: inline-block;
}

.s58-launch {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 0.8rem;
  padding: 0.95rem 1.65rem;
  border-radius: 999px;
  border: 0;
  background: #0d211b;
  color: var(--on-dark);
  font-weight: 800;
  font-size: 0.98rem;
  overflow: hidden;
  box-shadow:
    0 0 22px 2px rgba(228, 238, 178, 0.33),
    0 0 40px 6px rgba(246, 187, 131, 0.15);
  transition: transform 0.3s var(--ease-spring), box-shadow 0.3s ease;
}

.s58-launch::before {
  content: "";
  position: absolute;
  inset: -2px;
  border-radius: inherit;
  padding: 2px;
  background: conic-gradient(from var(--s58a), var(--lime), var(--peach), #d6cbff, var(--lime));
  -webkit-mask:
    linear-gradient(#000 0 0) content-box,
    linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  animation: s58-spin 4s linear infinite;
  pointer-events: none;
}

.s58-launch::after {
  content: "";
  position: absolute;
  top: -50%;
  left: -40%;
  width: 35%;
  height: 200%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.24), transparent);
  transform: skewX(-22deg);
  animation: s58-sweep 3.6s ease-in-out infinite;
  pointer-events: none;
}

.s58-launch:hover {
  transform: scale(1.04);
  box-shadow:
    0 0 28px 4px rgba(228, 238, 178, 0.53),
    0 0 54px 10px rgba(246, 187, 131, 0.25);
}

.s58-orbital {
  position: relative;
  min-height: 280px;
  display: grid;
  place-items: center;
}

.s58-ring {
  position: relative;
  width: 240px;
  height: 240px;
  border-radius: 50%;
  border: 1px dashed rgba(228, 238, 178, 0.28);
  display: grid;
  place-items: center;
  background: radial-gradient(circle, rgba(72, 110, 87, 0.24), rgba(5, 11, 9, 0.2) 70%);
}

.s58-planet-core {
  width: 112px;
  height: 112px;
  border-radius: 50%;
  background: radial-gradient(circle at 32% 30%, #e4eeb2, #486e57 48%, #0e211b 92%);
  display: grid;
  place-items: center;
  font-size: 3rem;
  color: #0e211b;
  box-shadow: 0 0 42px rgba(228, 238, 178, 0.28);
}

.s58-tag {
  position: absolute;
  padding: 0.35rem 0.78rem;
  border-radius: 999px;
  background: rgba(16, 37, 31, 0.85);
  border: 1px solid rgba(255, 255, 255, 0.14);
  color: var(--cream);
  font-size: 0.8rem;
  font-weight: 700;
  animation: s58-float 6.5s ease-in-out infinite;
}

.s58-tag.t1 {
  top: 6%;
  left: 6%;
}

.s58-tag.t2 {
  top: 18%;
  right: 2%;
  animation-delay: -2s;
  color: var(--peach);
}

.s58-tag.t3 {
  bottom: 10%;
  left: 12%;
  animation-delay: -4s;
  color: var(--lime);
}

/* =========================================================
   Footer (.site-footer)
   ========================================================= */
.site-footer {
  background: var(--night);
  color: var(--on-dark-2);
  padding: 3rem 0 2.2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.footer-inner {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
}

.footer-note {
  margin: 0.35rem 0 0;
  font-size: 0.88rem;
  color: #96ab9e;
}

.back-top {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.55rem 1rem;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.14);
  background: rgba(255, 255, 255, 0.04);
  color: var(--on-dark);
  font-size: 0.86rem;
  font-weight: 650;
  transition: transform 0.2s var(--ease-spring), border-color 0.2s ease;
}

.back-top:hover {
  transform: translateY(-2px);
  border-color: var(--lime);
}

/* =========================================================
   Floating Mascot Pill (Ask Freshly style)
   ========================================================= */
.fy-launch {
  position: fixed;
  left: 18px;
  bottom: 18px;
  z-index: 35;
  display: inline-flex;
  align-items: center;
  gap: 0.55rem;
  padding: 0.52rem 0.95rem 0.52rem 0.65rem;
  border-radius: 999px;
  border: 1px solid #4c6359;
  background: #132c27;
  color: #fbfcf6;
  font-size: 0.86rem;
  font-weight: 750;
  box-shadow: 0 14px 30px -12px rgba(0, 0, 0, 0.7);
  transition: transform 0.25s var(--ease-spring), border-color 0.2s ease;
}

.fy-launch:hover {
  transform: translateY(-2px);
  border-color: var(--lime);
}

.fy-dot {
  width: 26px;
  height: 26px;
  border-radius: 50%;
  background: var(--lime);
  color: #132c27;
  display: grid;
  place-items: center;
  font-size: 0.95rem;
  animation: fy-bob 5.5s ease-in-out infinite;
}

/* =========================================================
   Keyframes
   ========================================================= */
@keyframes fh-letter {
  from {
    opacity: 0;
    transform: translateY(0.5em) rotateX(-75deg) scale(0.92);
  }
  to {
    opacity: 1;
    transform: translateY(0) rotateX(0deg) scale(1);
  }
}

@keyframes fh-stroke {
  to {
    stroke-dashoffset: 0;
  }
}

@keyframes fh-rise {
  from {
    opacity: 0;
    transform: translateY(18px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fh-pop {
  from {
    opacity: 0;
    transform: scale(0.84) rotate(-11deg);
  }
  to {
    opacity: 1;
  }
}

@keyframes fh-marquee {
  from {
    transform: translateX(0);
  }
  to {
    transform: translateX(-50%);
  }
}

@keyframes bx-drift {
  from {
    transform: translate(-2%, -2%) scale(1);
  }
  to {
    transform: translate(3%, 3%) scale(1.06);
  }
}

@keyframes bb-live {
  0%, 100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.45;
    transform: scale(0.72);
  }
}

@keyframes sq-pulse {
  0%, 100% {
    transform: scale(0.94);
    opacity: 0.95;
  }
  50% {
    transform: scale(1.03);
    opacity: 0.55;
  }
}

@keyframes piece-shake {
  0%, 100% {
    margin-left: 0;
  }
  22% {
    margin-left: -7px;
  }
  45% {
    margin-left: 7px;
  }
  68% {
    margin-left: -4px;
  }
  85% {
    margin-left: 4px;
  }
}

@keyframes move-ripple-out {
  from {
    transform: scale(0.45);
    opacity: 0.95;
  }
  to {
    transform: scale(1.35);
    opacity: 0;
  }
}

@keyframes s58-spin {
  to {
    --s58a: 360deg;
  }
}

@keyframes s58-sweep {
  0%, 60% {
    left: -45%;
  }
  100% {
    left: 145%;
  }
}

@keyframes s58-sheen {
  to {
    background-position: 220% center;
  }
}

@keyframes s58-float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-8px);
  }
}

@keyframes fy-bob {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-2.5px);
  }
}

/* =========================================================
   Dedicated Lesson Page (trainer.html)
   ========================================================= */
.trainer-page {
  min-height: 100svh;
  padding: 88px 0 48px;
  background:
    radial-gradient(56rem 34rem at 78% 18%, rgba(72, 110, 87, 0.28), transparent 68%),
    radial-gradient(44rem 28rem at 12% 72%, rgba(228, 238, 178, 0.08), transparent 65%),
    linear-gradient(160deg, var(--forest) 0%, var(--deep) 48%, var(--night) 100%);
  color: var(--on-dark);
}

.trainer-page .beyond {
  margin-top: 0;
}

.trainer-page .board-shell {
  max-width: 540px;
}

.trainer-subbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.85rem;
  margin-bottom: 1.15rem;
}

.back-hub-link {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.48rem 0.9rem;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.16);
  background: rgba(16, 37, 31, 0.65);
  color: var(--on-dark);
  font-size: 0.85rem;
  font-weight: 700;
  transition: transform 0.2s var(--ease-spring), border-color 0.2s ease;
}

.back-hub-link:hover {
  transform: translateX(-2px);
  border-color: var(--lime);
}

.lesson-switcher {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.55rem;
}

.lesson-select {
  padding: 0.48rem 0.85rem;
  border-radius: 0.75rem;
  border: 1px solid rgba(228, 238, 178, 0.28);
  background: rgba(16, 37, 31, 0.85);
  color: var(--on-dark);
  font: inherit;
  font-size: 0.85rem;
  font-weight: 650;
  cursor: pointer;
}

.lesson-select option {
  background: #10251f;
  color: #f3f6ea;
}

/* =========================================================
   Responsive & Reduced Motion
   ========================================================= */
@media (max-width: 960px) {
  .hero-grid,
  .beyond-grid,
  .s58-inner {
    grid-template-columns: 1fr;
  }

  .hero {
    padding-top: 96px;
    min-height: auto;
  }

  .hero-art {
    height: 300px;
  }

  .cards-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .site-header {
    height: 58px;
  }

  .nav-links {
    display: none;
  }

  .cards-grid {
    grid-template-columns: 1fr;
  }

  .fy-launch {
    display: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
