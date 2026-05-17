# 📅 Assignment System

![Calendar](screenshots/calendar.png)

Assignments are the scheduled instances of a quest (chore) for a specific kid on a specific day. This page explains how they are created, managed, and resolved.

---

## ⚙️ How assignments are generated

Each chore has a **recurrence schedule** — a set of days of the week on which it is active for each assigned kid. A background job runs daily at the configured `DAILY_RESET_HOUR` (default midnight UTC) and creates assignments for the upcoming day based on these schedules.

Assignments can also be generated on-demand when a parent opens the Calendar — the calendar view calls the generation endpoint to ensure all days in the visible week are covered.

---

## 📊 Assignment statuses

| Status | Meaning |
|--------|---------|
| ⏳ `pending` | Created, not yet submitted by the kid |
| ✅ `completed` | Kid submitted completion (photo proof optional) |
| 🛡️ `verified` | Parent confirmed the completion — XP awarded |
| ⏭️ `skipped` | Skipped (e.g., vacation mode, parent override) |

> 💡 XP is awarded when an assignment moves to `verified`. Kids do not earn XP for `completed` alone — a parent must verify.

---

## ⏱️ Grace period

The grace period (set in **Settings**) is the number of days after the due date that a kid can still submit a past assignment. For example, with a 1-day grace period, a quest due Monday can still be submitted on Tuesday.

Past-due assignments within the grace period appear in the kid's **Overdue** section on their dashboard.

---

## 🚨 Overdue prompt

When a kid submits a quest for today and there is a pending assignment for the **same quest** from a previous day, ChoreQuest shows a prompt:

- ✅ **Yes — mark both done** — submits the overdue assignment and today's assignment together.
- 📅 **Just today** — submits only today's; the overdue one stays pending.
- ❌ **Cancel** — does nothing.

This ensures kids don't silently accumulate missed quests.

---

## 🏖️ Auto-skip on vacation

When vacation mode is active for a kid (or family-wide), the daily reset marks that day's assignments as `skipped` rather than `pending`. Streaks are preserved automatically. See [Streaks & Vacation](Streaks-and-Vacation) for details.

---

## 🛡️ Parent override

Parents can remove (delete) an assignment from the Calendar, or **verify a pending assignment without the kid submitting first**. Both actions are available in the day-detail panel on the Calendar page. Useful when the parent witnessed the chore being done but the kid forgot to submit.

---

## 🔁 Multiple completions per day

Some chores make sense to do more than once a day — refilling a pet's water bowl, taking out trash, etc. Setting **Max completions per day** (default: 1) on a chore changes how the assignment behaves:

- The assignment stays `pending` after each completion until it has been submitted the full number of times.
- The kid's button shows progress: **Complete (1/3)**, **Complete (2/3)**, etc.
- XP is scaled to the number of completions: a 10 XP chore set to 3 completions awards 30 XP when fully verified.
- A parent must verify the assignment (which covers all completions at once) before XP is awarded.

This setting is also available on Bounty Board chores — see [Parent Tools → Bounty Board](Parent-Tools#-bounty-board).

---

## 🔄 Quest trading

Kids can propose swapping a pending assignment with a sibling from the Calendar. The sibling receives a real-time notification and can accept or decline. Accepted trades reassign the `user_id` on both assignments. See [Rotation System](Rotation-System) for more on trading mechanics.
