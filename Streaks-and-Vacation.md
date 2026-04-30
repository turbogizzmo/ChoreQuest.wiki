# 🔥 Streaks & Vacation

---

## 🔥 Streaks

A kid's streak counts the number of consecutive days on which they completed (verified) at least one quest. The streak increments during the daily reset job when the previous day had at least one verified assignment. It resets to 0 if a day passes with pending (unsubmitted) assignments and no streak protection applies.

### ❄️ Streak freeze

Each kid gets **one automatic streak freeze per calendar month**. If the daily reset detects a broken streak and the kid hasn't used their freeze this month, the freeze fires automatically — the streak is preserved and a "streak saved! ❄️" notification is sent. This happens silently in the background.

Manual freeze items can also be earned through achievements or the avatar shop and applied by the kid before a day is missed.

### ⭐ XP bonus

Maintaining a streak provides an ongoing XP multiplier on top of the base quest XP. The longer the streak, the higher the bonus (up to a cap).

| Streak | Bonus |
|--------|-------|
| 1–6 days | +0% |
| 7–13 days | +10% |
| 14–29 days | +20% |
| 30+ days | +50% |

---

## 🏖️ Vacation Mode

Vacation mode pauses quest assignments for a kid (or the whole family) without breaking streaks.

### ✈️ Activating vacation mode

**Per-kid:** Parents go to **Settings → Kids**, select a kid, and toggle vacation mode on. An optional end date can be set; the system automatically turns vacation off on that date.

**Family-wide:** A single toggle in **Settings → Vacation** puts every kid into vacation mode simultaneously.

### 🛠️ How it works

While vacation mode is active:

- 🚫 The daily reset skips assignment generation for the kid — no new `pending` assignments are created.
- ⏭️ Any already-generated `pending` assignments for that kid are automatically set to `skipped`.
- 🔥 The streak counter is not evaluated for days that are fully skipped — those days are invisible to the streak logic.

### 🏠 Returning from vacation

When vacation mode is turned off (manually or by reaching the end date), normal assignment generation resumes on the next daily reset. Streaks continue from where they left off.

### ⚠️ Edge cases

- If a kid has a **verified** assignment on a vacation day (they did a quest anyway), that day still counts toward the streak.
- If a family vacation is active but a specific kid has it disabled, that kid's assignments generate normally.
- Vacation mode does **not** retroactively skip assignments from previous days — only from the activation point forward.
