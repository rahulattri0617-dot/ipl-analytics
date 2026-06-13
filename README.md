# 🏏 IPL Analytics Dashboard

A data analytics dashboard for Indian Premier League (IPL) cricket stats — built with a **C++ backend** and a **HTML/CSS/JavaScript frontend**.

---

## 🚀 What This Project Does

- Reads raw IPL ball-by-ball CSV data using C++
- Computes batting stats (runs, average, strike rate, 50s, 100s)
- Computes bowling stats (wickets, economy rate)
- Exports everything to a `stats.json` file
- Displays it all in a beautiful interactive web dashboard

---

## 📁 Project Structure

```
ipl-analytics/
│
├── demo.cpp          ← C++ backend (reads CSV, computes stats)
├── demo.exe          ← Compiled C++ program
├── stats.json        ← Generated data file (output of C++ program)
├── index.html        ← Frontend dashboard (open this in browser)
│
├── matches.csv       ← Raw IPL match data
└── deliveries.csv    ← Raw IPL ball-by-ball data
```

---

## ▶️ How To Run

### Step 1 — Compile the C++ backend
```bash
g++ demo.cpp -o demo
```

### Step 2 — Run it to generate stats
```bash
./demo
```
This creates `stats.json` in the same folder.

### Step 3 — Open the dashboard
Open `index.html` in VS Code → Right Click → **Open with Live Server**

---

## 📊 Dashboard Features

| Feature | Description |
|---|---|
| 🏠 Overview | Season summary, top performers at a glance |
| 🏏 Batting | Top run scorers leaderboard with avg & SR |
| 🎳 Bowling | Top wicket takers with economy rate |
| 🏆 Teams | Team-wise win/loss stats |
| ⚔️ Head-to-Head | Compare any two players side by side |
| 🔍 Player Lookup | Search any player's full stats |
| 📈 Charts | Visual bar charts for all categories |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Data Processing | C++ (Standard Library) |
| Data Format | JSON |
| Frontend | HTML5, CSS3, JavaScript |
| Charts | Chart.js |
| Export | html2canvas, jsPDF |

---

## 👤 About

Built by a first-year CS student as a data analysis project.  
Dataset: IPL 2008–2022 (Kaggle open dataset)

