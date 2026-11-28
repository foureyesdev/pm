# Code review

Reviewed on 2026-11-28 at commit `1148510` (branch `fix/dnd-kit-stale-drop-target`). The review covered every tracked source file: backend (`main.py`, `storage.py`, `chat.py`, `ai.py`), frontend (`app/`), tests, Docker and Compose files, scripts, and docs.

## Summary

The codebase is in good shape. No critical or high-severity problems were found. One medium issue affects the long-term reliability of the AI chat. The other findings are small correctness gaps, documentation drift, and maintainability cleanups.

At the reviewed commit, every suite passed:

| Suite | Result |
| --- | --- |
| Lint and type check | passed |
| Unit tests (Vitest) | 35 passed |
| Backend tests | 44 passed |
| Browser tests (Chromium, Firefox, WebKit, Pixel 7) | 41 passed |

Strengths:

- **Layering.** Storage mutations take an open transaction, so board routes and AI batches share one validated path. `Store.update` gives each change a single transaction and a single revision increment.
- **Server-authoritative state.** The frontend shows changes before the server confirms them, keeps the board with the highest revision it has received, and restores the saved state after a failure.
- **AI safety.** The model call runs with no transaction open. Each batch is applied all or nothing, and a stale board is detected through the revision counter. The API key never appears in errors or logs, and browser tests use a fake model.
- **Tests.** Isolation between users is tested at the storage layer, rejected writes are checked to leave the board unchanged, and failure modes have dedicated tests. Browser tests run on a separate Compose project, so the app on :8000 keeps its data.
- **Accessibility.** Controls are labelled, focus returns after edits, keyboard drags are supported, the conversation uses `role="log"`, and saves set `aria-busy`.

## Findings

Each finding is rated Medium, Low, or Nit.

### Medium

**M1. The model receives the full chat history on every turn, and the history has no limit.**
`backend/chat.py:81-87` sends every saved message for the board with each request. The history only grows, and the UI cannot clear it, so prompts get slower and use more of the free tier's token budget each turn. Once the history exceeds the model's context window, every turn fails with a model or provider error, and the user cannot recover.
*Action:* Keep the full history in the database, but send only the most recent messages to the model (for example the last 20). Add a test to `test_chat.py` that checks older messages are left out of the request.

### Low

**L1. Reply-only chat turns are rejected as stale.**
`backend/chat.py:95-97` compares the board revision even when the reply has no operations. Suppose a user asks a question and then moves a card while the model is answering. They get a 409 "stale" error, although nothing would have been applied.
*Action:* Check the revision only when `operations` is not empty, and add a test for a reply-only turn during a concurrent change.

**L2. Reloading after a stale turn overwrites changes that are still saving.**
`Board.tsx` passes `reload` as `onStale`, and `useBoard.ts:55-56` calls `setColumns` with the loaded board even while saves are pending. A drag that is still saving briefly snaps back, then returns once the save finishes.
*Action:* In `load`, update the visible columns only when no saves are pending, the same way `receive` does (`useBoard.ts:85-88`).

**L3. A completed chat turn can be reported as failed.**
At `ChatPanel.tsx:63-68`, if a 200 response body cannot be parsed, `body.messages` throws and the panel shows "could not reply". It also puts the message back in the message field, although the server has already saved the turn. Sending it again duplicates it.
*Action:* When the response is OK but its body cannot be read, reload the history and the board instead of offering a retry.

**L4. The board title and description are hardcoded in the frontend.**
`page.tsx:105-106` and `layout.tsx:6-7` hardcode "Website launch" and its description. The API already returns `title` and `description` for each board (`storage.py:156-161`), but the frontend never uses them, so the seed text exists in two places.
*Action:* Render the header from the loaded board, or remove the fields from the API if they are not meant to change. The first option fits the multi-user database.

**L5. The docs have drifted from the code.**
In `docs/database.md`:
- It links to `frontend/app/board/seed.ts`, which no longer exists. The seed data now lives in `backend/storage.py`.
- It is still written as a proposal ("Part 6 will create...").

*Action:* Point the link at `backend/storage.py` and rewrite the opening paragraphs in the present tense.

**L6. ESLint 9 is deprecated.**
`npm ci` warns that `eslint@9.39.5` is no longer supported. ESLint 10.16.0 is available, and `eslint-config-next@16.4.6` accepts `eslint >=9`. The project's coding standards call for current library versions.
*Action:* Upgrade `eslint` to 10.x, then run `npm run lint` and fix any new findings.

**L7. Every read takes the database write lock.**
`GET /api/board` and `GET /api/chat` go through `Store.run`, which starts `BEGIN IMMEDIATE` and runs an `INSERT` on `users` (`storage.py:99-100,128`). Reads therefore queue behind writes, including a chat turn's commit. This makes no difference with one user, but it doesn't scale.
*Action (optional):* Open a read-only transaction and take the write lock only when the board has to be seeded. Leave this as it is unless more users or more load are planned.

**L8. Sessions never expire.**
`main.py:17,73-74` stores tokens in a dict that only shrinks on logout, or when the same browser signs in again. A token stays valid until the container restarts. The cookie is not `Secure`, which is correct for http://127.0.0.1.
*Action:* None for the local MVP. Before serving beyond localhost, add an expiry, mark the cookie `Secure`, and move sessions to storage.

