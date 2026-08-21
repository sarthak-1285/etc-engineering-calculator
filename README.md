<div align="center">

# ⚡ ETC Engineering Calculator

### Essential engineering calculations, simplified.

A free, open-source calculator suite built for Electronics & Telecommunication / ECE students —
circuits, electronics, communication, signals, RF, antennas, measurements, digital electronics,
power, and embedded systems, all in one place.

[![Made with React](https://img.shields.io/badge/Made%20with-React-61DAFB?logo=react&logoColor=black&style=for-the-badge)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-3178C6?logo=typescript&logoColor=white&style=for-the-badge)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38BDF8?logo=tailwindcss&logoColor=white&style=for-the-badge)](https://tailwindcss.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge)](#-contributing)

<br/>

**[🚀 Live Demo](#)** &nbsp;·&nbsp; **[📖 Documentation](#-calculator-catalogue)** &nbsp;·&nbsp; **[🐛 Report Bug](../../issues)** &nbsp;·&nbsp; **[✨ Request a Calculator](../../issues/new)**

</div>

<br/>

<div align="center">
<img src="https://via.placeholder.com/900x500/0f172a/38bdf8?text=ETC+Engineering+Calculator+%E2%80%94+Dashboard" alt="ETC Engineering Calculator dashboard screenshot" width="850"/>
<br/><sub><i>Replace this with a real screenshot or GIF of your app — see <a href="#-adding-screenshots">Adding Screenshots</a> below.</i></sub>
</div>

<br/>

---

## 📋 Table of Contents

<details open>
<summary>Click to expand</summary>

- [Why ETC Calculator?](#-why-etc-calculator)
- [Features](#-features)
- [Calculator Catalogue](#-calculator-catalogue)
- [Tech Stack](#-tech-stack)
- [Quick Start](#-quick-start)
- [Project Structure](#-project-structure)
- [Adding a New Calculator](#-adding-a-new-calculator)
- [Adding Screenshots](#-adding-screenshots)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [FAQ](#-faq)
- [License](#-license)

</details>

---

## 💡 Why ETC Calculator?

> Built by an engineering student, for engineering students.

Textbook formulas are easy to forget under exam pressure and lab deadlines. ETC Engineering
Calculator gives ECE students a **fast, accurate, no-login, no-backend** tool to check circuit
values, RF link budgets, modulation indices, and more — with the **formula, steps, and a worked
example** shown every time, so you learn *while* you calculate.

- 🎯 **Accurate** — standard, textbook-verified engineering formulas only, nothing invented
- ⚡ **Instant** — everything runs client-side, results update as you type
- 🎓 **Educational** — every result comes with the formula used and a step-by-step breakdown
- 📱 **Works everywhere** — fully responsive, installable as a PWA-style shortcut
- 🔒 **Private** — no accounts, no tracking, no backend; favorites/recents live in your browser only

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

**🧮 20+ Working Calculators**
Real, validated calculations across 11 ECE domains — not placeholders.

**🔍 Instant Search**
Find any calculator by name, tag, or category in milliseconds.

**⭐ Favorites & Recents**
Pin your most-used tools; recently opened calculators surface automatically.

**🌗 Dark / Light Mode**
Dark-first, professional engineering UI with a one-click theme switch.

</td>
<td width="50%" valign="top">

**📐 Step-by-Step Solutions**
Every calculator shows the formula, the substitution, and the final answer.

**✅ Input Validation**
Never see `NaN` or `Infinity` — invalid inputs are caught with clear messages.

**📋 Copy Results**
One click to copy results for lab reports and assignments.

**📱 Fully Responsive**
Clean experience on desktop, tablet, and mobile.

</td>
</tr>
</table>

---

## 🧰 Calculator Catalogue

<details>
<summary><b>🔌 Circuit Analysis</b> (5)</summary>
<br/>

| Calculator | What it solves |
|---|---|
| Ohm's Law | `V = I × R` — solve for V, I, or R |
| Voltage Divider | Output voltage of a 2-resistor divider |
| Series / Parallel Resistance | Total resistance for any number of resistors |
| RC Time Constant | `τ = R × C` and 5τ settling time |
| RL Time Constant | `τ = L / R` |

</details>

<details>
<summary><b>💡 Electronics</b> (1)</summary>
<br/>

| Calculator | What it solves |
|---|---|
| LED Series Resistor | Current-limiting resistor value + power dissipation |

</details>

<details>
<summary><b>📡 Analog Communication</b> (2)</summary>
<br/>

| Calculator | What it solves |
|---|---|
| AM Modulation Index | `m = (Vmax − Vmin) / (Vmax + Vmin)` |
| FM Modulation Index & Carson's Rule | Modulation index β and Carson bandwidth |

</details>

<details>
<summary><b>📶 Digital Communication</b> (1)</summary>
<br/>

| Calculator | What it solves |
|---|---|
| Nyquist & Shannon Capacity | Max channel data rate (noisy & noiseless) |

</details>

<details>
<summary><b>〰️ Signals & Systems</b> (1)</summary>
<br/>

| Calculator | What it solves |
|---|---|
| Sampling Theorem | Minimum Nyquist sampling rate & aliasing check |

</details>

<details>
<summary><b>📡 RF & Antenna</b> (5)</summary>
<br/>

| Calculator | What it solves |
|---|---|
| Wavelength Calculator | `λ = c/f` (and inverse) |
| Quarter / Half-Wave Antenna | Physical antenna element length |
| Free-Space Path Loss (FSPL) | Signal attenuation over distance |
| RF Link Budget | Estimated received power (dBm) |
| VSWR / Reflection Coefficient | Impedance mismatch, VSWR, return loss |

</details>

<details>
<summary><b>🔢 Digital Electronics</b> — see Embedded Systems below</summary>
<br/>
<i>ADC Resolution and PWM Duty Cycle are cross-listed under Embedded Systems.</i>
</details>

<details>
<summary><b>📏 Measurements</b> (2)</summary>
<br/>

| Calculator | What it solves |
|---|---|
| Decibel / dBm Calculator | mW ↔ dBm, and power ratio → dB |
| Measurement Error | Absolute & percentage error |

</details>

<details>
<summary><b>🔋 Power & Energy</b> — formulas embedded across relevant tools</summary>
</details>

<details>
<summary><b>🖥️ Embedded Systems</b> (2)</summary>
<br/>

| Calculator | What it solves |
|---|---|
| ADC Resolution | Quantization step size for n-bit ADCs |
| PWM Duty Cycle | Duty %, frequency, average output voltage |

</details>

<details>
<summary><b>📐 Unit Conversion</b> (1)</summary>
<br/>

| Calculator | What it solves |
|---|---|
| Engineering Unit Converter | Frequency, power, length, R, V, C, L, time |

</details>

> Want a calculator that isn't here yet? [Open a request](../../issues/new) or see [Adding a New Calculator](#-adding-a-new-calculator) and submit a PR.

---

## 🛠 Tech Stack

| Layer | Choice |
|---|---|
| UI Library | React 18 + TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS + shadcn/ui |
| Icons | Lucide |
| Animation | Framer Motion |
| State / Persistence | React state + `localStorage` (no backend) |

---

## 🚀 Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/etc-engineering-calculator.git
cd etc-engineering-calculator

# 2. Install dependencies
npm install

# 3. Run the dev server
npm run dev

# 4. Build for production
npm run build
```

Then open **http://localhost:5173** in your browser. No API keys, no environment variables, no backend required.

---

## 📁 Project Structure

```
etc-engineering-calculator/
├── src/
│   ├── components/
│   │   ├── ui/                # shadcn/ui primitives
│   │   ├── CalcCard.tsx        # Dashboard calculator card
│   │   ├── CategoryPill.tsx
│   │   └── CalculatorView.tsx  # Shared calculator detail layout
│   ├── data/
│   │   └── calculators.ts      # Centralized calculator definitions (formulas, fields, compute logic)
│   ├── pages/
│   │   ├── Dashboard.tsx
│   │   └── tools/[id].tsx      # Dynamic route → /tools/:id
│   ├── hooks/
│   │   └── useLocalStorage.ts
│   └── App.tsx
├── public/
├── index.html
└── package.json
```

---

## ➕ Adding a New Calculator

Calculators are fully data-driven — no routing or UI code needed to add one.

<details>
<summary>Click to see the pattern</summary>

```ts
// src/data/calculators.ts
{
  id: "your-calculator-id",       // becomes the route: /tools/your-calculator-id
  name: "Your Calculator Name",
  category: "circuit",            // one of the 11 defined categories
  icon: "bolt",
  tags: ["keyword1", "keyword2"],
  description: "One-line description shown on the card.",
  formula: "Y = mX + c",
  example: "A worked example a student could follow.",
  fields: [
    { key: "m", label: "Slope", unit: "" },
    { key: "x", label: "X value", unit: "" },
  ],
  compute: (values) => {
    // 1. Validate inputs — never let NaN/Infinity reach the UI
    // 2. Return { result: [...], steps: [...], note?: "..." }
    // 3. Or return { error: "Human-readable message" }
  },
}
```

That's it — the calculator automatically appears in search, its category, and gets its own route.

</details>

---

## 🖼 Adding Screenshots

1. Run the app locally and capture the dashboard, a calculator detail view, and light mode.
2. Save them under `docs/screenshots/`.
3. Replace the placeholder image link at the top of this README with:
   ```md
   ![Dashboard](docs/screenshots/dashboard.png)
   ```
4. For a GIF walkthrough, tools like [Kap](https://getkap.co) or [ScreenToGif](https://www.screentogif.com) work well.

---

## 🗺 Roadmap

- [ ] PCB trace width / current capacity calculator
- [ ] Filter design (RC/LC low-pass, high-pass, band-pass)
- [ ] BJT/MOSFET biasing calculators
- [ ] Op-amp gain configurations
- [ ] Smith chart visualizer
- [ ] PWA offline support
- [ ] Export result history as PDF

Have an idea? [Suggest it here →](../../issues/new)

---

## 🤝 Contributing

Contributions are welcome — especially new calculators!

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-calculator`
3. Add your calculator to `src/data/calculators.ts` following the pattern above
4. Verify formulas against a standard textbook/IEEE reference
5. Open a Pull Request describing the addition

Please keep formulas **standard and citable** — no invented or approximated equations without clearly labeling them as estimates.

---

## ❓ FAQ

<details>
<summary><b>Do I need an account to use favorites/recents?</b></summary>
<br/>
No — favorites and recently used calculators are stored locally in your browser via <code>localStorage</code>. Nothing is sent to a server.
</details>

<details>
<summary><b>Are the formulas accurate enough for coursework?</b></summary>
<br/>
Yes, all formulas are standard textbook/IEEE formulas. Results that are engineering approximations (e.g. Carson's Rule, 5τ settling time) are explicitly labeled as estimates.
</details>

<details>
<summary><b>Can I use this offline?</b></summary>
<br/>
Once loaded, the app runs entirely client-side. PWA offline caching is on the <a href="#-roadmap">roadmap</a>.
</details>

<details>
<summary><b>Can I self-host or deploy this?</b></summary>
<br/>
Yes — it's a static site after <code>npm run build</code>. Deploy the <code>dist/</code> folder to Vercel, Netlify, GitHub Pages, or any static host.
</details>

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for details.

---

<div align="center">

Made with ⚡ for ECE students everywhere.

If this helped you, consider giving it a ⭐ — it helps others find it too.

</div>
