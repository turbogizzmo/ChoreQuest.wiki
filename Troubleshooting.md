# 🔧 Troubleshooting

---

## ❓ Common issues

### 😕 Kid doesn't see yesterday's quest

By default, overdue assignments are hidden if the same quest was already completed today. This is intentional — the system assumes the kid caught up. If yesterday's still needs to be verified, the parent can use **Calendar → 🛡️ Verify** directly on the pending assignment.

If a kid submits today's quest and there's a pending one from yesterday for the same chore, an **overdue prompt** appears asking whether to mark both done or just today's.

### ❓ Quest shows pending but kid says they did it

1. Check the Calendar — the parent may not have verified it yet (status stuck at `completed`).
2. The parent can use **Calendar → 🛡️ Verify** to award credit without the kid re-submitting.
3. Check the **Audit Log** (**Admin → Audit Log**) to see if a completion was recorded and then reversed.

### 💔 Streak reset unexpectedly

- Check if vacation mode was active on the missed day — if not, the streak correctly reset.
- Check if the monthly auto-freeze ❄️ was already used earlier this month (only one per calendar month).
- The Audit Log records streak changes with timestamps.

### ⭐ XP not awarded after parent verifies

- Confirm the assignment status is `verified` (not just `completed`).
- Check if the kid's account was deactivated after the assignment was created.
- Check the Audit Log for the verification event — it will show whether XP was awarded.

### 🔔 Push notifications not arriving

- VAPID keys must be set in `.env` — see the [README](https://github.com/turbogizzmo/ChoreQuest/blob/main/README.md#-push-notifications).
- Push requires **HTTPS** — notifications will not work over plain HTTP.
- Confirm the browser granted notification permission.
- 🍎 Safari on iOS requires the app to be installed as a PWA (**Share → Add to Home Screen**) before push works.

### ⏳ App slow after update

The update overlay polls `/api/health` every 5 seconds to detect when the new container is ready. If the container takes more than 4 minutes 30 seconds to come up, a "please refresh" fallback appears. You can always refresh manually at any point.

### 🔑 API key was deleted but still authenticates

API keys are soft-deleted (marked inactive). Check the Audit Log for the deletion event timestamp. If needed, restart the container to clear any in-memory state.

---

## 🛠️ Debug endpoints

These require admin auth:

| Path | Description |
|------|-------------|
| `GET /api/health` | Returns `{"status":"ok","version":"..."}` |
| `GET /docs` | Swagger UI — interactive API explorer |
| `GET /redoc` | ReDoc — alternate API docs |
| `GET /api/admin/audit-log` | Full audit log with filters |

---

## 🗄️ Database access

The SQLite database is at `./data/chores_os.db`. To inspect it directly:

```bash
docker exec -it chorequest sqlite3 /app/data/chores_os.db
```

Useful queries:

```sql
-- Check assignment status for a kid today
SELECT a.id, c.title, a.status, a.completed_at, a.verified_at
FROM assignments a
JOIN chores c ON c.id = a.chore_id
WHERE a.user_id = <kid_id> AND a.due_date = date('now');

-- Check a kid's current streak
SELECT id, username, streak_count, last_streak_date FROM users WHERE id = <kid_id>;
```

---

## 🧪 Running tests

```bash
./run-e2e.sh           # all E2E tests headless
./run-e2e.sh --ui      # Playwright visual mode
./run-e2e.sh --report  # HTML report from last run
python3 -m pytest tests/unit/
```

Tests use an isolated environment — production data is never touched.

---

## ⚠️ Full data reset

To completely wipe and start fresh: stop the container, delete `./data/chores_os.db`, and restart. **This is irreversible — back up first.**

```bash
docker-compose down
cp ./data/chores_os.db ./data/chores_os.db.bak
rm ./data/chores_os.db
docker-compose up -d
```
