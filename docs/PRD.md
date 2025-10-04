### PRD (Ultra‑Lean, Filled)

- **Product Name**: Standify
- **One‑liner Purpose**: AI assistant that turns notes/commits into concise daily standups and captures blockers; context from Jira and Bitbucket (paste-only for POC).
- **Primary User**: Individual developer preparing a standup.

- **Goal (2‑hour success)**: Generate a clean standup (Yesterday/Today/Blockers) from pasted notes/commit text in ≤5s; first result in ≤2 minutes.

- **Scope — In**:
  - Single page with two inputs: free‑text notes; optional pasted commits/Jira ticket refs.
  - Button: Generate Standup.
  - Output: three sections with concise bullets; Copy to clipboard.
  - Basic error and empty‑state handling.

- **Scope — Out**:
  - Live Jira/Bitbucket API integrations, auth, persistence, team views.
  - Notifications/sharing beyond Copy.
  - Multi‑user roles and analytics.

- **Core Flow (Happy Path)**:
  1. User pastes notes (and optional commit snippets/Jira keys like `PROJ-123`).
  2. Clicks Generate → app calls LLM with a short prompt/few‑shot.
  3. Sees formatted Yesterday/Today/Blockers; clicks Copy.

- **Functional Requirements**:
  - Input: multiline text for notes; optional multiline for commits/Jira refs.
  - Action: Generate button; disables during processing; shows spinner.
  - Output: up to 5 bullets per section, ≤20 words each, no invented items.
  - Copy: copies rendered text exactly; small “Copied” toast.
  - Errors: friendly message with Retry.

- **Non‑Functional Constraints**:
  - **Latency**: ≤5s for generation with a small prompt.
  - **Privacy**: No storage; client‑side only for POC.
  - **Reliability**: Graceful error fallback; never crash on empty input.

- **Acceptance Criteria**:
  - AC1: Given non‑empty notes, when Generate is clicked, a 3‑section standup appears in ≤5s.
  - AC2: Output has ≤5 bullets/section, each ≤20 words, no fabricated content.
  - AC3: Copy button places exactly the rendered output on the clipboard.
  - AC4: Empty input shows a readable prompt to add notes; no API call.
  - AC5: Pasted Jira keys/commit text may be mentioned but are not fetched from APIs.

- **Risks (Top 2) & Mitigations**:
  - Latency spikes → keep prompt tiny; reduce few‑shot; choose faster model.
  - Generic/verbose output → explicit style rules; tighten examples; post‑format bullets.

- **Demo Script**:
  - Paste messy notes + a couple of Bitbucket commit messages + Jira keys (e.g., `PROJ-123`).
  - Click Generate → show concise 3‑section output.
  - Click Copy and paste into a channel/doc.

- **Timebox Plan (120 min)**:
  - 0–30: Build UI (inputs, Generate, result area, Copy).
  - 30–55: Wire LLM call with minimal system prompt + one example.
  - 55–80: Format output (sections, bullet limits) + spinner.
  - 80–100: Empty/error states; copy confirmation.
  - 100–120: Tune prompt on 1–2 samples; demo pass.


