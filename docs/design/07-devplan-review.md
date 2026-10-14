# Vault Bridge Development Plan -- Independent Review

**Reviewer:** Senior Software Architect
**Date:** 2026-10-14
**Document Reviewed:** `vault-bridge-dev-plan.html` (Engineering Specification)
**Cross-referenced:** `vault-bridge-review.md` (Design Review, 37 issues)

**Verdict:** The development plan is a well-structured engineering document with good coverage of database models, file layout, and implementation patterns. However, it fails to address most of the critical issues raised in the design review, retains an unrealistic timeline, and has several technical gaps and code-level bugs that will cause problems during implementation. This review identifies 31 specific findings.

---

## 1. Coverage of the 5 Critical Issues from the Design Review

### 1A. Batch Approve / Smart Review Mode (Design Review Issues #6, #7)

**Partially addressed, but inadequately.**

The API table (lines ~1000-1005) includes a `POST /review/bulk-approve` endpoint with body `{ vault_id, min_confidence: 0.85 }`. This is a step forward from the mockups, which had no batch operations at all.

However, the design review's primary recommendation was a **Smart Review Mode** -- "show only notes below a confidence threshold and auto-approve the rest. Display a summary like '742 notes auto-approved (high confidence), 205 notes for your review.'" The dev plan has none of this:

- **No frontend task for the smart review flow.** Sprint 3's frontend tasks (lines ~795-801) describe only the per-note card interface: "note card with markdown content preview, tag chips, wikilink suggestions, approve/reject/edit actions." There is no task for a batch review screen, a confidence filter view, or the summary screen showing how many notes were auto-approved.
- **No API endpoint for listing/filtering pending notes.** The only review endpoint that returns data is `GET /review/next` (line ~980), which returns a single note. There is no `GET /review/queue?status=pending&confidence_lt=0.85&language=gu&sort=confidence` endpoint. The user cannot browse, filter, or sort their review queue.
- **No multi-select batch action.** The `bulk-approve` endpoint approves by threshold across the entire vault, but there is no way to select specific notes/suggestions and approve them as a group. A `POST /review/batch` with body `{ suggestion_ids: [...], action: "approve" }` is missing.

**Finding 1:** The bulk-approve endpoint is necessary but not sufficient. The plan needs: (a) a paginated review queue listing endpoint with filter and sort parameters, (b) a batch action endpoint accepting explicit suggestion IDs, (c) frontend tasks for the smart review flow showing auto-approved vs. needs-review counts, and (d) a list/grid view in the frontend for batch operations.

### 1B. Fix "Read-Only" Onboarding Copy (Design Review Issue #15, Cross-Artifact A)

**Not addressed at all.**

The dev plan's Sprint 1 frontend tasks (lines ~689-693) list "Onboarding flow: welcome screen, Dropbox OAuth redirect, callback handler with error states." There is no mention of correcting the onboarding copy from "read-only access" to accurate permissions language. The design review explicitly flagged this as a trust-breaking issue that must be fixed before development.

**Finding 2:** Add a task to Sprint 1 frontend: "Update onboarding copy to accurately describe Dropbox permissions (read + write to vault folder only; note content is never altered, only frontmatter and a Related Notes section are added)."

### 1C. Error and Retry Flows (Design Review Issue #1, #4)

**Deferred to the last sprint and underspecified.**

Error handling appears only in Sprint 4 (line ~817): "Error handling + retry logic: Dropbox 429 rate limits (exponential backoff), Claude API 529 overload, network failures." This is a single bullet point crammed into the final 3-day sprint alongside mobile testing, Docker builds, deployment, domain setup, and monitoring.

Problems with this approach:

