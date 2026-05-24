# MoneyMode 💰
### "Know where your money goes before it goes."

A simple, fun budget tracking web app built for young adults learning to manage money. Designed to be as easy as a 10-year-old can use it.

## 🌐 Live App
**URL:** https://starlit-basbousa-111e03.netlify.app

## 📱 How to Install on iPhone
1. Open the link above in **Safari**
2. Tap the **Share button** (box with arrow ↑)
3. Tap **"Add to Home Screen"**
4. Tap **"Add"**

It appears as a full-screen app with the MoneyMode icon — no App Store needed.

---

## 💡 How the App Works

### First Time Setup (one time only)
- Enter your name
- Enter starting balance for each bucket
- Set goal amounts for Car, Savings, and Emergency

### Every Paycheck
- Tap **"Add Paycheck"**
- Enter the amount — it splits automatically
- See encouraging message with how much you have to spend

### Every Purchase
- Tap **"I Spent Money"**
- Enter amount, what you bought, where you bought it
- Choose: Spending or Misc/Fun bucket

### Tabs
- **Savings tab** — Car Fund, Savings, Emergency with progress bars and goals
- **Log tab** — every transaction with date, what, where, amount

### Export
- Tap **"Export Spending Log"** at the bottom
- Downloads a CSV file with all transactions + summary
- Weekly reminder pops up: "Time to save your log!"

---

## 💰 Paycheck Split (automatic)
| Bucket | % | On $600 |
|--------|---|---------|
| 💳 Spending | 15% | $90 |
| 🎮 Misc/Fun | 15% | $90 |
| 🚗 Car Fund | 30% | $180 |
| 🏦 Savings | 25% | $150 |
| 🆘 Emergency | 15% | $90 |

---

## ✏️ Edit Button
Tap the pencil ✏️ icon (top right on main screen) to:
- Change your name
- Adjust any bucket balance
- Change any goal amount

---

## 🎉 Milestone Celebrations
Automatically celebrates at 25%, 50%, 75%, and 100% of each savings goal with an encouraging message.

---

## 📊 Encouraging Messages
- **After paycheck:** "Great job [Name]! Your paycheck has been added... spend it wisely but enjoy it, you earned it buddy! 💪"
- **After purchase:** "Got it, [Name]! [Item] logged. Enjoy what you got — you worked hard for it!"
- **Milestone hit:** "[Name]! You're 50% of the way to your Car Fund goal — keep it up! 🚀"

---

## 🗂️ Where Everything Lives

| Item | Location |
|------|----------|
| Live app | https://starlit-basbousa-111e03.netlify.app |
| Netlify project | starlit-basbousa-111e03 (under your Netlify account) |
| Google Sheet (spending log backup) | "Budget Tracker — Spending Log" in Google Drive |
| App code | This repo — `index.html` |
| App icon | MoneyMode icon (ChatGPT generated, embedded in HTML) |

---

## 🔧 How to Update the App
1. Edit `index.html`
2. Go to your Netlify project dashboard
3. Drag and drop the updated file into the **"Production deploys"** box
4. Live instantly — no redeploy needed

---

## 📁 File Structure
```
moneymode/
├── index.html        ← The entire app (single file)
└── README.md         ← This file
```

---

## 🛠️ Tech Details
- Pure HTML, CSS, JavaScript — no frameworks, no dependencies
- Data stored in `localStorage` on the device (survives app close/restart)
- Works offline after first load
- Compatible with Safari on iPhone iOS 14+
- Single file — everything embedded including the icon

---

## 👤 Built For
Jacoby — an 18-year-old learning to budget his fast food job paychecks, saving toward his first car and license.

Built with love by his dad using Claude AI. 🙏
