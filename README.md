# ⚡ TypeBlitz — Typing Speed Game

> A fast, beautiful typing speed game built in pure HTML + CSS + JavaScript. Play in any browser, save scores, export as JSON or CSV. No server needed.

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?style=flat-square&logo=javascript)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-zero-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## ✨ Features

- ⚡ **Real-time WPM & accuracy** tracking as you type
- 🎮 **3 difficulty modes** — Easy, Medium, Hard word banks
- ⏱️ **3 time modes** — 30s, 60s, 120s
- 🏆 **Local leaderboard** — saves top 50 scores in browser
- 📦 **Export to JSON** — full structured results file
- 📊 **Export to CSV** — open in Excel or Google Sheets
- 🎨 Stunning dark UI with neon glow effects
- 🚫 Zero dependencies — single HTML file, works offline

---

## 🚀 Quick Start

```bash
git clone https://github.com/YOUR_USERNAME/typeblitz.git
cd typeblitz

# Just open in browser!
open index.html
```

That's it. No install. No server. No npm.

---

## 🎮 How to Play

1. Open `index.html` in your browser
2. Choose **difficulty** (Easy / Medium / Hard)
3. Choose **time limit** (30s / 60s / 120s)
4. Click the input box and **start typing!**
5. Timer starts on your first keystroke
6. Hit **space** after each word to move to the next
7. When time's up — see your results and **save your score**

---

## 📊 Output Formats

| Format | Description |
|--------|-------------|
| **In-browser** | Live leaderboard with ranking |
| **JSON export** | Structured data with all scores + metadata |
| **CSV export** | Spreadsheet-ready, opens in Excel/Sheets |

### JSON Output Example
```json
{
  "exported_at": "2024-03-10T14:32:01.000Z",
  "total_scores": 5,
  "best_wpm": 87,
  "scores": [
    { "wpm": 87, "acc": 96, "mode": "medium", "time": 60, "date": "..." },
    { "wpm": 74, "acc": 98, "mode": "easy",   "time": 60, "date": "..." }
  ]
}
```

### CSV Output Example
```
Rank,WPM,Accuracy,Mode,Time(s),Date
1,87,96%,medium,60,"3/10/2024 2:32 PM"
2,74,98%,easy,60,"3/10/2024 2:28 PM"
```

---

## 🏆 WPM Rankings

| WPM | Rank |
|-----|------|
| 100+ | 🏆 Legend |
| 80–99 | 🔥 Expert |
| 60–79 | ⚡ Advanced |
| 40–59 | 💪 Intermediate |
| 20–39 | 🌱 Beginner |
| < 20 | 🐢 Keep Practicing |

---

## 🌐 Deploy to GitHub Pages (Free!)

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to **main branch**
4. Your game is live at `https://YOUR_USERNAME.github.io/typeblitz`

Share the link and challenge your friends! 🎯

---

## ⭐ Star This Repo

Challenge someone to beat your WPM and share the repo link — stars appreciated! ⭐

## 📄 License

MIT — free to use, modify, and share.
