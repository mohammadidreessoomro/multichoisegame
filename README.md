# 🧠 QuizMaster — Multiple Choice Quiz Game

A fully-featured, beautifully designed multiple-choice quiz game built with vanilla HTML, CSS, and JavaScript. No frameworks, no build tools — just open and play.

🔗 **Live Demo:** [Play Now](https://YOUR-USERNAME.github.io/quiz-game)

---

## ✨ Features

### 6 Categories
| Category | Icon | Questions |
|----------|------|-----------|
| Science | 🔬 | 24 (8 per difficulty) |
| History | 🏛️ | 24 |
| Geography | 🌍 | 24 |
| Technology | 💻 | 24 |
| Sports | ⚽ | 24 |
| Movies | 🎬 | 24 |

### 3 Difficulty Levels
| Level | Time per Question | Style |
|-------|-------------------|-------|
| 🟢 Easy | 20 seconds | Straightforward questions |
| 🟡 Medium | 15 seconds | Requires real knowledge |
| 🔴 Hard | 10 seconds | Expert-level challenge |

### Scoring System
- ✅ **+10 pts** for every correct answer
- ⚡ **+0–5 bonus pts** for speed (faster = more points)
- 🔥 **+streak bonus** for consecutive correct answers (up to +3)

### Game Features
- ⏱️ **Countdown timer** with colour-coded ring (green → yellow → red)
- 🔥 **Live streak tracker** — consecutive correct answers
- 🏆 **Score counter** updated in real-time
- 📊 **Progress bar** showing quiz completion
- 💡 **Answer explanations** after every question
- ⌨️ **Keyboard shortcuts** — press A/B/C/D to answer, Enter/Space to continue
- 🎊 **Confetti animation** for scores ≥ 70%
- 📋 **Full answer review** at the end

### Results Screen
- Percentage score with grade label
- Correct / Wrong / Best Streak / Avg Time stats
- Full review of every question with your answer vs correct answer

---

## 🚀 How to Run Locally

```bash
git clone https://github.com/YOUR-USERNAME/quiz-game.git
cd quiz-game
# Just open index.html in your browser
```

Or with a local server:
```bash
npx serve .
# Open http://localhost:3000
```

---

## 🌐 Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Source: `main` branch → `/ (root)`
4. Click **Save**
5. Live at: `https://YOUR-USERNAME.github.io/quiz-game`

---

## 🛠️ Tech Stack

| Tech | Usage |
|------|-------|
| HTML5 | Structure |
| CSS3 | Dark theme UI, animations, grid layout |
| Vanilla JavaScript | Game logic, timer, scoring |
| Google Fonts | Syne + Outfit |

---

## 📁 Project Structure

```
quiz-game/
├── index.html   ← entire game (single file, 144 questions)
├── README.md    ← this file
└── .gitignore
```

---

## 📄 License

MIT — free to use and modify.
