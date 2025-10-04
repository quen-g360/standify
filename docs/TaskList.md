### 2-hour task plan (phases + concrete steps for Cursor AI agents)

- **Phase 0 — Prep (5 min)**
  - **Decide**: Use tiny Node proxy + static HTML/JS (keeps key safe; zero auth).
  - **Have ready**: API key; 1–2 messy notes + Bitbucket commits + Jira keys for testing.
  - **Agent prompt**: “Create a new Node project `standify-poc` with `public/` and `server/` folders and a `README.md`.”

- **Phase 1 — Backend proxy (15 min)**
  - **Create**: `server/server.js` with `/generate` POST that calls the LLM; `dotenv`, `cors`, `express`.
  - **Env**: `.env` with `OPENAI_API_KEY`; add `npm run dev` for nodemon.
  - **Agent prompt**: “In `server/server.js`, build an Express server with `POST /generate` accepting `{ notes, commits }`. Call the LLM with a concise system prompt to output sections: Yesterday, Today, Blockers; max 5 bullets/section, ≤20 words/bullet; do not invent. Return plain text. Add basic error handling. Wire `dotenv`, `cors`.”

- **Phase 2 — UI skeleton (20 min, can run in parallel with Phase 1)**
  - **Create**: `public/index.html`, `public/style.css`.
  - **UI**: Two textareas (Notes, Commits/Jira refs), Generate button (disabled while loading), result area, Copy button, spinner, error banner.
  - **Agent prompt**: “Create `public/index.html` and `public/style.css` for a minimal single-page app: inputs (notes, commits), Generate button, output pane for three sections, Copy button, spinner, and error banner. Keep clean, responsive, no frameworks.”

- **Phase 3 — Client wiring (15 min)**
  - **Create**: `public/app.js` to call `/generate`, manage loading state, render result text.
  - **Agent prompt**: “Implement `public/app.js`: on Generate, validate notes not empty; POST `{ notes, commits }` to `/generate`; disable button + show spinner; on success, render response text and enable Copy button; on failure, show banner. Add copy-to-clipboard with a brief toast.”

- **Phase 4 — Prompting + formatting (15 min)**
  - **Server prompt**: Tight system prompt + one tiny example; instruct: merge duplicates, no invented content, keep bullets short.
  - **Post-process**: If model returns extra text, trim to three headings; enforce bullet count.
  - **Agent prompt**: “Refine `/generate` to include a concise system prompt and a single few-shot example. If the model returns extraneous content, normalize to ‘Yesterday/Today/Blockers’ with up to 5 bullets each. Ensure no fabricated items.”

- **Phase 5 — Polish + empty/error states (10 min)**
  - **UX**: Clear empty input message; catch network/model errors; ensure UI never crashes.
  - **Copy UX**: Visual ‘Copied’ confirmation; keyboard shortcut (Ctrl/Cmd+C when output focused).
  - **Agent prompt**: “Add empty-state guardrails, readable error messages, and a non-blocking toast for Copy. Ensure buttons are re-enabled on failure.”

- **Phase 6 — Test, tune, demo flow (20 min)**
  - **Test**: Run with real messy notes + 2 commit messages + Jira keys (e.g., `PROJ-123`).
  - **Tune**: If verbose/generic, tighten prompt and reduce few-shot; confirm ≤5 bullets/section.
  - **Demo script**: Paste → Generate → show output → Copy → paste into a doc.
  - **Agent prompt**: “Given these sample inputs [paste yours], iterate the prompt to hit: ≤5 bullets/section, ≤20 words each, no inventions, output in ≤5s.”

- **Contingency (5 min buffer inside phases)**
  - **No API key / rate limit**: Switch server to return a hardcoded sample response for demo; toggle via `USE_MOCK=true`.

### Time allocation (≈120 min)
- Prep 5
- Backend 15
- UI 20 (parallel with Backend)
- Client 15
- Prompt/format 15
- Polish 10
- Test/tune/demo 20
- Buffer 10

### Acceptance checklist
- Generate returns a three-section standup in ≤5s for sample input.
- ≤5 bullets per section, ≤20 words each, no fabricated content.
- Copy button copies exactly what’s rendered.
- Empty/invalid input shows a friendly message; errors don’t crash the UI.


