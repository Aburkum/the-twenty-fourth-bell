# Four-login production-faithful playtest — deployment contract

**Status:** Frontend staged; backend provisioning required. This is not the broken `gm-qa` harness. The app is a verbatim copy of the current production game, with only a separate title/banner, separate local storage/audio keys, nested-route audio paths and magic-link redirect, and one STRICT party selection rule.

**URL after merge/Pages deployment:** `https://aburkum.github.io/the-twenty-fourth-bell/four-seat-playtest/`

**Required exact isolated party name:** `Bellwether Four Seat Playtest 2026`

## Why the hard isolation matters

The main production app obtains the first visible row from `parties`. This playtest instead selects only the above exact name, and refuses to continue when absent or ambiguous. Merely specifying the name does NOT enforce authorization: Supabase RLS and database party membership remain essential. Do not put any secret key in the public HTML.

The existing `get_chapter`, `roll_day1_check`, `set_station`, `complete_day1` and shared-journal logic are intentionally unchanged. This clone MUST use four distinct Supabase Auth user IDs, each belonging to **only this test party** for the least ambiguous backend behavior. Do not reuse the four real family users if they already belong to production/test/beta parties, because server RPCs might resolve party membership by account ID without a party parameter.

## Server setup — authorized Supabase admin only

1. **Inspect before writing:** get the actual live schemas and RLS policies for `parties`, `players`, `party_flags`, `player_state`, `shared_journal`, `lantern_archive_state`, relevant functions and Auth allowed redirects. Pay special attention to party ownership, seat A/B/C/D assignment, `get_chapter` party derivation, and `set_station` behavior. Do NOT assume old repo SQL exactly matches current production.
2. **Provision four new email Auth users** with separate UUIDs, one per seat. They may use plus-address aliases that all deliver to Andrew's one mailbox IF his mail provider supports plus addressing; otherwise four real inboxes are required. Email addresses are not credentials by themselves: the users must be invited/allowed and sign in using separate magic links. No fabricated passwords, no service-role key in browser.
3. Create exactly one `parties` row named **Bellwether Four Seat Playtest 2026** with correct host/ownership metadata. Enable only the approved test party's `party_flags.preview_enabled` if chapter preview is needed. Do not change production flags.
4. Create exactly four `players` records scoped to the new party, each with its own Auth user UUID and `seat` A/B/C/D, names and classes Rogue, Wizard, Fighter, Cleric. Verify seat assignment and classes with actual schema, then inspect RLS.
5. Verify each test user can see exactly the named test party and their own private `player_state`, while shared party journal/Archive can be read by those four and no other players. Ensure no test identity is a member of a non-playtest party.
6. Allowlist the exact callback `https://aburkum.github.io/the-twenty-fourth-bell/four-seat-playtest/` in Supabase Auth Redirect URLs, while retaining production redirect.
7. Verify with real magic-link sign-in and the live page, not just SQL. Use distinct browser profiles/containers (or sign out between accounts) because all pages on the same origin share Supabase browser auth storage.
8. Perform all four personal Day 1 narratives, rolls, clue sharing and Archive station commits. The cabinet should open only after four distinct valid contributions, and no cross-user private data should be visible.
9. Before launch, verify production party and `players` rows are unchanged.

## Exact user workflow

- Open the playtest URL and sign in as Seat A's distinct email identity. Complete that character's Day 1 and assigned Flame.
- Sign out, open a different browser profile or sign in as Seat B, complete Wizard and Bell. Repeat Seat C/Fighter/Key, Seat D/Cleric/Snow. Use four different login identities and verify the shared result.
- No in-game reset control exists. Keep the finished state until Andrew approves the results.
- If all four magic links are delivered to one mailbox, open each link in the intended browser profile; do not simultaneously click links in one shared browser profile and expect four concurrent sessions.

## Controlled test-content reset (after playthrough, ONLY by authorized administrator)

**Never reset the real family game.** Take a database snapshot or record counts and primary keys before mutation. Determine live FK/revision relationships. Execute a transaction targeting the single playtest party UUID (looked up by exact name, verify uniqueness) and ONLY its child state:
- `player_state` for the four playtest player IDs and Day 1 (or all playtest days if explicitly approved)
- `shared_journal` records scoped to the playtest party
- `lantern_archive_state` and relevant station/revision records scoped to the playtest party
- Relevant per-user/story reveal acknowledgement state if later implemented.

Preserve Auth users, `players` memberships, seat/class assignments, `parties` row, `party_flags` and all other parties. If an event log is immutable, preserve it and distinguish historical from current state rather than assuming reset deletes history.

**Important:** Don't execute guessed DELETE statements. Inspect actual table structures, constraints, triggers and dependencies first; prepare a transaction with explicit party ID, preflight row counts and rollback plan. Confirm the real family party ID is different before any delete.

## Known limitations

- No test-party/backend data or Auth identities have been created by ChatGPT. No direct Supabase administration connection was available at authoring time.
- The copied production calendar still only exposes Day 1. This test validates the full four-seat Day 1, not Day 2, until chapter staging is complete.
- The current game code has a general RPC membership assumption; a distinct test-only identity per seat is safest and must be checked against live server functions.
- A public GitHub Pages route does not give anyone special database permissions. Authorization stays server-side.
