# 🛡️ Parent Tools

---

## 📅 Calendar

![Calendar](screenshots/calendar.png)

The Calendar (**nav → Calendar**) shows a weekly view of all assignments across all kids. Each day lists the assignments with their current status and the assigned kid's avatar.

### ✅ Verifying a pending assignment

Parents can approve a quest directly from the Calendar without waiting for the kid to submit it:

1. Tap a pending assignment to open the detail panel.
2. Click **🛡️ Verify** (shield icon).

This immediately moves the assignment from `pending` to `verified`, awards full XP (including event multiplier, pet XP, and streak credit), and sends the kid a notification. Useful for assignments the parent witnessed but the kid forgot to submit, or for catching up after a grace period.

### 🗑️ Removing an assignment

Click **✕ Remove** on any assignment in the Calendar to delete it. This permanently removes the assignment — the kid will not see it again.

### ↩️ Uncomplete / re-verify

If a completed assignment needs to be reversed (e.g., wrong photo), use **Uncomplete** on the kid's dashboard, then re-verify after the kid resubmits correctly.

---

## 📋 Bounty Board

The Bounty Board is for one-off tasks outside the regular quest schedule. Parents post a bounty with a title, description, and XP reward. Any kid can claim it — first come, first served — or parents can assign it to a specific kid.

### 📋 Posting a bounty

When creating a bounty, parents can set:

- **Requires photo proof** — kid must attach an image when submitting completion.
- **Max completions per day** — how many times the bounty can be completed in a single day (default: 1). Set this to 2 or 3 for tasks that naturally repeat, like refilling a pet's water bowl. Each completion requires its own parent verification before the kid can claim again.

### 🔄 Claim → Complete → Verify flow

1. Kid taps **Accept Bounty** on the board.
2. Kid completes the task and taps **Submit** (attaches photo if required, optionally adds a note).
3. Parent sees the pending claim in **Pending Verifications** on the home dashboard alongside regular chore submissions — with date label, submission time, kid note, and photo proof.
4. Parent taps **Approve** or **Reject** inline.
   - **Approve** → XP is awarded, claim is verified. If `max_completions_per_day > 1` and the kid hasn't hit the daily cap, the bounty resets to claimable so they can do it again.
   - **Reject** → claim is returned to unclaimed, kid can try again.

### 🚶 Abandoning a claim

A kid can abandon a claim they accepted but haven't completed yet. The bounty returns to the board and another kid (or the same kid) can claim it again.

---

## 🏪 Treasure Shop

Parents create rewards (screen time, outings, prizes) with an XP cost. Kids browse the shop and spend their earned XP to redeem.

Redemptions are **auto-approved** — XP is deducted immediately when a kid redeems. Parents don't need to approve the spend; instead, they fulfill the reward in the real world and then mark it as **Fulfilled** from the Inventory view. This separates "approved the XP spend" from "actually handed it out."

Parents and kids both receive a notification when a redemption is fulfilled.

---

## 📝 Wishlist → Rewards pipeline

Kids add items to their **Wishlist**. Parents can see the wishlist and convert a wish item directly into a Treasure Shop reward with one click — pre-filled with the kid's own description.

---

## 📊 Audit Log

**Admin → Audit Log** records every significant action: quest completions, XP awards, redemptions, user changes, API key usage, and more. Each entry shows the timestamp, user, action type, and a detail string. Great for resolving disputes ("I *did* do that chore! 😤").

---

## 👥 User Management

**Admin → Users** lets admins:

- 🔼 Promote/demote users between kid and parent roles.
- 🔑 Reset a user's PIN.
- 📈 View each kid's XP, streak, rank, and last active date.
- 🚫 Disable or delete accounts.

---

## 🎟️ Invite Codes

New users require an invite code to register (public self-registration is off by default). Generate single-use codes from **Admin → Invite Codes**. Codes expire after use and can be revoked before use.

---

## 🔑 API Keys

**Admin → API Keys** — create keys for automation and integrations. Each key:

- 🏷️ Has a human-readable name.
- 🔒 Can be scoped to `read`, `write`, and/or `admin` permissions.
- 🤖 Authenticates as the creating admin via `X-API-Key: <key>` header.
- ♾️ Never expires unless explicitly revoked.

Deleted keys are immediately inactive — they will not appear in the list or authenticate.

---

## 🎉 Seasonal Events

**Admin → Events** — create time-limited XP multiplier events (e.g., "Summer Bonus Week: 2× XP ☀️"). While an event is active, all verified assignments award XP × the event multiplier. Events have a start/end date and can be toggled on/off manually.
