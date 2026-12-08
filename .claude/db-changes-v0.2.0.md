# DB changes needed for proto v0.2.0 (issues #1, #2, #3, #5)

For the owner to apply in `../infra/db` (dbmate migrations, `-- migrate:up` / `-- migrate:down`). Compiled by
Claude on 2026-12-08 from `../infra/db/schema.sql` and the v0.2.0 proto plan (`.claude/issues-economy.md`).
The SQL below is a sketch: **not run against Postgres** (no local instance), so check it before use. Keep the
infra function conventions (`TABLE(error_number, error_message, …)`, `0, 'ok'`, exceptions -> `1, SQLERRM`).

## Summary
| # | Area | Change | Why |
|---|---|---|---|
| 1 | economy_players | add `community_id` (FK community, NOT NULL) + `UNIQUE (id, community_id)` | player is per community (#2) |
| 2 | economy_connections | add `community_id`, composite FK to players, unique per (community, platform, user) instead of globally | one platform account can be in several communities |
| 3 | economy_transactions | nothing required (community via `player_id`); optional `community_id` copy | `TransactionRecord.community_id` |
| 4 | economy_connection_codes | nothing required (community via `requesting_player_id`) | AddConnection takes the community from the code |
| 5 | functions | new `add_economy_player`; optional `transfer_balance` | AddNewUser, PayUser |
| 6 | enums | new `moderation_action`, `action_outcome` | ReportActionResult (#5) |
| 7 | moderation_action_results | new table, PK `(log_id, action)` | one report per action, upsert on retry |
| 8 | moderation_logs | optional `required_actions moderation_action[]` | validate reports, audit if the ruleset changes |
| – | breaking_reactions | none: `duration_sec` already exists | #3 duration source |
| – | punishment_type | none: `kick` already exists | ACTION_KICK |
| – | `../infra/CLAUDE.md` | "Schema domains" -> Economy text says one cross-platform player; now per community | docs |

## 1–2. Economy per community
Existing rows: `economy_players` has no community, so either empty the economy tables first (dev data only) or
backfill by hand before `SET NOT NULL`. Decide before writing the migration.

```sql
ALTER TABLE economy_players
    ADD COLUMN community_id uuid NOT NULL REFERENCES community(id) ON DELETE CASCADE,
    ADD CONSTRAINT economy_players_id_community_key UNIQUE (id, community_id);

ALTER TABLE economy_connections
    ADD COLUMN community_id uuid NOT NULL,
    ADD CONSTRAINT economy_connections_player_community_fkey
        FOREIGN KEY (player_id, community_id) REFERENCES economy_players(id, community_id) ON DELETE CASCADE,
    DROP CONSTRAINT economy_connections_platform_platform_user_id_key,
    ADD CONSTRAINT economy_connections_community_platform_user_key
        UNIQUE (community_id, platform, platform_user_id);
-- keep UNIQUE (player_id, platform) and idx_connections_platform (DM lookup across communities)
```
Why `community_id` is copied onto connections: a UNIQUE constraint can't span two tables; the composite FK
keeps the copy equal to the player's community.

`economy_players.last_daily_reward` stays where it is (owner decision), so the cooldown becomes per community.

## 3–4. Transactions and connection codes
- `economy_transactions`: `TransactionRecord.community_id` = join on `economy_players`. Add a column only if
  listing across communities gets slow (KISS for Phase 1).
- PayUser: sender and receiver must be in the same community. Enforce in the API or in a `transfer_balance`
  function (two ledger rows + two balance updates in one transaction, error if balance too low or communities
  differ).
- `economy_connection_codes`: community = `requesting_player_id`'s community; no change.
  `requesting_player_id` is nullable today; a code without a player can't be redeemed in a community, so
  consider `SET NOT NULL`.

## 5. New function (AddNewUser)
```sql
-- add_economy_player(p_community_id uuid, p_platform platform_type, p_platform_user_id varchar)
--   RETURNS TABLE(error_number int, error_message text, player_id uuid)
-- insert economy_players(community_id) + economy_connections(player_id, community_id, platform, platform_user_id);
-- unique violation on economy_connections_community_platform_user_key -> "already in community" (API: ALREADY_EXISTS)
```

## 6–7. Action reports (#5)
```sql
CREATE TYPE moderation_action AS ENUM ('delete_message', 'warn', 'timed_ban', 'perma_ban', 'kick');
CREATE TYPE action_outcome AS ENUM (
    'applied', 'failed_missing_permissions', 'failed_role_hierarchy', 'failed_user_unreachable', 'failed_other');

CREATE TABLE moderation_action_results (
    log_id uuid NOT NULL REFERENCES moderation_logs(id) ON DELETE CASCADE,
    action moderation_action NOT NULL,
    outcome action_outcome NOT NULL,
    detail text CHECK (detail IS NULL OR length(detail) <= 1000),
    reported_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (log_id, action)
);
-- upsert: INSERT ... ON CONFLICT (log_id, action) DO UPDATE SET outcome = EXCLUDED.outcome,
--         detail = EXCLUDED.detail, reported_at = now();
```
- Proto -> DB mapping (API): `ACTION_DELETE_MESSAGE` -> `delete_message` (DB `message_reaction` 'delete'),
  `ACTION_WARN_USER` -> `warn`, `ACTION_TEMP_BAN` -> `timed_ban`, `ACTION_PERMA_BAN` -> `perma_ban`,
  `ACTION_KICK` -> `kick`. `ACTION_UNSPECIFIED`/`ACTION_NONE` and `ACTION_OUTCOME_UNSPECIFIED` are rejected
  (INVALID_ARGUMENT), so they get no DB value.
- Why a separate `moderation_action` enum: `message_reaction` and `punishment_type` split message and user
  actions, but one report row names one action of either kind.
- Dashboard "needs attention": logs with a failed outcome, and logs whose required actions have no result row
  (pending / bot never reported).

## 8. Optional: snapshot required actions on the log
`moderation_logs` only has `breaking_reaction_id` (`ON DELETE SET NULL`), so after a ruleset is edited or deleted
the API can't tell which actions a log required. `ALTER TABLE moderation_logs ADD COLUMN required_actions
moderation_action[] NOT NULL DEFAULT '{}';`, filled when CheckMessage logs the offence, lets ReportActionResult
check "action was required for this log" and keeps the audit correct.

## Not in this release
- #4 escalation ladder (e.g. `strike_threshold -> punishment` per ruleset): deferred.
- Per-community starting balance (currently `balance DEFAULT 0`).
