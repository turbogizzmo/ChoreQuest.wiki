# 🔄 Rotation System

The rotation system lets a quest automatically alternate between two kids on a defined cadence, so chores like "set the table" or "walk the dog" don't always fall on the same child.

---

## ⚙️ Setting up a rotation

When creating or editing a quest, parents can enable **Rotation** and choose:

- 📆 **Cadence** — how often the rotation advances: daily, every 2 days, weekly, biweekly, or monthly.
- 👦👧 **Kids** — the two kids who share the rotation.
- 🏁 **Starting kid** — who is responsible first.

The system tracks whose turn it is and automatically assigns the quest to the correct kid on each generation cycle.

---

## 🔗 Inverse linking

When a quest is set up as a rotation, ChoreQuest creates an **inverse link** between the two sides. If a parent edits the recurrence schedule on one side, the other side is automatically updated to cover the complementary days — so the quest is always assigned to exactly one kid per occurrence.

---

## 🤝 Quest trading

Beyond automatic rotation, kids can initiate a **trade** from the Calendar:

1. 👆 Kid A taps a pending assignment and selects **Trade**.
2. 🎯 They pick the sibling (Kid B) and the assignment they want in return.
3. 🔔 Kid B receives a real-time push notification.
4. ✅ If Kid B accepts, the `user_id` fields are swapped on both assignments instantly.
5. ❌ If Kid B declines or ignores it, the assignments stay as-is.

> ⚠️ Trades only work on `pending` assignments — you cannot trade a completed or verified assignment.

---

## 📅 Viewing rotation history

The Calendar shows each assignment with the assigned kid's avatar. Parents can scroll back through previous weeks to see the rotation history and confirm the alternation has been working correctly.