**L9. The container runs as root.**
The runtime stage of the `Dockerfile` has no `USER`.
*Action (optional):* Add a non-root user that owns `/app` and `/data`. The ownership of the existing named volume needs a one-time `chown`, so test with a recreated volume and with an existing one.

### Nits

**N1.** The CSS modules contain about 80 hardcoded colors, and only the five palette colors have tokens (`globals.css:11-16`). Some values repeat across files, such as the error red `#963549` and the secondary text `#425d74`. Add tokens for the repeated ones (danger, secondary text, border).

**N2.** `PATCH /api/board/cards/{id}` with neither `title` nor `details` increments the revision without changing anything (`main.py:120-122`). Reject it with a 422, as `chat.parse` does for an edit that changes nothing.

**N3.** `ai.complete` assumes a well-formed OpenRouter response (`ai.py:83,93`). If `error` is a string, or tool arguments arrive as an object, an `AttributeError` turns into an unhandled 500. Catching `AttributeError` with the existing `KeyError` and `TypeError` handlers would map these to a `provider` error.

**N4.** The HTTP `request` helper is copied in `backend/tests/test_board_routes.py` and `test_chat_routes.py`, and `test_sessions.py` has a similar one. Move it into a shared module, and don't name it `http.py`, which would shadow the standard library.

**N5.** The sample cards are listed in both `backend/storage.py` and `frontend/tests/e2e/signed-in.ts`. This is documented in `CLAUDE.md`, but the lists can drift apart. Either add a test that compares them, or accept the duplication.

**N6.** The `start` script in `frontend/package.json` duplicates `scripts/start.*` with different flags (no `--detach --wait`). Remove it, or point it at the project script.

**N7.** `frontend/patches/@dnd-kit+abstract+0.5.3.patch` works around an upstream bug that has not been fixed. Report the bug to dnd-kit, and remove the patch when a release fixes it (see `frontend/AGENTS.md`).

## Actions

In priority order:

1. **M1:** Limit the chat history sent to the model, and add a test.
2. **L1:** Skip the stale check for reply-only turns, and add a test.
3. **L2:** Stop `reload` from overwriting changes that are still saving.
4. **L3:** Reload the history when a successful chat response cannot be read.
5. **L5:** Fix the broken link and the proposal wording in `docs/database.md`.
6. **L6:** Upgrade ESLint to 10.x and rerun lint.
7. **L4:** Render the board header from the API data.
8. **N2, N3:** Reject empty card edits, and treat malformed OpenRouter payloads as `provider` errors.
9. **N1, N4, N6:** Clean up CSS color tokens, the duplicated test helper, and the extra npm script.
10. **N7:** Report the dnd-kit bug upstream, and track the removal of the patch.
11. **L7, L8, L9:** Do these only if the app will serve more users or run beyond localhost.

After each change, run lint, type checking, the unit tests, the backend tests (with the container running), and the full Playwright suite, as described in `CLAUDE.md`.

## Remediation

All medium and low findings were fixed on 2026-11-28. Where possible, a test that reproduced the problem was written first and failed before the fix.

| Finding | Fix | Evidence |
| --- | --- | --- |
| M1 | `chat.HISTORY_LIMIT` (20) caps the messages sent to the model. The full history stays stored. | `test_only_recent_history_is_sent_to_the_model` |
| L1 | The revision is checked only when the reply has operations. | `test_reply_only_turn_is_saved_when_the_board_changes` |
| L2 | A loaded board waits for pending saves, the same way chat boards do. | Unit test: keeps a pending change when a stale chat turn reloads the board |
| L3 | A saved turn whose reply cannot be read reloads the conversation and board. The `onStale` prop is renamed `onReload`. | Unit test: shows the saved conversation and board when a saved turn's reply cannot be read |
| L4 | `Board.tsx` renders the header from the API's `title` and `description`. The page metadata is now generic. | Unit test: shows the board's title and description from the server |
| L5 | `docs/database.md` links to `backend/storage.py` and describes current behavior. | |
| L6 | ESLint is upgraded to 10.16.0. `eslint-plugin-react`, `jsx-a11y`, and `import` do not yet list ESLint 10 as a peer, so npm warns. Their rules were checked to report under ESLint 10. | Lint passes, and probe files triggered each plugin's rules |
| L7 | `Store.read` uses a deferred transaction for the board and chat reads. It takes the write lock only to seed a new board. | `test_reads_do_not_wait_for_a_writer` |
| L8 | Sessions expire after 12 hours, and each sign-in removes expired tokens. The cookie stays non-`Secure`, because Safari rejects `Secure` cookies over plain HTTP on 127.0.0.1. | Checked in the container: an expired token returned 401 and was removed |
| L9 | uvicorn runs as the `fieldwork` user (uid 999). At startup, root `chown`s `/data`, which migrated the existing root-owned `pm_data` volume. | Process 1 ran as uid 999, the database file was owned by 999, and the route tests wrote through it |

Final run: lint and type checking passed, along with 38 unit tests, 47 backend tests, and 41 browser tests. The nits are still open.
