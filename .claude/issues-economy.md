# Open issues #1–#5 (target fields, per-community economy, CheckMessage actions, action reports)

## Contribution log
- 2026-12-01: Claude read issues #1 (`target_` prefix) and #2 (balance per community) with gh, compared them
  with economy.proto, game.proto and `../infra/db/schema.sql`, and proposed a plan. The owner answered the open
  questions. Claude compile-checked a sketch of GetBalance/PayUser/DailyReward in the scratchpad.
- 2026-12-01: owner decided the economy player is per community and opened #3 (temp-ban duration) and #4
  (remaining strikes). Claude checked them against `breaking_reactions`, `get_current_strikes`, moderation.proto.
- 2026-12-01: Claude read #5 (ReportActionResult RPC), checked it against `moderation_logs` and the DB enums,
  and added review notes (enum prefixes, per-action outcomes, ctx convention).
- 2026-12-02: owner decided: #5 per action + report all outcomes, add ACTION_KICK, defer #4, repeated
  `actions_required`, AddConnection caller = redeemer. Claude wrote the final change plan below and verified it
  by applying it to a scratchpad copy of the protos: protoc and ts-proto (api's plugin) both succeed. The repo
  protos are unchanged; the owner makes the edits.
- 2026-12-02: reviewed the owner's first edit pass (git diff + protoc). Compile error: game.proto
  `target_platform` has no field number (rest compiles once patched in a scratch copy). Review points given in
  chat: `// reserved` comments don't reserve (need `reserved N; reserved "name";` and the field removed);
  `ActionOutcome` values written as `_APPLIED` etc. (Claude's shorthand in the plan was taken literally; need the
  full `ACTION_OUTCOME_` prefix); `communtiy_id` typo; GetBalanceRequest missing `target_platform = 4`;
  AddNewUserRequest `community_id` not `optional`; README describes ctx as the caller (contradicts the
  "context of the event" rule) and says ReportActionResponse; missing final newlines.
- 2026-12-08: second review: protoc + ts-proto OK, reserved/typo/target_platform/newlines fixed. Left: ActionOutcome
  values use `ACTION_` instead of `ACTION_OUTCOME_` prefix; CreateGameRequest lacks `reserved "creator_player_id"`;
  README still says ReportActionResponse; two unplanned `optional` changes in moderation.proto (separate commit).
  Claude compiled the DB changes for v0.2.0 into `.claude/db-changes-v0.2.0.md` (SQL sketches, not run).
- 2026-12-08: third review: all points fixed; protoc + ts-proto OK. Claude proposed 6 commits (#1+#2 combined,
  since they change the same lines) and the `v0.2.0` tag message in chat.
- 2026-12-08: owner pushed main + `v0.2.0`. Claude checked with gh: release run 48070740614 succeeded, notes
  equal the tag message, no assets, tag points at origin/main (a82c6c2); #1, #2, #3, #5 closed, #4 open
  (deferred). Downloaded tar.gz holds README + 5 protos under `proto-0.2.0/` and compiles with protoc.
- 2026-12-08: with the owner's go-ahead, Claude updated CLAUDE.md: ctx/target, per-community, reserved and enum
  prefix conventions in Layout; notes file pointers; roadmap (v0.2.0, #4 deferred, infra/api follow-ups).

## Decisions (owner)
- The caller is always `ctx`. Any other user is `target_user_fk` (platform ID; the bot only knows the mention's
  platform ID) plus `optional common.Platform target_platform` (defaults to `ctx.platform`).
- Fields that duplicate the caller are dropped (reserved).
- Economy player is per community: an `economy_players` row belongs to one community, so `player_id` is
  community-specific; account links hang off that player, so they are per community too.
- Community scope: `optional string community_id` on every economy RPC; unset from a server -> community of
  `ctx.server_fk`; GetBalance unset from a DM -> all communities, other RPCs unset from a DM -> INVALID_ARGUMENT.
  `community_id` set but user not in it -> NOT_FOUND.
- AddNewUser joins the caller to a community's economy; only when not in it yet (ALREADY_EXISTS otherwise).
  Existing accounts join via GenerateConnectionCode/AddConnection. AddConnection's caller is the redeemer.
- Daily reward: `last_daily_reward` stays on `economy_players` (per community with the player); feature may be
  left out of Phase 1.
- CheckMessage returns all actions (`repeated actions_required`); bots report one outcome per action, every
  outcome including APPLIED. `ACTION_KICK = 6` added.
- #4 deferred (needs an escalation ladder in the DB). Bots treat TEMP_BAN/PERMA_BAN as the public case.
- Removed fields use `reserved` (number + name) during 0.x; renumber when cutting `v1.0.0`.
  New fields get new numbers when the meaning changes (internal UUID -> platform ID).
- Release: `v0.2.0` (breaking, 0.x -> minor bump; package stays `v1`).

## Final change plan
### common.proto
- `ActionType`: append `ACTION_KICK = 6`.

### economy.proto (#1, #2)
| Message | Reserve | Add |
|---|---|---|
| AddNewUserRequest | 2 `platform_user_id` | `optional string community_id = 3` |
| GetBalanceRequest | 2 `player_id` | `optional string target_user_fk = 3`, `optional common.Platform target_platform = 4`, `optional string community_id = 5` |
| CommunityBalance (new) | | `string community_id = 1`, `string player_id = 2`, `int64 balance = 3` |
| GetBalanceResponse | 1 `player_id`, 2 `balance` | `repeated CommunityBalance balances = 3` |
| PayUserRequest | 2 `sender_id`, 3 `receiver_id` | `string target_user_fk = 5`, `optional common.Platform target_platform = 6`, `optional string community_id = 7` |
| ProcessDailyRewardRequest | 2 `player_id` | `optional string community_id = 3` |
| GenerateConnectionCodeRequest | 2 `source_player_id` | `optional string community_id = 5` |
| AddConnectionRequest | 2 `source_player_id`, 4 `target_platform_user_id`, 5 `target_platform` | (community comes from the code) |
| TransactionRecord | | `string community_id = 7` |
| ListTransactionsRequest | 2 `player_id` | `optional string target_user_fk = 5`, `optional common.Platform target_platform = 6`, `optional string community_id = 7` |
Unchanged: AddNewUserResponse, PayUserResponse, ProcessDailyRewardResponse, GenerateConnectionCodeResponse,
AddConnectionResponse, ListTransactionsResponse.

### game.proto (#1, #2)
| Message | Reserve | Add |
|---|---|---|
| CreateGameRequest | 2 `creator_player_id` | `optional string community_id = 5`, `optional string target_user_fk = 6` (direct challenge), `optional common.Platform target_platform = 7` |
| MakeMoveRequest | 3 `player_id` | |
Response `*_id` fields (turn, winner, players) are internal output IDs: unchanged.

### moderation.proto (#3, #5)
- CheckMessageResponse: reserve 2 `action_required`; add `repeated common.ActionType actions_required = 8`,
  `int32 action_duration_sec = 9` (0 unless ACTION_TEMP_BAN; from `breaking_reactions.duration_sec`).
  Empty `actions_required` = no action, so `ACTION_NONE` becomes unused (keep it; remove at v1.0.0).
- New `enum ActionOutcome`: `ACTION_OUTCOME_UNSPECIFIED = 0`, `_APPLIED = 1`, `_FAILED_MISSING_PERMISSIONS = 2`,
  `_FAILED_ROLE_HIERARCHY = 3`, `_FAILED_USER_UNREACHABLE = 4`, `_FAILED_OTHER = 5` (prefixed: enum values are
  package-scoped).
- New `ReportActionResultRequest`: `common.CallerContext ctx = 1`, `string log_id = 2`,
  `common.ActionType action = 3`, `ActionOutcome outcome = 4`, `optional string detail = 5`.
- New empty `ReportActionResultResponse`.
- ctx convention (document in README): ctx = platform context of the event; CheckMessage and ReportActionResult
  both use the moderated message's context.

### services.proto (#5)
- `ModerationService`: `rpc ReportActionResult (moderation.ReportActionResultRequest) returns (moderation.ReportActionResultResponse);`

## Api-side validation notes (for the api repo)
- ReportActionResult: log's platform/server_fk must match ctx; `action` must be one CheckMessage returned for that
  log; `detail` length-capped; same (log_id, action) reported twice = upsert.
- `target_user_fk` given without being in the community -> NOT_FOUND.

## Deferred / later
- #4 `strikes_remaining` vs `is_final_warning`, once the DB has an escalation ladder.
- `RuleConfig` has no reaction fields (punishment, duration, strike weight, expiry), so the dashboard can't set
  the duration #3 returns. Add when rulesets are edited via the API.

## Cross-repo dependencies (owner)
- `../infra/db`: `economy_players.community_id` (FK `community`); `economy_connections` unique per community;
  connection codes scoped to a community; `community_id` on transactions (or via player). For #5:
  `action_outcome` enum + `moderation_action_results(log_id, action, outcome, detail, reported_at)`, unique
  (log_id, action).
- `../services/api`: codegen script compiles only the first .proto (still open); bump pin to `0.2`.

## Next steps
1. [x] Owner edits the protos per the plan above; Claude reviews with protoc + ts-proto codegen.
2. [x] Commits (Closes #N each):
   - `refactor(proto)!: prefix target user fields and drop caller duplicates` (#1): economy.proto, game.proto
   - `feat(proto)!: scope economy to communities` (#2): economy.proto, game.proto
   - `feat(proto)!: list all actions and temp-ban duration in CheckMessageResponse` (#3): common.proto, moderation.proto
   - `feat(proto): add ReportActionResult for moderation action outcomes` (#5): moderation.proto, services.proto, README.md
   #1 and #2 touch the same messages: edit in that order and commit between, or one commit closing both.
3. [x] Tag `v0.2.0` (annotated; notes list #1, #2, #3, #5 and the breaking changes).
4. [ ] Comment on #4 that it's deferred (owner, or Claude with permission).
