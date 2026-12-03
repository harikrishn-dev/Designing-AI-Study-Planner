# Antigravity — AI Study Planner (Frontend Prototype & Behavior Spec)

![HTML5](https://img.shields.io/badge/HTML5-Semantic-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Dark%20UI-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Demo-Vercel-000000?logo=vercel&logoColor=white)

A minimalist dark-mode web application prototype and structured AI prompt/behavior specification for generating time-blocked academic study schedules.

**Live Demo:** [designing-ai-study-planner.vercel.app](https://designing-ai-study-planner.vercel.app)

---

## Overview

**Antigravity Study Planner** pairs a distraction-free frontend interface (`index.html`, `style.css`, `app.js`) with a formal **AI Behavior Specification** (`ai_behavior_spec.md`) that defines how an academic planning assistant should decompose goals, interleave subjects, enforce breaks, and guard against unrealistic study loads.

> **Current Implementation Note:** The deployed frontend currently uses a deterministic client-side mock generator (`generateMockPlan` in `app.js`) that follows the Markdown output schema defined in `ai_behavior_spec.md`. Connecting a live LLM API backend is planned as the next milestone.

---

## Architecture & Workflow

```mermaid
flowchart LR
    U["Student Inputs\n(Goal · Subjects · Available Hours)"] --> UI["Sidebar Form\n(index.html + style.css)"]
    UI --> JS["Plan Controller\n(app.js)"]
    Spec["AI Behavior Spec\n(ai_behavior_spec.md)\nDeep Work · Interleaving · Guardrails"] -.->|Output Contract| JS
    JS --> MD["Markdown Renderer\n(renderMarkdown)"]
    MD --> Out["Structured Study Schedule View"]
```

---

## Key Features

- **Structured AI Behavior Specification (`ai_behavior_spec.md`)**:
  - Defines brand voice, goal decomposition, constraint assessment, deep-work prioritization, subject interleaving, and break rules.
  - Specifies safeguards for missing inputs, unrealistic daily study hours (capped at 10–12 hours with a diminishing-returns warning), and off-topic requests.
- **Minimalist Dark-Mode UI (`index.html`, `style.css`)**:
  - Two-column CSS Grid layout with custom CSS variables, focus states, and typography using Inter.
- **Interactive Client-Side Prototype (`app.js`)**:
  - Collects academic goal, subjects, and available study hours (2–8 hours), simulates reasoning latency, and renders structured Markdown schedules with checkpoints and next actions.

---

## Run Locally

No build step or external dependencies are required.

```bash
# 1. Clone the repository
git clone https://github.com/harikrishn-dev/Designing-AI-Study-Planner.git
cd Designing-AI-Study-Planner

# 2. Serve locally (choose any static server)
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser (or open `index.html` directly).

---

## Repository Structure

| File | Description |
|---|---|
| `index.html` | Application layout (input sidebar and schedule output panel) |
| `style.css` | Dark-mode theme variables, responsive grid layout, and Markdown typography |
| `app.js` | Form handling, simulated plan generation, and lightweight Markdown-to-HTML renderer |
| `ai_behavior_spec.md` | Prompt & system behavior specification with golden sample output |
| `.gitignore` | Ignore rules for OS, Node, Python, and IDE files |

---

## Planned Improvements

- Integrate a backend serverless endpoint (e.g., Vercel Functions + Gemini/OpenAI API) to replace `generateMockPlan()` with live LLM schedule generation governed by `ai_behavior_spec.md`.
- Add calendar export (`.ics`) and local storage persistence for generated study plans.
- Replace regex-based Markdown rendering with a sanitized Markdown parser.
