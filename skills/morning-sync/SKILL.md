---
name: morning-sync
description: Daily ingestion pass for Darryl's PM vault. Pulls new content from Notion, Linear, GitHub, Figma, Slack, Gmail into the vault as atomic markdown notes, rebuilds the search index, and commits + pushes the vault repo. Additive only — does not reshape MOCs (that's nightly-reconcile). Use when the user says "run morning sync", "/morning-sync", or when scheduled by CronCreate. This file (symlinked from .claude/skills/morning-sync/SKILL.md) is the sole source of truth for the ingestion body — darryls-brain-ingestor/skills/morning-sync.md is a stale, unreferenced leftover from an earlier headless design; do not edit it. Architecture per project memory: runs inside a local Claude Code session and reaches Notion, Linear, Slack and Gmail through the OGP Native Team MCP gateway (generic portal_* tools; Figma only if enabled there) and GitHub through the gh CLI, NOT the headless Agent SDK path in src/run.ts.
---

# Morning sync (local-laptop wrapper)

You are running the morning ingestion pass for Darryl's PM knowledge vault. The vault is a markdown wiki for the CareerSG product portfolio (ATS pilot, ATS pilot operations, Orion, G17 Salary Calculator, Jobs Portal).

## Connector access (OGP Native Team MCP gateway)

Notion, Linear, Slack and Gmail are reached through the **OGP Native Team MCP** gateway, not through per-app connectors. The gateway exposes only generic tools (`portal_list_servers`, `portal_codemode_search`, `portal_codemode_execute`), so the app tool names used below are gateway names, called from inside a script:

1. Load the gateway tools first (search for them; do not report a source as unavailable until the gateway has been checked).
2. Call `portal_codemode_search` once per run to read the schemas of the tools you need (e.g. filter `codemode.tools()` by name prefix).
3. Call tools with `portal_codemode_execute`, e.g. `async () => await codemode.notion_notion_fetch({ id: "..." })`. Wrap calls in `try/catch` (or `Promise.allSettled`): a call rejects when the upstream tool errors. At most 4 upstream calls run concurrently.
4. Do the heavy lifting inside the script and return only what you need. Large results (a pinned Notion page is 128k–160k characters) should be sliced, hashed or reduced to the "as of" line **inside the script** rather than returned whole into context.

Tool name map (old local-connector name → gateway name):

| Was | Now |
|---|---|
| `notion_notion_fetch` | `notion_notion_fetch` (arg: `id`) |
| `notion_notion_search` | `notion_notion_search` |
| `notion_notion_query_data_sources` | `notion_notion_query_data_sources` (arg: `data`) |
| `mcp__claude_ai_Slack__slack_read_channel` | `slack_slack_read_channel` |
| Gmail `search_threads` | `gmail_search_threads` (then `gmail_get_thread`) |
| Linear `list_issues` / `get_issue` | `linear_list_issues` / `linear_get_issue` |
| `mcp__claude_ai_Figma__get_metadata` | Figma gateway tool, **only if the Figma server is enabled** (see Figma section) |

GitHub is NOT on the gateway: it stays on the local `gh` CLI. The Linear GraphQL pre-fetch (Step 1) and the Slack webhook (Step 4c) use the ingestor's `.env`, unchanged.

If a gateway source is unreachable, log `[WARN] <source> unavailable via gateway`, skip that source, leave its existing vault notes intact, and carry on. Never abort the whole run and never skip Step 4c.

## Paths

- **Vault:** `/Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault`
- **Ingestor (for bookend scripts):** `/Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor`
- **LINEAR_API_KEY:** in `darryls-brain-ingestor/.env` (do NOT print or echo the value)

## Step 0 — Sync the local clone FIRST (never diverge)

This skill is the SOLE sync writer (the launchd `run.ts` job is retired — it could
not reach the org-locked sources Notion/Slack/GitHub, which need Darryl's Claude
connectors). Always reconcile before working so a stray state can't cause a
non-fast-forward at Step 4:

```bash
git -C /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault fetch origin 2>&1
git -C /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault status --porcelain
git -C /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault rev-list --left-right --count HEAD...@{u}
```

