# 📊 AI Project Evaluator

A beautiful, fully client-side tool that analyzes your project files and gives a scored evaluation across 4 dimensions — completely free, no API key, no backend.

---

## ✨ Features

| Category | What It Checks |
|---|---|
| 🧠 Code Quality | Functions, comments, error handling, naming, modularity, async patterns |
| 🎨 UI / UX | Responsive design, animations, accessibility, CSS variables, dark mode, forms |
| 📋 Completeness | README, tests, package config, license, Docker, deployment config |
| 💼 Real-World Value | Auth, database, external APIs, real-time, payments, data viz, ML |

**Plus:**
- 🔍 Auto-detects your tech stack (React, Vue, Django, Express, TensorFlow, etc.)
- 💡 Personalized insights (strengths & weaknesses)
- 📝 Up to 7 actionable recommendations with priority levels
- 🏆 CV Verdict — tells you if your project is portfolio-ready
- ⭐ 1–5 star rating with hiring context

---

## 🚀 How to Run

### Option 1 — Double-click (instant)
1. Unzip the folder
2. Double-click `index.html`
3. Opens in your browser — done!

### Option 2 — Local server (recommended)
```bash
cd project-evaluator
python -m http.server 8080
# Open: http://localhost:8080
```

Or with Node:
```bash
npx serve .
```

---

## 💡 How to Use

1. **Drop your project files** into the upload zone (or click to browse)
2. Optionally enter a **project name** and select the **project type**
3. Click **EVALUATE →**
4. Get your full scored report in seconds!

**Tips for best results:**
- Upload as many files as possible (the engine reads your actual code)
- Include your README.md if you have one
- Include package.json / requirements.txt for better tech detection

---

## 💰 Cost

**100% Free — Forever**
- No API key needed
- No backend
- No data leaves your browser
- Works offline after first load

---

## 📁 Structure

```
project-evaluator/
├── index.html    ← Entire app (single file)
└── README.md     ← This file
```

---

Made with ♥ using Claude