- **Too late.** Error handling should be built into the services from the start, not bolted on at the end. The Dropbox client (Sprint 1) and the categorizer service (Sprint 2) will be written without any retry logic, then retrofitted in Sprint 4. This produces fragile code.
- **Too vague.** "Exponential backoff" is named but not specified. What are the retry parameters? Max retries? Initial delay? Jitter? What happens when retries are exhausted -- does the job fail entirely, or does it mark individual notes as failed and continue?
- **Missing scenarios.** The design review asked about: Dropbox OAuth revocation mid-processing, write conflicts from concurrent Obsidian edits, partial completion resume, and network offline handling. None of these are addressed.
- **No frontend error states.** Sprint 4 mentions "loading states + skeleton screens" but not error states: what does the user see when categorization fails on note 500 of 947? When Dropbox writes back fail? When their API key is invalid?

**Finding 3:** Distribute error handling across sprints: Sprint 1 should include retry logic in `dropbox_client.py`; Sprint 2 should include Claude API error handling and partial failure recovery in the categorizer; Sprint 3 should include write conflict detection and per-note error display in the review UI. Sprint 4 should only polish and test these already-built mechanisms.

### 1D. Per-Note vs. Per-Suggestion Review Model (Design Review Cross-Artifact B)

**Not reconciled.**

The dev plan has the same contradiction the design review identified:

- The **API layer** (lines ~978-1005) is per-suggestion: `POST /review/{suggestion_id}/approve`, `POST /review/{suggestion_id}/reject`, `POST /review/{suggestion_id}/edit`. Each endpoint acts on a single suggestion.
- The **frontend** (lines ~795-800) describes a per-note interface: "note card with markdown content preview, tag chips, wikilink suggestions, approve/reject/edit actions." The card shows one note at a time with an "Approve" button.
- The **database model** (lines ~863-871) stores per-suggestion status (`pending | approved | rejected`).

The question remains: when the user taps "Approve" on a note card, does it approve all of that note's suggestions? Or must they individually approve each tag, each wikilink, and the summary? The design review asked this explicitly and got no answer.

**Finding 4:** The dev plan must define the interaction contract. Recommended approach: "Approve" on the note card approves all currently-visible (non-removed) suggestions for that note. Individual suggestions can be removed (rejected) via tap-to-remove before approving. The API needs a `POST /review/notes/{note_id}/approve` endpoint that bulk-approves all pending suggestions for that note, in addition to the per-suggestion endpoints for fine-grained control.

### 1E. Accurate Cost Estimates (Design Review Issue #29)

**Still inaccurate.**

The cost section (lines ~1372-1391) estimates:
- 750 notes at 800 tokens/note in batches of 10 = 75 API calls
- ~750K input tokens, ~225K output tokens
- **~$4.50 per full vault run**

Let me verify against claude-sonnet-4-20250514 pricing ($3/M input, $15/M output):
- 750K input tokens: $2.25
- 225K output tokens: $3.375
- **Total: $5.63** -- already 25% higher than the stated $4.50.

But the token estimates themselves are suspect:
- "800 tokens per note" is the note content only. Each batch of 10 notes also includes: the system prompt (~200 tokens), the format example (~150 tokens), and critically, the `{existing_titles}` list. For 750 notes with average title length of 5 words, that is ~3,750 tokens of titles sent with **every** batch. So per-batch input is closer to: (10 * 800) + 200 + 150 + 3,750 = 12,100 tokens, not 10,000. Over 75 batches: 907K input tokens, not 750K.
- Output at 225K tokens for 75 batches = 3,000 tokens per batch = 300 tokens per note. For a response containing 5-8 tags with confidence scores, 2-5 wikilinks with confidence, a 2-sentence summary, and language detection, 300 tokens per note is reasonable.

**Corrected estimate:** 907K input * $3/M + 225K output * $15/M = $2.72 + $3.38 = **$6.10** for 750 notes. For the stated range of 500-1000 notes, the cost is **$4-8**, not "$4.50."

Furthermore, the dev plan does not mention Claude's Batch API (see Finding 11 below), which would halve these costs.

