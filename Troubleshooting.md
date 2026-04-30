# Troubleshooting

## Common issues

### Kid doesn't see yesterday's quest

By default, overdue assignments (past the due date) are hidden if the same quest was already completed today. This is intentional — the system assumes the kid caught up. If the parent needs to verify yesterday's separately, use the **Calendar → Verify** button on the pending assignment directly.

If a kid submits today's quest and there is still a pending one from yesterday for the same chore, an **overdue prompt** will appear asking whether to mark both done or just today's.

### Quest shows as pending but kid says they did it

1. Check the Calendar — the parent may not have verified it yet (status stuck at `completed`).
2. If the assignment is genuinely lost, the parent can use **Calendar → Verify** to award credit without the kid re-submitting.
3. Check the Audit Log (**Admin → Audit Log**) to see if a completion was recorded and then reversed.

### Streak reset unexpectedly

- Check if vacation mode was active on the missed day — if not, the streak correctly reset.
- Check if the monthly auto-freeze was already used earlier that month (only one per month).
- The Audit Log records streak changes with timestamps.

### XP not awarded after parent verifies

- Confirm the assignment status is `verified` (not just `completed`).
- Check if the kid's account was deleted or deactivated after the assignment was created.
- Look at the Audit Log for the verification event — it will show whether XP was awarded.

### Push notifications not arriving

- VAPID keys must be set in `.env` (see README).
- Push requires HTTPS — notifications will not work over plain HTTP.
- Check that the browser granted notification permission.
- Safari on iOS requires the app to be installed as a PWA (Add to Home Screen) before push notifications work.

### App is slow or unresponsive after update

The update overlay polls `/api/health` every 5 seconds to detect when the new container is ready. If the container takes more than 4 minutes 30 seconds to come up, the overlay shows a "please refresh" fallback. You can always refresh manually at any point.

### API key was deleted but still works

API keys are soft-deleted (marked inactive) in the database. If you are seeing an active key that was supposedly deleted, check the Audit Log for the deletion event. If needed, restart the container to clear any in-memory cache.

---

## Debug endpoints

These endpoints are available when the server is running and require admin auth:

| Path | Description |
|------|-------------|
| `GET /api/health` | Basic health check — returns `{"status":"ok","version":"..."}` |
| `GET /docs` | Swagger UI — full interactive API explorer |
| `GET /redoc` | ReDoc — alternate API documentation view |
| `GET /api/admin/audit-log` | Full audit log with filters |

---

## Database access

The SQLite database is at `./data/chores_os.db`. To inspect it directly:

```bash
docker exec -it chorequest sqlite3 /app/data/chores_os.db
```

Common queries:

```sql
-- Check assignment status for a kid today
SELECT a.id, c.title, a.status, a.completed_at, a.verified_at
FROM assignments a
JOIN chores c ON c.id = a.chore_id
WHERE a.user_id = <kid_id> AND a.due_date = date('now');

-- Check streak for a kid
SELECT id, username, streak_count, last_streak_date FROM users WHERE id = <kid_id>;
```

---

## Resetting test data

If you are running tests and need a clean state, the test suite uses an isolated SQLite database (`./data/test.db`) and never touches production data. Run:

```bash
./run-e2e.sh          # headless
./run-e2e.sh --ui     # Playwright visual mode
python3 -m pytest tests/unit/
```

To fully reset production data, stop the container, delete `./data/chores_os.db`, and restart. **This is irreversible.**
