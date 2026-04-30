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
| `GET` | `/api/chores/` | List all chores |
| `POST` | `/api/chores/` | Create a chore |
| `GET` | `/api/chores/{id}` | Get a single chore |
| `PUT` | `/api/chores/{id}` | Update a chore |
| `DELETE` | `/api/chores/{id}` | Delete a chore |

### 📅 Assignments

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/chores/assignments` | List assignments (filter by date, user, status) |
| `POST` | `/api/chores/assignments/{id}/complete` | Kid submits completion |
| `POST` | `/api/chores/assignments/{id}/verify` | Parent verifies a completed assignment |
| `POST` | `/api/chores/assignments/{id}/parent-verify` | Parent verifies pending directly (pending → verified) |
| `POST` | `/api/chores/assignments/{id}/uncomplete` | Revert completed → pending |
| `DELETE` | `/api/chores/assignments/{id}` | Remove an assignment |
| `POST` | `/api/chores/generate` | Trigger assignment generation for a date range |

### 👥 Users

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/users/` | List all users (admin) |
| `GET` | `/api/users/{id}` | Get a user profile |
| `PUT` | `/api/users/{id}` | Update a user |
| `DELETE` | `/api/users/{id}` | Delete a user (admin) |
| `GET` | `/api/users/{id}/stats` | XP, streak, rank, quest counts |

### ⭐ XP & Points

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/points/` | List point transactions |
| `GET` | `/api/points/leaderboard` | Weekly XP rankings |

### 🏪 Rewards & Shop

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/rewards/` | List treasure shop rewards |
| `POST` | `/api/rewards/` | Create a reward (parent) |
| `POST` | `/api/rewards/{id}/redeem` | Kid redeems a reward |
| `GET` | `/api/rewards/redemptions` | List pending redemptions (parent) |
| `POST` | `/api/rewards/redemptions/{id}/fulfill` | Mark redemption fulfilled |

### 🔔 Notifications

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/notifications/` | List notifications for current user |
| `POST` | `/api/notifications/{id}/read` | Mark notification read |
| `POST` | `/api/notifications/read-all` | Mark all read |

### ⚙️ Settings

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/settings/` | Get family settings |
| `PUT` | `/api/settings/` | Update family settings (parent) |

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
curl -X POST https://your-host/api/chores/assignments/42/complete \
  -H "X-API-Key: your-key" \
  -H "Content-Type: application/json" \
  -d '{"notes": "Done before dinner"}'
```

### Parent-verify a pending assignment

```bash
curl -X POST https://your-host/api/chores/assignments/42/parent-verify \
  -H "X-API-Key: your-key"
```

Returns the updated assignment with `"status": "verified"`.

### Get leaderboard

```bash
curl https://your-host/api/points/leaderboard \
  -H "X-API-Key: your-key"
```