**Finding 5:** Correct the cost estimate to $4-8 for 500-1000 notes using the real-time API. Add the Batch API option that would reduce this to $2-4. Show the calculation so the user can verify. The `{existing_titles}` token overhead per batch must be accounted for -- it grows linearly with vault size and dominates input cost for large vaults.

---

## 2. Sprint Timeline Realism

**The plan retains a 14-day timeline. The design review said 4-6 weeks. The plan did not adjust.**

The header (line ~608-609) says "14-day MVP" and "4 sprints." The sprint plan section (line ~658) says "Two-week MVP divided into four focused sprints."

Consider what Sprint 1 (Days 1-3) must accomplish:
- FastAPI scaffolding with Docker Compose (Postgres + Redis)
- Five database models + Alembic migrations
- Session-based auth
- Full Dropbox OAuth2 with PKCE (including token encryption with Fernet)
- Dropbox file operations (list folders, read files, write files with conflict detection)
- Vite + React + TypeScript + Tailwind scaffolding
- Routing (6 routes)
- Onboarding flow with OAuth redirect and error states
- Vault folder picker component

This is 3 days. For a solo developer, even assuming 10-hour days, that is 30 hours for roughly 15 distinct deliverables spanning backend and frontend, two of which (Dropbox OAuth with PKCE, Dropbox file operations) involve a third-party API with its own debugging and testing cycle.

Sprint 2 (Days 4-7) is similarly overloaded: vault scanner, YAML parser, Claude API integration, prompt engineering, Celery task pipeline, progress tracking, WebSocket, dashboard UI, and processing status screen in 4 days.

**Finding 6:** The timeline is unrealistic. Recommended revision:

| Sprint | Current | Recommended | Rationale |
|--------|---------|-------------|-----------|
| Sprint 1: Foundation | 3 days | 7-8 days | Dropbox OAuth alone takes 2-3 days with testing |
| Sprint 2: Core Pipeline | 4 days | 7-8 days | Claude prompt iteration + Celery pipeline is complex |
| Sprint 3: Review Queue | 4 days | 5-6 days | Core UX screen, most of the value is here |
| Sprint 4: Polish + Deploy | 3 days | 5-6 days | Error handling + deployment + testing |
| **Total** | **14 days** | **24-28 days** | **~4-5 weeks** |

Alternatively, reduce MVP scope: drop wikilinks from v1 (the bidirectional write amplification problem alone justifies this), drop WebSocket in favor of polling, and use a simpler single-page review list instead of the swipeable card interface.

---

## 3. API Endpoint Completeness

### Missing Endpoints

**Finding 7:** The following endpoints are absent but required:

| Missing Endpoint | Purpose |
|---|---|
| `GET /notes?vault_id=X&status=pending&language=gu&confidence_lt=0.85&sort=confidence&page=1` | Paginated note listing with filters for the review queue list view |
| `POST /review/notes/{note_id}/approve` | Approve all pending suggestions for a note (the per-note action the UI implies) |
| `POST /review/notes/{note_id}/reject` | Reject all pending suggestions for a note |
| `POST /review/batch` with body `{ suggestion_ids: [...], action: "approve"|"reject" }` | Batch action on explicitly selected suggestions |
| `GET /review/stats?vault_id=X` | Review progress: approved/rejected/pending counts, auto-approvable count at current threshold |
| `POST /review/{suggestion_id}/undo` or `DELETE /review/{suggestion_id}/decision` | Undo a previous approve/reject decision |
| `GET /vaults/{id}/notes` | List notes in a vault with pagination (separate from review queue) |
| `POST /auth/register` | User registration (login exists, but no signup) |

### Endpoint Design Issues

**Finding 8:** `GET /review/next` (line ~980) returns "next note with pending suggestions" but has no defined ordering. What determines "next"? Random? Oldest first? Lowest confidence first? The endpoint needs an explicit sort parameter or documented default ordering.

**Finding 9:** The `POST /review/bulk-approve` endpoint (line ~1001-1003) triggers approval + Dropbox write-back for potentially hundreds of notes in a single synchronous HTTP request. This will time out. It should enqueue a Celery task and return a job ID, similar to `POST /vaults/{id}/categorize`.

