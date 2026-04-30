# ⚔️ ChoreQuest Wiki

> *Turn chores into quests, kids into heroes.*

Welcome to the ChoreQuest documentation hub. Pick a topic below to dive in.

---

## 📚 Contents

| Page | What it covers |
|------|----------------|
| 📅 [Assignment System](Assignment-System) | Recurrence rules, grace period, auto-generation, overdue handling |
| 🔥 [Streaks & Vacation](Streaks-and-Vacation) | Streak logic, monthly freeze, vacation mode |
| 🔄 [Rotation System](Rotation-System) | Rotation cadences, inverse linking, sibling trading |
| 🛡️ [Parent Tools](Parent-Tools) | Calendar, verify override, bounty board, audit log |
| 🏆 [Achievements & Ranks](Achievements-and-Ranks) | XP thresholds, rank tiers, achievement tiers |
| 🐾 [Avatar & Pets](Avatar-and-Pets) | Avatar editor, pet companions, level tiers, daily interactions |
| 🔑 [API Reference](API-Reference) | All REST endpoints, auth methods, request/response examples |
| 🔧 [Troubleshooting](Troubleshooting) | Common issues, debug endpoints, reset procedures |

---

## 🗺️ Quick orientation

ChoreQuest has two roles:

- 👩‍👧 **Parent** — creates quests, manages assignments, approves completions, runs the treasure shop and bounty board.
- 🧒 **Kid** — sees their daily quest board, submits completions (with optional photo proof), earns XP, levels up their avatar and pet.

The app runs as a single Docker container. All data lives in `./data` (SQLite + uploads). See the [README](https://github.com/turbogizzmo/ChoreQuest/blob/main/README.md) for setup.
