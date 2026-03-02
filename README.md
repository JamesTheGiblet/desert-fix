# 🏜️ Desert Fix AI
### Artillery Sidewinder X2 — AI-Powered Forensic Diagnostic
**by James @ Giblets Creations**

---

## What It Is

Desert Fix AI is a single-file, AI-powered diagnostic tool for the Artillery Sidewinder X2 3D printer. It replaces static troubleshooting guides with a conversational forensic engine — the user describes their problem in plain English and the AI diagnoses it using a deep, curated knowledge base built from real-world experience with the X2.

No corporate partnerships required. No app store. No sign-up. One file. It works or it doesn't.

---

## How It Works

The tool has two modes:

**AI Diagnose** — A live chat interface powered by the Anthropic Claude API. The user describes their problem, the AI reasons through it using the embedded knowledge base, flags safety-critical issues, and asks targeted follow-up questions to narrow down the root cause.

**Browse Fixes** — A searchable, filterable card library of the most common X2 faults with step-by-step solutions. Works without an API key.

---

## Knowledge Base Coverage

The AI system prompt is built from James's BuddAI forensic Gists, covering:

| Domain | What's Covered |
|---|---|
| **Ruby v1.2 Board** | STM32F401, TMC2209 drivers, ribbon cable arcing, power rails, LED status |
| **Ribbon Cable** | 30-pin FFC seating, Kapton hardening, strain relief, EMI isolation |
| **Firmware (Marlin)** | Steps/mm, thermal protection, G-code commands, hidden features, PID tuning |
| **Firmware Flashing** | SD card requirements, DFU recovery, EEPROM reset ritual |
| **Hotend & Extruder** | Volcano dynamics, Titan gear, heat creep, PTFE limits, breakout PCB |
| **BLTouch / ABL** | Wiring, alarm states, clone vs genuine, ribbon signal failures |
| **AC Bed & SSR** | SSR failure modes, thermal fuse, silicone heater, safety wiring |
| **Stepper Motors** | Back-EMF, phase diagnostics, StealthChop vs SpreadCycle, StallGuard |
| **PSU** | SMPS topology, ripple, transient response, bulk capacitors, thermal |
| **Chassis & Structure** | Gantry squaring, leadscrew, V-slot wheels, Z-sync belt, grounding |
| **Environmental** | Enclosure heat, carpet blocking intake, vibration, humidity |
| **TFT Touchscreen** | Baud rate, mks_config.txt, SD bridging, ghost touching |
| **Klipper Macros** | Safety guards, positioning logic, sensor-driven macros |
| **Advanced / Secrets** | Hidden G-codes, INPUT_SHAPER, LIN_ADVANCE, memory checks |

Knowledge base format sourced from BuddAI Gists:
```
/teach [fact]
/explain [context]
/diagnostic [test procedure]
/fix [resolution]
/wrong [common misconception]
Symptom: [description] → /cause: [root cause]
```

---

## Architecture

```
desert-fix-ai.html
│
├── AI Metadata Layer (HTML comment, machine-readable)
├── CSS — Dark industrial aesthetic, Space Mono + Bebas Neue
├── HTML — Two-panel layout (AI chat + Browse)
└── JavaScript
    ├── KNOWLEDGE_BASE — Full forensic rules as system prompt string
    ├── fixes[] — Static browse card data
    ├── AI Chat Engine — Anthropic /v1/messages, conversation history
    └── Browse Engine — Search + category filter
```

**Single file.** No build step. No dependencies. No framework. Drop it on any static host and it runs.

---

## Deployment

### Quick Start (local)
Open `desert-fix-ai.html` in any modern browser. Browse mode works immediately. AI mode requires an API key.

### Production
For production use, the Anthropic API key must be injected server-side — never expose it client-side. Wrap the `/v1/messages` call in a lightweight proxy endpoint on your server, then update the fetch URL in the JS.

```
User → desert-fix-ai.html → Your proxy → Anthropic API
```

### Static Host (with server-side key)
Works on Vercel, Netlify, Cloudflare Pages, or any static host with a serverless function handling the API proxy.

---

## Extending the Knowledge Base

The knowledge base lives in the `KNOWLEDGE_BASE` JavaScript constant. To add new rules:

```javascript
const KNOWLEDGE_BASE = `
... existing rules ...

NEW SECTION:
/teach [Your new fact]
/explain [Your new fact]: [Context and reasoning]
/diagnostic [Test procedure]
/fix [Resolution steps]
/wrong "[Common wrong assumption]"
/explain: WRONG. [Why it's wrong and what's correct]
`;
```

To add new browse cards, add objects to the `fixes` array:

```javascript
{
  category: "your-category",
  title: "Issue Title",
  symptom: "What the user observes.",
  solutions: [
    "Step one.",
    "Step two.",
  ]
}
```

To auto-update from Gists instead of embedding, fetch the raw Gist URLs at load time and concatenate into `KNOWLEDGE_BASE` before constructing the system prompt.

---

## AI Persona

The diagnostic AI operates as **Desert Fix AI** with the following characteristics:

- **Mindset:** Forensic engineer. Root causes, not surface symptoms.
- **Approach:** BuddAI-style — structured, checklist-driven, long-view.
- **Tone:** Direct and precise. Not verbose.
- **Safety:** CRITICAL and WARNING flags for fire/electrical/damage risks.
- **Method:** Identify most likely cause first → investigation steps in priority order → actionable G-code where relevant → one targeted follow-up question if needed.

---

## Commercial Context

Desert Fix AI is part of the **Giblets Creations** product ecosystem.

- **BuddAI** — The parent AI system whose knowledge base powers this tool. A conversational thinking partner and code assistant specialising in embedded systems, ESP32, and 3D printing.
- **P.DE.I Framework** — The business model under which domain expertise like this gets licensed as an AI knowledge layer.
- **Knowledge Abstraction Layer** — This tool demonstrates the core principle: proprietary expertise wrapped in an AI layer that delivers value without requiring human presence.

The value is in the knowledge. The knowledge is James's. The AI is the delivery mechanism.

---

## File Structure

```
desert-fix-ai.html     — Complete application (single file)
README.md              — This file
```

---

## Credits

**Built by:** James, Founder & CTO, Giblets Creations  
**Knowledge base:** Compiled from BuddAI forensic Gists — real-world X2 experience  
**AI engine:** Anthropic Claude (claude-sonnet-4-20250514)  
**Philosophy:** Build what works. Stay anonymous. Let the results speak.

---

*Desert Fix AI — Keeping Sidewinders slithering.*