**Finding 10:** There is no `DELETE /dropbox/disconnect` endpoint for unlinking Dropbox, and no `DELETE /vaults/{id}` for removing a vault.

---

## 4. Missing Technical Concerns

### 4A. Claude Batch API

**Finding 11:** The dev plan specifies `claude-sonnet-4-20250514` (line ~639) but never mentions Anthropic's Batch API. Processing 500-1000 notes is a textbook batch workload: results are not needed in real-time, and a turnaround time of minutes to hours is acceptable. The Batch API provides a 50% cost reduction. At corrected estimates, this drops the cost from $4-8 to $2-4 for the full vault. The categorizer service should default to the Batch API for initial vault scans, with the real-time API reserved for single-note re-processing after edits.

### 4B. Dropbox Rate Limiting Strategy

**Finding 12:** The dev plan mentions "Dropbox 429 rate limits (exponential backoff)" in Sprint 4 (line ~817) but provides no strategy. Specific concerns:

- Dropbox's rate limits are ~300 requests/minute for individual app tokens. Scanning 947 files requires 947 read API calls. At max throughput, that is 3.2 minutes just for reads. Writing back 947 files takes another 3.2 minutes.
- The `scan_vault` code sample (lines ~1107-1115) has no rate limiting or concurrency control. It iterates over files sequentially with `await`, which is correct for avoiding rate limits but slow. No mention of concurrent reads with a semaphore.
- The Dropbox client service (Sprint 1) should include a rate-limit-aware request wrapper from day one, not as a Sprint 4 afterthought.

### 4C. YAML Parsing Edge Cases

**Finding 13:** The dev plan uses `ruamel.yaml` in round-trip mode (line ~1153), which is the right library choice. However, common Obsidian YAML edge cases are not addressed:

- `tag:` (singular) vs `tags:` (plural) -- both are valid in Obsidian
- `tags: tag1, tag2` (comma-separated string) vs `tags: [tag1, tag2]` (flow sequence) vs multi-line block sequence
- Unquoted strings containing colons (e.g., `title: Meeting: Q4 Planning`) which break naive YAML parsers
- Empty frontmatter (`---\n---`)
- Missing frontmatter entirely (no `---` delimiters)
- Windows-style line endings (`\r\n`) in files synced from Windows Obsidian clients

The `strip_frontmatter` function is referenced in `compute_content_hash` (line ~1104) but not defined. The frontmatter splitting logic (described at line ~1152 as "split on `---`") will fail on notes containing horizontal rules (`---`) in the body.

### 4D. Security

**Finding 14:** The plan addresses token encryption (Fernet, line ~1089) but is missing:

- **Data retention policy.** Note content (`raw_content` in the `notes` table) is stored permanently. For notes containing personal journals, financial data, and medical information (per the tag taxonomy), there must be a policy on how long content is retained and when it is purged.
- **API key storage.** The settings screen accepts an Anthropic API key (line ~816). The `PUT /settings` endpoint (line ~1021) accepts it in the request body. But the User model (lines ~833-839) has no field for it, and there is no mention of encrypting it at rest. Storing API keys in plaintext is a security violation.
- **Account deletion.** No endpoint or process for deleting a user account and all associated data.
- **WebSocket authentication.** The WebSocket handler (lines ~1125-1135) accepts connections to `/ws/jobs/{job_id}` with no authentication check. Any client can subscribe to any job's progress.
- **CORS configuration.** `ALLOWED_ORIGINS` is listed (line ~1223) but the default is not specified. In development mode, is it `*`? This matters because the app handles OAuth tokens.
- **Session security.** Session-based auth (line ~681) with no mention of CSRF protection, `SameSite` cookie attributes, `HttpOnly`, or `Secure` flags.

### 4E. Adaptive Batch Sizing

