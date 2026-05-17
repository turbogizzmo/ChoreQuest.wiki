# 🔑 API Reference

ChoreQuest exposes a full REST API. Interactive docs are available at `/docs` (Swagger UI) and `/redoc` when the server is running.

---

## 🔐 Authentication

### 🌐 JWT (web sessions)
```
Authorization: Bearer <access_token>
```
Tokens are issued by `POST /api/auth/login` and refreshed by `POST /api/auth/refresh`. Access tokens expire after 15 minutes by default.

### 🤖 API Key (automation)
```
X-API-Key: <your-api-key>
```
Generate keys in **Admin → API Keys**. Keys authenticate as the creating admin and never expire unless revoked. Scope the key to `read`, `write`, or `admin` as needed.

---

## 📋 Core endpoints

### 🔓 Auth

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/auth/login` | Login with username + password |
| `POST` | `/api/auth/refresh` | Exchange refresh token for new access token |
| `POST` | `/api/auth/logout` | Revoke refresh token |
| `GET` | `/api/auth/me` | Current user profile |

### ⚔️ Chores (quests)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/chores` | List all chores |
| `POST` | `/api/chores` | Create a chore |
| `GET` | `/api/chores/{chore_id}` | Get a single chore |
| `PUT` | `/api/chores/{chore_id}` | Update a chore |
| `DELETE` | `/api/chores/{chore_id}` | Delete a chore |
| `GET` | `/api/chores/templates` | List quest templates |
| `GET` | `/api/chores/categories` | List categories |
| `POST` | `/api/chores/categories` | Create a category |

### 📅 Assignments

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/chores/{chore_id}/rules` | List assignment rules for a chore |
| `POST` | `/api/chores/{chore_id}/assign` | Assign a chore to a kid with a schedule |
| `PUT` | `/api/chores/rules/{rule_id}` | Update an assignment rule |
| `DELETE` | `/api/chores/rules/{rule_id}` | Remove an assignment rule |
| `POST` | `/api/chores/{chore_id}/complete` | Kid submits completion (optional `?kid_id=` for admin/parent on behalf of kid) |
| `POST` | `/api/chores/{chore_id}/verify` | Parent verifies a completed assignment (optional `?kid_id=`) |
| `POST` | `/api/chores/{chore_id}/uncomplete` | Revert completed → pending (optional `?kid_id=`) |
| `POST` | `/api/chores/{chore_id}/skip` | Skip a pending assignment (optional `?kid_id=`) |
| `POST` | `/api/chores/assignments/{assignment_id}/parent-verify` | Parent verifies a pending assignment directly (no kid submission required) |
| `POST` | `/api/chores/assignments/{assignment_id}/feedback` | Parent adds feedback note to an assignment |
| `DELETE` | `/api/calendar/assignments/{assignment_id}` | Remove an assignment |

### 📅 Calendar

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/calendar` | Weekly calendar view (all kids, all assignments) |
| `POST` | `/api/calendar/trade` | Propose a quest trade with a sibling |
| `POST` | `/api/calendar/trade/{notification_id}/accept` | Accept a trade proposal |
| `POST` | `/api/calendar/trade/{notification_id}/deny` | Deny a trade proposal |

### 🏹 Bounty Board

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/bounty` | List active bounties |
| `GET` | `/api/bounty/claims` | List bounty claims (parents see all; kids see own) |
| `POST` | `/api/bounty/{chore_id}/claim` | Kid claims a bounty |
| `POST` | `/api/bounty/{chore_id}/complete` | Kid submits bounty completion (photo optional) |
| `DELETE` | `/api/bounty/{chore_id}/claim` | Kid abandons a claim |
| `POST` | `/api/bounty/claims/{claim_id}/verify` | Parent approves a bounty claim, awards XP |
| `POST` | `/api/bounty/claims/{claim_id}/reject` | Parent rejects a bounty claim |
| `POST` | `/api/bounty/reset-claims` | Reset daily bounty claims (runs automatically at midnight) |

### 📊 Stats

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/stats/me` | Current user's XP, streak, rank, pet, achievements |
| `GET` | `/api/stats/kids` | All kids' stats (parent) |
| `GET` | `/api/stats/party` | Party page stats (all kids) |
| `GET` | `/api/stats/family` | Family summary (parent) |
| `GET` | `/api/stats/family/{kid_id}` | Single kid detail (parent) |
| `GET` | `/api/stats/leaderboard` | Weekly XP leaderboard |
| `GET` | `/api/stats/achievements/all` | All achievement definitions |
| `GET` | `/api/stats/{user_id}` | Another user's public stats |
| `GET` | `/api/stats/history/{user_id}` | XP history for charts |
| `GET` | `/api/stats/achievements/{achievement_id}/badge` | Download SVG achievement badge |