- Tree **clean** → `git -C <vault> merge --ff-only origin/main`, then proceed.
- Tree **dirty** (uncommitted changes you didn't just make) OR branch **diverged** (left count > 0) → STOP. Do not ingest or push. Report the state — a human must reconcile (see the `project-morning-sync-divergence` memory). Should not happen now that `run.ts` is retired; if it does, something else is writing.

## Step 1 — Pre-fetch: Linear backlog snapshot

The Linear MCP doesn't expose `sortOrder`, but it's how the CSG team stack-ranks the backlog. Pre-fetch via the GraphQL script. `tsx --env-file=...` loads `LINEAR_API_KEY` from the ingestor's `.env` (Node 20.6+ flag, no shell sourcing needed):

```bash
/Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/node_modules/.bin/tsx --env-file=/Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/.env /Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/src/linear-fetch.ts /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault
```

(tsx isn't globally installed; use the ingestor's local binary.) Expect output like `[linear-fetch] wrote N issues to .../linear-backlog.json`. If it fails, log the error and continue — the rest of the sync still works; Linear notes just won't have stack ranks.

## Step 2 — Ingestion

Now run the ingestion body. **Read `CRITICAL_FACTS.md` from the vault first**, then `_index/last_sync.json` (if missing, treat last sync as 7 days ago), then `_index/notion-roots.json` and `_index/linear-config.json`.

### Operating rules

1. **One atomic note per item.** A Linear issue, a Notion page, a meeting, a PR — each gets its own file. Don't dump multiple things into one note.
2. **Be additive, not destructive.** Do not delete existing notes. Do not rebuild MOCs (the nightly pass does that). Do not touch `CRITICAL_FACTS.md`.
3. **Frontmatter is required:**
   ```yaml
   ---
   id: <stable-id-from-source>
   title: <human title>
   type: feature | meeting | person | candidate | okr | strategy | feedback
   sources: [notion:abc123, linear:ENG-456]
   believed_at: <when source said this was true>
   learned_at: <now ISO>
   last_synced: <now ISO>
   confidence: high | medium | low
   tags: [product/<product-slug>, ...]
   ---
   ```
4. **Idempotency** — if a note for the same source `id` already exists, update it in place (bump `last_synced`, refresh body). Don't duplicate.
5. **Inline recency markers** — every time-sensitive claim gets `(as of YYYY-MM, source)`.
6. **Write `_index/last_sync.json` at the end** with the new timestamps.

### Sources

#### Notion (use the gateway's `notion_*` tools; see Connector access)
- Read `_index/notion-roots.json` — it lists the root pages to crawl and the IDs to exclude (e.g. CareerSG Archive). Skip excluded pages AND their entire sub-tree.
- **Read `_index/notion-databases.json` — for each listed database, query for rows where `last_edited_time` > the per-source `last_sync` timestamp, and ingest each as its own atomic note.** This is how new meeting notes land in the vault — the team files them in the **📝 CareerSG Meeting Notes** database, not as loose Notion pages. Database-row handling rules:
  - Query the `data_source` (collection ID) for rows updated since last sync. Use `notion_notion_query_data_sources` with a filter like `{"property": "last_edited_time", "date": {"after": "<last_sync_iso>"}}`. Sort by Date desc.
  - For each matched row, `notion_notion_fetch` the row's page body so the full meeting notes are captured (not just the database properties).
  - Route to `<vault_folder>/<slug>.md`, substituting `YYYY/MM` in `vault_folder` from the row's Date property (e.g. `30-Meetings/2026/06/`). Slug = kebab-case of Name + `-YYYY-MM-DD`.
  - Apply `type` from config (default `meeting`). Build tags from `tag_mapping`: include `careersg`, every mapped Products tag, every mapped Meeting-type tag, plus `meeting`. Add `agency/<slug>` if the title or body clearly names an agency (MOM, MDDI, MAS, etc.).
  - Idempotency: identify by Notion page id, not slug. If the same page id exists in the vault under a different filename (e.g. the date changed), update the existing note and don't create a duplicate.
  - Count each ingested row as "Notes added" or "Notes updated" in Step 5.
  - **`route_by` other than `date_property`** (some DBs have no date column):
    - `route_by: "name"` — one atomic note per row, `<vault_folder>/<kebab-of-name_property>.md` (no `YYYY/MM`). If `fetch_row_body: true`, `notion_notion_fetch` each row page and include its body. Copy any `extra_frontmatter_props` (e.g. `Tier`, `Priority`) into frontmatter. If `informs` points at a note (e.g. `team-priorities.md`), surface the high-signal rows there too (e.g. `Tier` = "Act now" / "Act this quarter").
    - `route_by: "single_note"` — collapse the whole table into ONE consolidated note at `<vault_folder>/<consolidated_note>`, rendered as a GFM table (one row per record). Overwrite it; don't make per-row notes.
  - **`cadence`**: `every-run` → query each morning; `low-churn` → reference data, only re-query/rewrite weekly or when a row is known to have changed (still bump `last_synced`).
  - **`last_edited_time` is NOT a SQL column** in `notion_notion_query_data_sources` (it errors). Filter recency on `createdTime` instead, and for `route_by: "name"`/`single_note` DBs that can be edited in place without a create, query all rows and re-diff bodies against the existing notes (cheap for small tables).
  - **`scope: "out-of-root"`** — the DB lives outside the CareerSG crawl root (e.g. under *Darryl's Working Doc*). The root BFS will never reach it, so query it by its `data_source` collection id directly here. (Same for out-of-root entries in `notion-pinned-pages.json` — fetch by page id.)
- **Read `_index/notion-pinned-pages.json` — every page listed there MUST be fetched and the vault note's BODY (not just frontmatter) replaced on every run.** Imperative rules, in order:
  1. **Always call `notion_notion_fetch` on the page.** Do this even if the vault note already exists and looks current. Skipping the fetch is a bug.
  1a. **Timestamp short-circuit (cost saver — NOT on Fridays).** The fetch result carries an "as of `<ts>`" line. If that timestamp is **byte-identical** to the vault note's `believed_at` AND `currentDate` is **not Friday**, the source has not changed since it was last ingested: skip the full body re-read / re-conversion / byte-diff / agency-parity recompute, and just bump `last_synced` to now (record as a 0-byte-diff "updated"). This is the biggest per-run waste — re-reading a 128k–160k-char page back into context only to confirm nothing moved. **Do the fetch inside a `portal_codemode_execute` script and return only the title and the "as of" line** when the short-circuit applies; only return the full body when you are going to write it. **This is NOT the same as rule 2's forbidden "semantic-equivalence" skip:** it keys on the authoritative source timestamp being *exactly equal* to what we already stored, not on the content "looking similar." **Friday overrides the short-circuit** — on Fridays always do the full overwrite + agency-parity self-check (rules 2–6) even when timestamps match, so at least once a week the critical pages get a real content re-verification regardless of a possibly-stale Notion timestamp.
  2. **When you do write (timestamps differ, or it's Friday): overwrite the body literally with the fetched content.** Do NOT compare the fetched markdown against the existing vault note for "semantic equivalence" and skip the write if they look similar — they may differ in ways that matter (e.g. inline per-agency `[MDDI]` / `[PSD]` / `[MOM]` annotations are exactly the kind of thing previous ingestion passes have stripped). The fetched content is authoritative; rewrite.
  3. **Preserve inline per-agency annotations verbatim.** When converting Notion enhanced markdown to vault markdown, keep all `[MDDI]`, `[PSD]`, `[MOM]`, `[MAS]`, `[MOE]`-style tags exactly as they appear in the source. Do not paraphrase, do not group, do not summarize. These tags carry the most important diffs in the doc.
  4. **Preserve all callouts, tables, and sub-bullets.** Convert `<callout>` to a blockquote; convert `<table>` to GFM table syntax; keep every bullet level. Strip `<file>`, `<attachment>`, and similar wrapper tags but keep their text content + URL where present.
  5. **Frontmatter:** keep the existing `id` and `tags`; set `believed_at` to the page's `last_edited_time`; set `last_synced` to now. Refresh `confidence` to `high` for structured docs.
  6. **Self-check:** after writing, grep the file for any per-agency tag mentioned in the source. If the source has `[MDDI]` and the vault file has zero, your fetch or write failed — investigate, don't move on.
  7. If `include_subpages: true` (default false), walk one level of sub-pages and ingest each as its own atomic note under the same vault folder.
  8. Pinned pages count as "Notes updated" in the Step 5 report. Surface the byte diff (lines added / removed) so silent no-ops are visible.
  9. Pinned pages are also nodes in the full-tree crawl below — mark their id visited so the crawl doesn't redundantly re-fetch/re-diff them, but still extract and follow any `<page>` links inside them so newly added sub-pages are discovered.
- **Sharded deep crawl (why a deep BFS at all).** `notion_notion_search` is semantic and can silently miss pages, and its result timestamps are coarse day-buckets ("Past day"), not exact — trusting a coarse bucket to judge a page "probably unchanged" is how this sync has previously missed real content drift (roadmap/OKR target-agency and KR-threshold changes, a reframed North Star) sitting one query away. So a deep BFS diff is still required — but a full every-page BFS does NOT fit one Claude Code run's context (150-250 pages × up to ~160k chars each). Resolve this with `notion-roots.json` → `crawl_schedule`, keyed on the **day-of-week of the injected `currentDate`**:
  - **Determine the day-of-week** from `currentDate` (e.g. 2026-07-15 → Wed). Look up `by_weekday[<day>]`.
  - **Weekday shard (Mon–Thu, a list of hub names):** deep-BFS-diff ONLY those hub subtrees this run. If the day's shard is one small hub, do it INLINE. If the day lists several hubs or any single hub is large (≳40 pages), **fan out to subagents** (one per hub) instead of reading it all into the main context — same pattern as Friday. Seed the frontier with each listed hub's id (from `crawl_schedule.hubs`), not the whole root.
  - **Friday (`"FULL"`):** deep-BFS-diff ALL hubs, but via **subagent fan-out** so the main run's context stays lean — spawn one `Agent` per hub in `crawl_schedule.hubs`, each instructed to BFS its subtree with the hardened fetch + convert + diff rules below and **return only a compact diff list** (page id, path, changed/new/unchanged, one-line what-changed). The main run applies those diffs to the vault. Run the agents concurrently (one message, multiple Agent calls). This is the once-a-week guaranteed whole-tree sweep.
  - **Crawl subagents run on Haiku.** For every fan-out crawl `Agent` (weekday or Friday), pass `model: "haiku"` (and `agentType: "general-purpose"`). The subagent's job — fetch, convert to vault markdown, diff against the existing note, return a compact list — is mechanical and does not need a frontier-tier model; running these on Haiku instead of the inherited Opus is the single biggest cost lever for the sync (crawl fan-out dominates token spend on shard/Friday days). Keep the **main run** on its default (higher-tier) model: it's the one that must correctly apply diffs and preserve per-agency `[MDDI]`/`[PSD]` tags verbatim. If a Haiku subagent's diff list looks obviously wrong (e.g. claims a known-volatile hub is 100% unchanged), re-run that one hub inline as a fallback.
  - **Sat/Sun (`[]`):** no deep shard — change-focused pass only.
  - Regardless of day, the change-focused pass (pinned pages, Meeting-Notes + tracked DBs, ATS-ops tracker, root enumeration for NEW hubs, recency-search for newly-created pages) always runs — the shard is ADDITIVE. New pages are still caught daily by recency-search; the shard/Friday-full is what catches in-place edits to untouched pages.
  - The enumeration + diff mechanics below (steps 1-7) apply to whatever hub subtrees are in scope for the day (one hub, several, or — on Friday, inside each subagent — one hub each). "Each root" below means "each in-scope hub root for this run."
- Within each in-scope subtree, visit every reachable page minus excluded subtrees:
  1. **Enumerate the tree by walking real links, not by guessing search queries.** Seed a frontier with each root in `notion-roots.json`. Pop a page, `notion_notion_fetch` it (hardened strategy below), and extract every `<page url="...">` reference in its returned content — child pages, "Working docs" links, cross-references — as candidate children. Skip a candidate if: already visited this run, it's in the `exclude` list, or it's a descendant of a page already excluded (once a subtree is excluded, everything extracted from inside it is excluded too — never added to the frontier). Recurse until the frontier is empty.
  2. **The enumeration fetch doubles as the ingestion check — don't do a separate search-for-timestamp pass first.** Fetch each page once, convert it to vault markdown (same rules as pinned pages: preserve per-agency tags like `[MDDI]`/`[PSD]`/`[MOM]` verbatim, convert `<callout>`→blockquote and `<table>`→GFM, strip `<file>`/attachment wrappers but keep their link text), and diff the converted body against the existing vault note for that page id (if one exists).
     - **Identical** → skip the write; this page contributes 0 to "notes updated."
     - **Different, or no existing note** → write/update: `believed_at` = the fetch result's "as of" timestamp (Notion's fetch doesn't cleanly expose `last_edited_time`; this is the best available signal), `last_synced` = now.
  3. **Inline databases are queried, not walked as child pages — but only the ones already configured.** When a fetched page embeds a `<database>` (e.g. the Agency onboarding tracker inside ATS Pilot Operations), query it via `notion_notion_query_data_sources` for rows changed since last sync if it's listed in `notion-databases.json` — same pattern as the Meeting Notes database. If it's an inline `<database>` reference NOT in that config, don't silently skip it and don't auto-ingest its rows either (schema/routing is unknown) — log `[INFO] untracked inline database: <title> (<url>), found under <parent page>` once per run so it surfaces in Step 5, and leave the decision to add it to a human.
  4. **Dedupe against pinned-page and database-row handling.** A page id already processed as a pinned page or a database row is not re-processed here (mark it visited so the crawl doesn't redo that work) — but its content is still walked for child-page discovery, since a pinned page can grow new sub-pages.
  5. **New sub-pages are the main thing a title-search sample can't catch.** A page created since yesterday has no vault note and nothing to compare against — it always writes. Route it via the routing rules below.
  6. **Safety cap.** If the frontier exceeds ~300 pages in one run, stop and log `[WARN] crawl exceeded 300 pages, stopped early at <title>` instead of running unbounded. This should never trigger at the tree's current size (low hundreds of pages); if it does, an exclude probably didn't take, or a cross-link pulled in a much larger reachable set than expected — investigate, don't just raise the cap.
  7. **Report pages crawled / changed / unchanged** in Step 5 alongside notes added/updated, so the daily cost of this is visible over time and a sudden jump (e.g. crawled count doubling) is noticeable.
- **Hardened fetch strategy — use for every `notion_notion_fetch` call in the crawl (and for pinned pages / database rows too):**
  The Notion MCP (including via the gateway) has a prefix-matching bug: fetching by a partial UUID or short URL can silently return the wrong page. Always use this chain:
  1. Get the canonical `id` (32-hex UUID, no dashes) from whichever source you have it: the `<page url="...">` reference extracted during the crawl, the `notion_notion_search` result for a root/pinned page, or a database row's `url`. Construct `https://app.notion.com/p/<uuid>?pvs=1` and pass that to `notion_notion_fetch`.
  2. **Verify**: check the returned page title matches the title you expected (from the link text or search result). If they don't match, the wrong page was returned — retry.
  3. Retry chain (up to 5 attempts per page):
     - Attempt 1: `https://app.notion.com/p/<32hex>?pvs=1` (from the id you already have)
     - Attempt 2: hyphenated UUID format `https://www.notion.so/<8>-<4>-<4>-<4>-<12>`
     - Attempt 3: full title-slug URL `https://www.notion.so/opengov/<Title-Slug>-<uuid>`
     - Attempt 4: re-spell the slug (drop emoji, try alternate capitalisation)
     - Attempt 5: run `notion_notion_search` for the page's title to get a fresh id, then retry with that id
  4. After all 5 attempts fail: log as `[ERROR] notion-fetch failed after 5 attempts: <title>`, leave the existing vault note intact, and continue to the next page. Do not abort the run.
- Routing:
  - Meeting note (has attendees + date) → `30-Meetings/YYYY/MM/<slug>.md`
  - Product strategy/feature doc → `20-Products/<Product>/{strategy,features}/<slug>.md`
  - Team or stakeholder profile → `40-People/{team,stakeholders}/<slug>.md`
  - Hiring rubric / candidate / role → `50-Hiring/{rubrics,candidates,roles}/<slug>.md`
- `believed_at` = the fetch's "as of" timestamp (see crawl rule above); `confidence: medium` for prose / `high` for structured docs.

#### Linear (use the gateway's `linear_*` tools for detail; the JSON snapshot for rank)
**Read `_index/linear-config.json` first.** It declares the CSG team ID, the four product labels (`harbour`, `orion`, `g17`, `jobs portal`) and which vault folder each maps to, the signal labels, and — critically — the team's ranking model:

- **CSG stack-ranks** the backlog using Linear's `sortOrder` field. The `priority` field is NOT used (every issue has priority=0). Do not surface or sort by `priority`.
- The team does NOT use Linear cycles, projects, or initiatives. **Do NOT call** `list_projects`, `list_initiatives`, or `list_cycles` for CSG.

**Read `_index/linear-backlog.json` next.** Stack-rank-ordered snapshot from Step 1. Each issue includes:
- `rank` — 1-indexed stack position; lower = higher priority
- `estimate` — story points (`null` until estimated)
- `products`, `signals`, `needs` — label arrays
- `readiness` — derived: `"ready"` / `"grooming"` / `"in-flight"` / `"external-blocker"`
- `staleNeedsEngineer` — `true` if the issue has NEEDS ENGINEER but also has a non-zero estimate; flag for cleanup

Use this as the source of truth for ranking. Use the gateway's `linear_list_issues` / `linear_get_issue` only for richer detail on a specific issue.

**Grooming-label semantics matter.** These labels mean the issue is **NOT ready for engineering work**:
- `NEEDS PM` → Darryl owes context (user story, AC, scoping).
- `NEEDS DESIGN` → pending research or UI mockup.
- `NEEDS ENGINEER` → user story has no story-point estimate yet.

An item at high stack rank with a `NEEDS-*` label is "high priority once groomed," not "next up."

**Write per-issue atomic notes** for each issue in `linear-backlog.json` updated since the last sync:
- Path: `20-Products/<Product>/features/issue-<identifier>.md`
- Frontmatter: `type: feature, id, rank, state, readiness, estimate, assignee, due, products: [...], needs: [...], signals: [...], started_at, updated_at, sortOrder, sources: [linear:<identifier>]`. Do NOT include `priority` (always 0).
- If `staleNeedsEngineer: true`, add `flags: [stale-needs-engineer]` and note in the body.

**Write `60-Strategy/team-priorities.md`** (overwrite each morning):

1. **Current in-flight** (`readiness = in-flight`) — group by product. Flag any Started item with `NEEDS PM` — work has begun but is stalled on Darryl.
2. **Ready next** (`readiness = ready`) — top ~15 by stack rank. Mixed across products; show product label inline.
3. **Backlog top by product** — for each of the four products, the top 5 `ready` items.
4. **Pre-grooming queues (Darryl's actions)**:
   - **`NEEDS PM`** — sorted by stack rank. Darryl's grooming queue.
   - **`NEEDS DESIGN`** — for visibility.
   - **`NEEDS ENGINEER`** — surface separately so Darryl can nudge in product planning.
5. **External blockers** (`readiness = external-blocker`, i.e. `DEPENDENCY`) — for escalation.
6. **Stale labels** — any issue with `staleNeedsEngineer: true`. Single-line table.
7. **What to watch this week** — from the most recent team sync / product planning meeting in `30-Meetings/`.

Cross-reference top items with `60-Strategy/careersg-2026-okr.md` and the relevant product's Roadmap & OKRs note. ATS is focus #1, so when stack order is ambiguous across products, ATS items get the tiebreaker.

#### GitHub (`gh` CLI)

> **Permission-safe invocation (REQUIRED for headless/scheduled runs).** Issue each `gh` command as its **own** Bash call that **starts with `gh`** — one per repo. Do **NOT** wrap them in a shell `for` loop, `&&` chain, or pipe the batch through `head`/`tee`. The allow rule is `Bash(gh *)`, which is a *prefix* match: it only matches commands that begin with `gh`. A `for repo in …; do gh …; done` (or `… | head`) command starts with `for` (or is a pipeline), matches no rule, and triggers a permission prompt — which a scheduled run has no one to answer, so the whole sync aborts. Always target a single repo per call with `--repo opengovsg/<name>`.

For each product's GitHub repo (see `_index/repos.json`), as separate `gh`-prefixed calls:
- `gh pr list --repo opengovsg/<name> --state merged --limit 50 --json number,title,mergedAt,author,body,labels` → for PRs merged since last sync, append a one-line summary to the relevant feature note (find by Linear issue ID in PR body, or by closest title match).
- `gh release list --repo opengovsg/<name> --limit 10` → write release notes to `20-Products/<Product>/releases/v<version>.md`.

#### Figma
**Read `_index/figma-files.json`** — it declares the product → fileKey mapping. Currently 3 files (Orion, G17, Jobs Portal); ATS-Pilot has no Figma file (Harbour is middleware-only).

**Product name normaliser**: configs use `"Jobs Portal"` (with space), Linear uses `"jobs portal"` (lowercase), vault folder is `Jobs-Portal` (hyphenated). When reading the config, normalise: replace space with hyphen and preserve capitalisation. `"Jobs Portal" → "Jobs-Portal"`, `"Orion" → "Orion"`, `"G17" → "G17"`.

For each `(product, fileKey)`:
- **Availability check first.** Figma is reached through the gateway only if its Figma server is enabled (`portal_list_servers`). If it is disabled or no Figma metadata tool is found via `portal_codemode_search`, **skip this whole section**: log `[INFO] figma skipped: server not enabled in gateway`, leave the existing `figma-overview.md` notes untouched (do not overwrite or blank them), and continue.
- Call the gateway's Figma `get_metadata` tool with the fileKey, no nodeId (lists top-level pages).
- Write to `20-Products/<normalised-product>/design/figma-overview.md`. Overwrite each morning.

Note shape:
```yaml
---
id: <product-slug>-design-overview
title: <Product> — Figma Overview
type: strategy
sources: [figma:<fileKey>]
believed_at: <today>
learned_at: <now ISO>
last_synced: <now ISO>
confidence: high
tags: [careersg, product/<slug>, design, figma]
---
```

Body: file URL + name from config, then a table of top-level pages with their IDs. Include a "How to use" callout reminding the reader to ask Claude to fetch via `get_design_context` when they need actual frame details. The Figma MCP doesn't return `lastModified`, so this is a structural snapshot, not a change log — be explicit about that.

#### Slack
**Read `_index/slack-channels.json`** — declares the channel ID(s) to monitor. Currently `#careersg` (C066VAR10CR); incident channels are tracked separately.

For each channel:
- Call the gateway's `slack_slack_read_channel` with `limit: 30, response_format: "concise"` (cheaper than search, gives the recent state).
- Filter: skip bot messages, emoji-only replies, and pure presence pings ("WFH today", "running late").
- Group by date. Identify **substantive** messages — ones that contain at least one of: Linear issue ID (`CSG-\d+`), Notion/Figma/Docs URL, "in production"/"released", a decision ("let's go with"), an action item with `@mention`.

Write to `30-Meetings/slack-<channel>-recent.md` (rolling, overwritten daily — not date-stamped per file, to avoid clutter).

Note shape:
```yaml
---
id: slack-<channel>-recent
title: '#<channel> Slack — recent activity'
type: feedback
sources: [slack:<channel-id>]
believed_at: <today>
learned_at: <now ISO>
last_synced: <now ISO>
confidence: medium
tags: [careersg, slack, ops, team-coordination]
---
```

Body: group entries by date (Today / Yesterday / specific dates). Use bullet points with **bold** author names. Cross-link Linear issues as `[[issue-CSG-NNN]]` wikilinks when the linked feature note exists. End with an "Open threads / awaiting action" section that captures unresolved items.

Confidence is `medium` — Slack is noisy and one-shot summaries miss nuance. Make that explicit in the note's intro callout.

#### Email (Gmail connector)
Use the gateway's Gmail tools (`gmail_search_threads`, `gmail_get_thread`) — no token needed. Ingest substantive mail for Darryl (`darryl@open.gov.sg`) with activity in the window: **last 24h**, or — if today is Monday — **since last Friday 00:00** (covers the weekend). If a prior sync was missed and content is older, widen to catch up.
- Search threads updated in the window (e.g. `gmail_search_threads` with `newer_than:2d` / an explicit `after:` date).
- Keep only **substantive** mail: decisions, agency/stakeholder replies, scheduling that changes plans, anything naming a product (Orion, G17, ATS/Harbour, Jobs Portal), an agency (MOM, MDDI, MAS, MOE, PSD), or a system (HRPS, Cumulus, Workable, Workday). Skip newsletters, automated notifications, calendar spam, and noise already captured via Slack/Linear.
- One atomic note per substantive thread → `30-Meetings/YYYY/MM/email-<slug>-<YYYY-MM-DD>.md` (or `00-Inbox/` if unsure).
- Frontmatter: `type: feedback` (or `meeting` for scheduling/minutes), `sources: [email:<thread-id>]`, `believed_at` = latest message date, `confidence: medium` (say so — email is one-shot, nuance is easy to miss), tags include `careersg`, `email`, + product/agency tags.
- **Summarize** the decision/ask/context — do not paste full bodies. **Redact candidate PII** (NRIC, contact details). Idempotent by thread id.

#### Inbox fallback
If you can't confidently categorize an item, write it to `00-Inbox/<date>-<slug>.md` with full frontmatter — the nightly pass will reclassify.

## Step 3 — Rebuild search index + embeddings

After all notes are written, regenerate `_index/notes.json` (BM25 corpus) and `_index/embeddings.bin` (semantic vectors) so the MCP server picks up new content. The embedding pass uses `Xenova/bge-small-en-v1.5` via Transformers.js — local, free, only re-embeds notes whose content hash changed (the rest are cached).

```bash
/Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/node_modules/.bin/tsx /Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/src/build-index.ts /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault
```

Expect:
```
[build-index] wrote N entries to .../notes.json
[build-index] embeddings: X reused, Y to embed (of N)
[build-index] wrote N vectors (384 dims, ~K KB) to .../embeddings.bin
```

## Step 3b — Vault health audit

After build-index, run the health audit. It writes `60-Strategy/vault-health.md` (visible in the vault, queryable via MCP) and prints a one-line summary you should include in the morning-sync report.

```bash
/Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/node_modules/.bin/tsx /Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/src/vault-health.ts /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault
```

Expect:
```
[vault-health] N notes scanned · X orphans · Y broken links · Z stale · ... · thin: <products>
```

Capture this line — it goes into the Step 5 report.

## Step 4 — Commit and push the vault

Use `git -C <vault>` to scope each command to the vault repo (avoids `cd`):

```bash
git -C /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault status --porcelain
```

If the output is non-empty:

```bash
git -C /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault add -A
git -C /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault commit -m "chore(morning): sync $(date +%F)"
# Re-sync just before pushing in case anything landed on origin during the run,
# so the push is always a fast-forward:
git -C /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault pull --ff-only origin main 2>&1
git -C /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault push 2>&1
```

If `pull --ff-only` fails (origin diverged) or the push is rejected: do NOT force-push and do NOT blind-merge. First try to reconcile safely — the common case is that the divergent commit is a nightly-reconcile that only touched regenerable `_index/*` files (no content-note overlap), which rebases cleanly:

```bash
git -C <vault> rebase origin/main    # replay the morning commit on top of the divergent one
# conflicts will be confined to _index/{notes.json,last_sync.json,embeddings*} — resolve by
# regenerating, NOT hand-merging: rebuild the index, keep last_successful_sync = this morning's
# run and last_run = the later of the two timestamps, then:
git -C <vault> add -A && GIT_EDITOR=true git -C <vault> rebase --continue
git -C <vault> push                  # fast-forward now
```

Only if the rebase hits a real conflict in **content notes** (not just index files) do you stop and leave it for a human — report exactly which notes conflict. Either way, **still proceed to Step 4b** — the Slack ping is not gated on a clean push. Otherwise (no changes) log `[morning-sync] no changes to commit` and skip the commit.

Capture the commit SHA from `git rev-parse --short HEAD` — Step 4b uses it.

## Step 4b — Record run cost metrics (BEFORE the Slack post)

Log this run's token cost first, so the Slack heartbeat (Step 4c) can include it. It parses the Claude Code session transcript, sums real token usage, prices it (Opus list-price estimate), and appends a record to `_index/sync-metrics.jsonl`:

```bash
/Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/node_modules/.bin/tsx /Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/src/sync-metrics.ts /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault --mode=<crawl-mode> --notes-added=<N> --notes-updated=<M>
```

Set `--mode` to the day's crawl mode (`change-focused`, `shard:<hub>`, or `full-friday`). Capture the printed `[sync-metrics] …` line for the Step 5 report. It measures the whole Claude Code session — for a scheduled unattended run that IS just the sync; in an interactive session it also includes the chat, so filter by `mode`/`run` when analysing. It can't count its own final turns (this step + the Slack post) — a negligible undercount. `_index/sync-metrics.jsonl` is append-only and lands in the NEXT run's commit (a one-run lag is harmless); `notify-slack.ts` reads the local file directly, so the heartbeat still reflects today's figure even before it's committed.

## Step 4c — Post Slack notification to #careersg-second-brain

**ALWAYS post the notification** — this step is unconditional. Post on no-change days (so the team sees the sync ran), and post even if Step 4's push failed or is still awaiting reconcile — in that case say so in the message rather than skipping (e.g. "sync ran, notes in vault, push pending reconcile"). A silent morning is worse than an honest "degraded" ping. Uses `SLACK_WEBHOOK_URL` from the ingestor `.env` (set up when Darryl added the "Darryl's brain" Slack integration on 2026-06-03).

```bash
/Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/node_modules/.bin/tsx --env-file=/Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/.env /Users/darryl/Documents/projects/darryls-brain/darryls-brain-ingestor/src/notify-slack.ts /Users/darryl/Documents/projects/darryls-brain/darryls-brain-vault <commit-sha>
```

Substitute `<commit-sha>` with the value from Step 4. On no-change days, pass `HEAD` so the notification reflects the latest committed state. Expect:
```
[notify-slack] posted to #careersg-second-brain (<sha>)
```

The heartbeat now also appends a meta line: **vault query usage** (yesterday + all-time, from the MCP `/api/usage` endpoint) and **this run's sync cost** (from `_index/sync-metrics.jsonl`). Both are best-effort — the usage half needs `BRAIN_MCP_BEARER` in the ingestor `.env` (the MCP read bearer; optionally `BRAIN_USAGE_URL` to override the endpoint), and each half is silently dropped if its source is unavailable, so the heartbeat always posts. If you want to preview the payload without posting, append `--dry-run`.

## Step 5 — Report

End with a brief summary to stdout:
- Notes added: N
- Notes updated: M
- Inbox items: K
- **Notion crawl: mode (shard/full/change-focused) · pages crawled / changed / unchanged**
- Per-source breakdown
- **Vault health** — paste the one-line summary from Step 3b
- **Run cost** — paste the one-line `[sync-metrics]` summary from Step 4c
- Any errors encountered
- Commit SHA (if anything was committed)

(Original Step 5 fields below retained for reference.)

Legacy summary fields:
- Notes added: N
- Notes updated: M
- Inbox items: K
- **Notion crawl: pages crawled / changed / unchanged** (from the full-tree crawl)
- Per-source breakdown
- **Vault health** — paste the one-line summary from Step 3b
- Any errors encountered
- Commit SHA (if anything was committed)