**Finding 15:** The dev plan uses a fixed batch size of 10 notes per API call (lines ~759, 1031), configurable via settings (line ~1227). The design review (Issue #30) pointed out that 10 long notes (2,000+ words each) could overwhelm the context window, while 10 very short notes waste an API call. The plan does not address this.

Recommendation: calculate total tokens per batch and target a fixed token budget (e.g., 12,000 input tokens per call). Short notes get batched in groups of 15-20; long notes get batched in groups of 3-5. This also makes cost estimation more predictable.

---

## 5. Code Quality Concerns

### 5A. Bug in scan_vault (lines 1107-1115)

**Finding 16:** The `scan_vault` function calls `await db.get(Note, file_meta.path)` to look up an existing note by its Dropbox path. But `db.get()` (SQLAlchemy's `Session.get()`) retrieves by **primary key**, and the `Note` model's primary key is `id: Mapped[int]` (line ~851), not `dropbox_path`. This code will either raise a type error or silently return `None` for every lookup, causing every note to be treated as new on every scan.

The correct approach is a query:
```python
existing = await db.execute(
    select(Note).where(Note.vault_id == vault.id, Note.dropbox_path == file_meta.path)
)
existing = existing.scalar_one_or_none()
```

### 5B. Prompt Template Does Not Use Claude's Structured Output (lines 1035-1078)

**Finding 17:** The prompt template asks Claude to "Respond in this exact JSON format" with a format example pasted into the prompt. This is the old approach. Claude's API supports tool use with JSON Schema validation, which guarantees structurally valid output. The dev plan should use `tool_use` with a defined schema rather than hoping the model follows the format example. This eliminates an entire class of parsing errors.

### 5C. Prompt Template Ambiguity (lines 1035-1057)

**Finding 18:** The prompt sends notes with `{notes_batch}` but the format example expects `"note_id": "..."` in the response. The prompt does not specify what format the note_id takes in the input, or even that each note in the batch has an ID. If the input is raw markdown content, how does Claude know what `note_id` to echo back? The batch must include explicit note IDs and the prompt must instruct Claude to repeat them.

### 5D. WebSocket Handler Missing Authentication (lines 1125-1135)

**Finding 19:** The WebSocket handler accepts and subscribes to any `job_id` without verifying that the connecting user owns that job. An attacker who guesses or enumerates job IDs can monitor other users' processing progress and see their note titles (the `current_note` field in the progress event includes the filename).

### 5E. WebSocket Handler Missing Cleanup (lines 1125-1135)

**Finding 20:** The `except WebSocketDisconnect` block calls `await pubsub.unsubscribe()` but does not call `await pubsub.close()`. The Redis pub/sub connection will leak. Additionally, if an exception other than `WebSocketDisconnect` occurs (e.g., Redis connection lost), the handler will crash without cleanup.

```python
# Current (incomplete):
except WebSocketDisconnect:
    await pubsub.unsubscribe()

# Should be:
finally:
    await pubsub.unsubscribe()
    await pubsub.close()
    try:
        await ws.close()
    except Exception:
        pass
```

### 5F. Frontmatter Merge Example Puts Summary in Wrong Location (lines 1160-1178)

**Finding 21:** The merge output example (lines ~1167-1178) places `summary:` inside the YAML frontmatter alongside `tags:`. But the prompt template (line ~1044) generates a summary as a separate suggestion type, and the `Suggestion` model stores summaries as `type: "summary"`. The dev plan never specifies WHERE the summary goes in the note: in the frontmatter (as the example shows), in the body (as a blockquote?), or as a `description` field in frontmatter (the Obsidian convention). This needs to be an explicit decision.

### 5G. Content Hash Strips Frontmatter (line 1103-1105)

**Finding 22:** `compute_content_hash` strips frontmatter before hashing, so the hash reflects only the body. This means if Vault Bridge adds tags to frontmatter (via the merge process), the hash does not change, and a re-scan will correctly skip the note. Good.

However, if a user manually edits only the frontmatter (adding their own tags, changing the title), the hash also does not change, and a re-scan will skip the note. The user's frontmatter changes will not be detected. This is a silent data staleness bug. The plan should hash the full content (including frontmatter) and use the `original_frontmatter` diff to determine whether re-processing is needed.

---

## 6. File Structure Assessment

### Strengths

- Clean separation of concerns: `models/`, `schemas/`, `routers/`, `services/`, `tasks/` in the backend is a well-organized FastAPI pattern.
- Separate Pydantic schemas from SQLAlchemy models (the `schemas/` directory) is correct.
- Frontend follows standard Vite/React conventions with `pages/`, `components/`, `hooks/`, `lib/`.
- The `tasks/` directory for Celery tasks is properly isolated from the service layer.

### Issues

**Finding 23: No middleware directory.** The plan mentions CORS (line ~703, "FastAPI app, CORS, lifespan") and session auth (line ~681), but there is no `middleware/` directory. Auth middleware, CORS configuration, request logging, and error handlers should not be inlined in `main.py`. Add:
```
app/
  middleware/
    __init__.py
    auth.py          # Session validation middleware
    error_handler.py # Global exception handlers
    rate_limiter.py  # Per-user rate limiting
```

**Finding 24: No frontend state management.** The frontend file tree (lines ~1314-1354) shows no state management solution. There is no mention of React Query / TanStack Query, Zustand, Redux, or even React Context beyond what hooks provide. For an app with real-time progress updates, optimistic UI updates on approve/reject, and a review queue with undo capability, a proper data fetching and caching layer is essential. TanStack Query is the recommended choice for this stack since it handles caching, optimistic updates, and WebSocket/polling integration.

**Finding 25: Missing `api.ts` error handling types.** The frontend `lib/api.ts` is described as "Fetch wrapper + error handling" (line ~1349) but the `lib/types.ts` file (line ~1350) is described only as "Shared TypeScript interfaces." There should be explicit API error types, a typed error response format, and typed API client functions. Without these, error handling in the frontend will be ad hoc.

**Finding 26: No `conftest.py` or test utilities for frontend.** The backend has `tests/conftest.py` with "Async fixtures, test DB" (line ~1307), but the frontend `__tests__/` directory (lines ~1351-1354) has no setup file, no mock service worker configuration, and no test utilities. For testing components that make API calls and use WebSocket, a `setupTests.ts` and `mocks/` directory are needed.

**Finding 27: Missing Celery configuration clarity.** The file tree shows `tasks/celery_app.py` (line ~1297) but not where the Celery worker is started. The Docker Compose file (line ~1248) mentions "Celery worker" in a comment, but there is no `Procfile`, no worker Dockerfile, and no `celery.py` at the project root (which Celery conventionally expects). The startup command for the worker needs to be explicit.

---

## 7. Additional Findings

**Finding 28: No tags table.** The design review (Issue #24) explicitly recommended adding a normalized `tags` table with a many-to-many relationship to notes. The dev plan's database models (lines ~829-882) still have no `tags` table. Tags exist only as suggestion rows and as YAML arrays in frontmatter. This makes it impossible to list unique tags, count usage, detect duplicates, or provide tag autocomplete in the review UI (which Sprint 3 frontend tasks promise: "add custom tags via autocomplete," line ~797).

**Finding 29: No `updated_at` / `created_at` on notes table.** The design review (Issue #25) recommended adding timestamps. The dev plan's Note model (lines ~850-859) still lacks `created_at`, `updated_at`, and `processed_at` columns. Only `last_synced_at` is present.

**Finding 30: The `existing_titles` context will not scale.** The prompt template (line ~1048) includes `{existing_titles}` -- all note titles in the vault -- with every API call. For 1,000 notes with average 6-word titles, this is ~6,000 tokens repeated in every batch call. For 5,000 notes (a realistic large vault), this is ~30,000 tokens per call, representing a significant cost multiplier and potentially exceeding context limits. The plan should specify a strategy: embeddings-based pre-filtering, sending only titles from the same folder/category, or capping the title list.

**Finding 31: No mention of database connection pooling or async worker considerations.** The plan uses async SQLAlchemy (line ~705) for the FastAPI app, but Celery workers run synchronously by default. Using `AsyncSession` from a Celery task requires either running a synchronous session in the worker or using `celery-pool-asyncio`. This impedance mismatch is not acknowledged.

---

## Priority Summary

### Must Fix Before Development Begins

| # | Finding | Severity |
|---|---------|----------|
| 1 | Add smart review mode + filtered review queue endpoint + batch actions | Critical (design review Issue #7) |
| 4 | Reconcile per-note vs. per-suggestion review model in the API | Critical (design review Cross-Artifact B) |
| 6 | Revise timeline from 14 days to 4-5 weeks (or cut scope) | Critical (design review Issue #36) |
| 16 | Fix `db.get(Note, file_meta.path)` bug in scan_vault | Critical (will break core functionality) |

### Must Fix During Sprint 1-2

| # | Finding | Severity |
|---|---------|----------|
| 2 | Correct onboarding copy from "read-only" | High |
| 3 | Distribute error handling across all sprints, not just Sprint 4 | High |
| 5 | Correct cost estimates and add Batch API consideration | High |
| 11 | Use Claude Batch API for initial vault scan | High (50% cost reduction) |
| 14 | Add security measures: API key encryption, WebSocket auth, session hardening | High |
| 17 | Use Claude tool_use/structured output instead of format examples in prompt | High |
| 18 | Specify note_id format in batch prompt input | High |

### Should Fix Before Sprint Completion

| # | Finding | Severity |
|---|---------|----------|
| 7 | Add missing API endpoints (notes listing, undo, batch action, register) | Medium |
| 9 | Make bulk-approve async via Celery, not synchronous HTTP | Medium |
| 12 | Add Dropbox rate-limit-aware request wrapper to client from Sprint 1 | Medium |
| 13 | Handle YAML edge cases (singular/plural tags, empty frontmatter, etc.) | Medium |
| 15 | Implement adaptive batch sizing by token budget | Medium |
| 19-20 | Fix WebSocket auth and resource cleanup | Medium |
| 24 | Add frontend state management (TanStack Query recommended) | Medium |
| 28 | Add normalized tags table for autocomplete and deduplication | Medium |
| 30 | Cap or pre-filter `existing_titles` in the prompt template | Medium |
| 31 | Address async SQLAlchemy in Celery worker mismatch | Medium |

---

## Final Assessment

The development plan is a solid engineering document in terms of structure and presentation. The file tree, database models, and API table demonstrate architectural competence. However, it reads as if it was written before the design review, not after it. Of the 5 critical issues the design review identified:

- **Batch approve:** Partially addressed (one endpoint), but the UX and supporting API surface are absent.
- **Read-only copy:** Not addressed.
- **Error flows:** Deferred to the last sprint with a single bullet point.
- **Review model reconciliation:** Not addressed.
- **Cost accuracy:** Still underestimated.

The 14-day timeline is the most consequential problem. It will force the developer to cut the safety guarantees (non-destructive writes, conflict detection, rollback) that the design review identified as the strongest part of the design. These are exactly the features that must not be cut for an app that modifies a user's knowledge base.

The code samples contain at least one functional bug (Finding 16) and one architectural miss (Finding 17: not using structured output). These suggest the code was written as illustrative pseudocode, not production-ready reference implementations. This is acceptable for a planning document, but the plan should note that the code samples are illustrative and flag the patterns that need to change (structured output, async/sync boundary, error handling).

**Bottom line:** Revise the timeline to 4-5 weeks, add the smart review mode as a first-class feature with its own API surface, distribute error handling across all sprints, fix the `scan_vault` bug, and add a Security section before beginning implementation.
