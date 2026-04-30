# Parent Tools

## Calendar

The Calendar (**nav → Calendar**) shows a weekly view of all assignments across all kids. Each day lists the assignments with their current status and the assigned kid's avatar.

### Verifying a pending assignment

Parents can approve a quest directly from the Calendar without waiting for the kid to submit it:

1. Tap a pending assignment to open the detail panel.
2. Click **Verify** (shield icon).

This immediately moves the assignment from `pending` to `verified`, awards full XP (including event multiplier, pet XP, and streak credit), and sends the kid a notification. Useful for assignments the parent witnessed being done but the kid forgot to submit, or for catching up after a grace period.

### Removing an assignment

Click **Remove** (X icon) on any assignment in the Calendar to delete it. This permanently removes the assignment — the kid will not see it again.

### Override verify

If a completed assignment is awaiting parent verification and you want to reverse it (e.g., the photo was wrong), use **Uncomplete** on the kid's dashboard, then re-verify after the kid resubmits correctly.

---

## Bounty Board

The Bounty Board is for one-off tasks that aren't part of the regular quest schedule. Parents post a bounty with a title, description, and XP reward. Any kid can claim and complete a bounty for the posted XP — first come, first served (or parents can assign it to a specific kid).

---

## Treasure Shop

Parents create rewards (real-world prizes, screen time, special outings) with an XP cost. Kids browse the shop and spend their earned XP to redeem rewards. Parents see pending redemptions and mark them fulfilled.

---

## Wishlist → Rewards pipeline

Kids can add items to their **Wishlist**. Parents see the wishlist in the admin view and can convert a wish item directly into a Treasure Shop reward with one click, pre-filled with the kid's description.

---

## Audit Log

**Admin → Audit Log** records every significant action in the system: quest completions, XP awards, redemptions, user changes, API key use, and more. Each entry shows the timestamp, user, action type, and a detail string. Useful for resolving disputes ("I did do that chore!").

---

## User Management

**Admin → Users** lets admins:

- Promote/demote users between kid and parent roles.
- Reset a user's PIN.
- View each kid's XP, streak, rank, and last active date.
- Disable or delete accounts.

---

## Invite Codes

New users require an invite code to register (public self-registration is off by default). Generate single-use codes from **Admin → Invite Codes**. Codes expire after use and can be revoked before use.

---

## API Keys

**Admin → API Keys** — create keys for automation and integrations. Each key:

- Has a human-readable name.
- Can be scoped to `read`, `write`, and/or `admin` permissions.
- Authenticates as the creating admin via `X-API-Key: <key>` header.
- Never expires unless explicitly revoked.

Deleted keys are immediately inactive — they will not appear in the list or authenticate.

---

## Seasonal Events

**Admin → Events** — create time-limited XP multiplier events (e.g., "Summer Bonus Week: 2× XP"). While an event is active, all verified assignments award XP × the event multiplier. Events have a start and end date and can be toggled on/off manually.