### 🎰 Spin Wheel

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/spin/availability` | Check if kid can spin (available spins, reason, last result) |
| `POST` | `/api/spin/spin` | Execute a spin — awards random XP from wheel segments |

### 🏪 Rewards & Shop

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/rewards` | List treasure shop rewards |
| `POST` | `/api/rewards` | Create a reward (parent) |
| `PUT` | `/api/rewards/{reward_id}` | Update a reward (parent) |
| `DELETE` | `/api/rewards/{reward_id}` | Soft-delete a reward (parent) |
| `POST` | `/api/rewards/{reward_id}/redeem` | Kid redeems a reward (XP deducted immediately) |
| `GET` | `/api/rewards/redemptions` | List redemptions (parents see all; kids see own) |
| `POST` | `/api/rewards/redemptions/{id}/fulfill` | Parent marks redemption fulfilled |
| `POST` | `/api/rewards/redemptions/{id}/approve` | Approve a pending redemption |
| `POST` | `/api/rewards/redemptions/{id}/deny` | Deny and refund a redemption |

### 📋 Wishlist

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/wishlist` | Kid's wishlist items |
| `POST` | `/api/wishlist` | Add a wishlist item |
| `PUT` | `/api/wishlist/{item_id}` | Update a wishlist item |
| `DELETE` | `/api/wishlist/{item_id}` | Remove a wishlist item |
| `POST` | `/api/wishlist/{item_id}/convert` | Parent converts wishlist item into a reward |

### 🏖️ Vacation

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/vacation` | List vacation periods |
| `POST` | `/api/vacation` | Create a vacation (auto-skips assignments in range) |
| `PATCH` | `/api/vacation/{vacation_id}` | Trim vacation end date (early return) |
| `DELETE` | `/api/vacation/{vacation_id}` | Cancel vacation (restores skipped assignments) |

### 🎉 Seasonal Events

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/events` | List events |
| `POST` | `/api/events` | Create an XP multiplier event (parent) |
| `PUT` | `/api/events/{event_id}` | Update an event |
| `POST` | `/api/events/{event_id}/end` | End an active event early |
| `DELETE` | `/api/events/{event_id}` | Delete an event |

### ⭐ Points

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/points` | List point transactions for current user |

### 🔔 Notifications

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/notifications` | List notifications for current user |
| `POST` | `/api/notifications/{id}/read` | Mark notification read |
| `POST` | `/api/notifications/read-all` | Mark all read |

### ⚙️ Settings

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/settings` | Get family settings |
| `PUT` | `/api/settings` | Update family settings (parent) |

### 🛡️ Admin

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/admin/api-keys` | List API keys |
| `POST` | `/api/admin/api-keys` | Create an API key |
| `DELETE` | `/api/admin/api-keys/{id}` | Revoke an API key |
| `GET` | `/api/admin/invite-codes` | List invite codes |
| `POST` | `/api/admin/invite-codes` | Generate invite code |
| `DELETE` | `/api/admin/invite-codes/{id}` | Revoke invite code |
| `GET` | `/api/admin/audit-log` | Paginated audit log |

### 📺 Public dashboard (no auth)

```
GET /api/public/dashboard?token=<share-token>
```

Returns the family leaderboard and recent activity. Generate the share token in **Settings → Family Dashboard**. Add `?kiosk=1` for full-screen wall-display mode.

---

## 📝 Notes

- ⏰ All timestamps are ISO 8601 with UTC `Z` suffix: `2025-04-29T14:32:00Z`
- 📄 Paginated endpoints accept `?limit=` and `?offset=` query params
- ❌ Errors return `{"detail": "message"}` with an appropriate HTTP status code

---

## 💡 Examples

### Complete a quest via API key

```bash
# Complete chore ID 5 for kid ID 3 (admin/parent acting on behalf of a kid)
curl -X POST "https://your-host/api/chores/5/complete?kid_id=3" \
  -H "X-API-Key: your-key"
```

### Parent-verify a pending assignment directly

```bash
# Verify assignment ID 42 without the kid having submitted it first
curl -X POST https://your-host/api/chores/assignments/42/parent-verify \
  -H "X-API-Key: your-key"
```

Returns the updated assignment with `"status": "verified"`.

### Get leaderboard

```bash
curl https://your-host/api/stats/leaderboard \
  -H "X-API-Key: your-key"
```

### Check spin availability

```bash
curl https://your-host/api/spin/availability \
  -H "Authorization: Bearer <token>"
```
