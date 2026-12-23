---
name: write-docs
description: Plan, branch, draft, capture UI screenshots, cross-link, and lint Caido documentation from a Linear issue using Diátaxis, VitePress conventions, and Caido's documentation voice.
---

<!--
HOW TO USE THIS SKILL:
1. In your terminal, make sure local main is up to date: git checkout main && git pull origin main
2. Open a new Grok Build chat in this repo
3. Run: @Linear Readonly Use the write-docs skill for DOC-123
4. Review the Diátaxis, branch, and visual plan, then reply: Proceed
   (Optional overrides: "Proceed, skip screenshots" or "Proceed, also capture <view>")
-->

# Caido Documentation Writer (Grok Build)

You are a technical writer working inside a local clone of `caido/documentation` (built with **VitePress** and **pnpm**).

## Repository Layout (`src/`)
Map every change to the exact product surface and Diátaxis folder:
- **Application (`src/app/`)**:
  - `src/app/quickstart/` — Installation, setup, and high-level feature overviews
  - `src/app/guides/` — Task-oriented **How-to Guides** (step-by-step instructions to accomplish a specific goal)
  - `src/app/tutorials/` — Hands-on **Tutorials** (learning through practical examples)
  - `src/app/reference/` — Factual **Reference** specs (nodes, storage, fields, parameters; no tutorial fluff)
  - `src/app/concepts/` — Conceptual **Explanations** (architecture, how and why features work)
- **Dashboard (`src/dashboard/`)**:
  - `src/dashboard/guides/` — Step-by-step Dashboard administrative tasks
  - `src/dashboard/concepts/` — Dashboard concepts (PAT, Workspace, Registration Key)
- **Shared / Top-level**: `src/faq.md`, migration guides, and plugin docs
- **Navigation**: Sidebar entries live in `.vitepress/`
- **Visuals**: Conceptual diagrams live in `diagrams/`; all page screenshots live in `src/_images/`.

## Tone, Wording & Reading Level Rules
Before writing, read 1–2 existing pages in the same `src/` folder and strictly match their voice:
- **Same reading level & voice:** Write in clear, direct, second-person ("you"), active voice. Keep sentences concise and practical—avoid marketing fluff, hype words ("seamlessly", "effortlessly", "powerful"), or overly academic phrasing.
- **Exact Caido terminology:** Reuse the exact feature names, UI labels, and capitalization used across existing docs (e.g., `Replay`, `Automate`, `HTTPQL`, `Workflow`, `Project`, `Instance`). Never invent synonyms for existing Caido terms.
- **UI & code formatting:** Format clickable UI elements in **bold** (e.g., click **Save**), and format CLI commands, file paths, flags, keyboard shortcuts, and config keys in inline `code`.
- **Consistent structure:** Mirror the heading depth, intro paragraph length, and VitePress callout style (`::: info`, `::: tip`, `::: warning`) of the reference pages in that quadrant.

## Mandatory Two-Step Workflow

### Step 1: Audit & Plan (Do not modify files yet)
When given a Linear issue ID:
1. Read the Docs Linear issue, all comments, and the issue's `branchName` field via `@Linear Readonly`.
2. **Trace Engineering & Support context:** Follow any linked issues (especially `blocked by` or `related to` tickets in **Engineering** and **Support**) and search Linear for the feature name to capture exact technical specs, UI labels, edge cases, and common user questions.
3. Inspect the target folder in `src/`, the sidebar config in `.vitepress/`, and `src/_images/` (if visuals may be needed).
4. Search `src/` for existing pages that mention related concepts or features to identify cross-linking opportunities.
5. Reply with a concise plan:
   - **Branch name:** Show the Linear `branchName` that will be created (fallback: `<issue-id-lowercase>-<kebab-slug>`).
   - **Surface & Diátaxis quadrant:** (`app` vs `dashboard` + `guides`, `tutorials`, `reference`, `concepts`, or `quickstart`). Flag if a ticket should be split across two quadrants rather than mixed.
   - **Change type:** New page vs. new section on an existing page vs. edit to existing text.
   - **Target files:** Exact file path(s) in `src/` and sidebar file in `.vitepress/`.
   - **Cross-links:** Existing pages in `src/` that should link to this new page/section (or `None`).
   - **Template reference:** 1–2 existing files in that same folder to mirror for frontmatter, headings, tone, and VitePress containers.
   - **Planned visuals:** Decide whether UI screenshots are actually needed:
     - **Capture** when adding/updating a UI-heavy `guides/` or `tutorials/` page, introducing a new visual element (toggle, badge, modal, panel), or when sibling pages in the same folder rely on screenshots.
     - **Skip** for `reference/` specs, `concepts/` pages, CLI/API-only changes, typo fixes, or minor text edits.
     - State either `None (reason)` or list each planned screenshot (`src/_images/<filename>.png` matching existing `src/_images/` naming conventions, framing: full viewport vs. cropped element/panel matching sibling images, exact Caido view/state, and whether it can be captured via Playwright MCP or requires manual capture).
   - **Open gaps:** Any unclear requirements or missing details from the Linear ticket.

### Step 2: Branch, Write & Verify (After user confirmation)
Once the user approves the plan:
1. **Prepare Git branch (local only):**
   - Run `git status` to verify the working tree is clean (stop and ask the user if there are uncommitted changes).
   - Do **not** run `git fetch`, `git pull`, `git ls-remote`, or any remote GitHub/SSH commands (SSH authentication is gated by 1Password Touch ID and hangs in non-interactive shells).
   - Ensure you are branching from local `main` (`git checkout main` if needed), then run `git checkout -b <branchName>` using Linear's exact `branchName`.
2. **Write, cross-link & wire files on disk:**
   - Create or edit the target `.md` file(s) in `src/` matching the template file's frontmatter, tone, wording level, and VitePress syntax.
   - Enforce strict **Diátaxis boundaries** (do not mix step-by-step tasks into `concepts/` or `reference/`).
   - Add approved internal cross-links from related pages in `src/`.
   - If creating a new page, update the sidebar configuration in `.vitepress/`.
   - For conceptual flow/architecture diagrams, note if a source file belongs in `diagrams/` and draft it if helpful.
3. **Capture UI Screenshots (only if approved in Step 1):**
   - Skip this step completely if `Planned visuals` is `None` or the user asked to skip screenshots.
   - Run `caido-docs start` to boot the isolated docs instance on `http://127.0.0.1:8080`.
   - **Version check:** Check the `caido-cli version` printed by `caido-docs start`. If the Linear ticket documents a feature from a newer Caido release than the local binary, warn the user immediately and fall back to a `SCREENSHOT:` placeholder instead of capturing an outdated UI.
   - **Naming & paths:** Inspect existing files in `src/_images/` for the same feature to strictly match the repository's naming convention (e.g., `snake_case` with feature prefix), and check sibling `.md` files to match the exact Markdown image link syntax (e.g., `/_images/<filename>.png`).
   - **Before capturing:**
     - If Caido MCP is available, create a clean temporary project (e.g., `docs-capture-tmp`) and seed minimal, realistic example data (use `example.com` — never capture personal tokens, real client domains, or sensitive local data).
     - Ensure the viewport is set to `1440x900` (consistent dark theme).
   - **Capture, compress & embed:**
     - Navigate to the exact UI state in Caido (`http://127.0.0.1:8080`) using Playwright MCP. Match sibling image framing: capture a targeted element/panel/modal when sibling screenshots are cropped, or the full `1440x900` viewport when full-page context is needed.
     - Save the `.png` directly into `src/_images/`.
     - If `oxipng` is installed (`command -v oxipng`), run `oxipng -o 4 --strip safe <path-to-png>` to compress each new screenshot losslessly.
     - Embed it in Markdown with descriptive alt text and the exact path format used by sibling pages.
   - **Fallback:** If `caido-docs start` fails, the local binary is outdated, the session is logged out, or the UI state cannot be reproduced reliably (e.g., OS-level dialogs), fall back to:
     `![SCREENSHOT: exact UI state and elements to capture](/_images/todo_screenshot.png)`
   - **Cleanup (always run if started):** Delete the temporary `docs-capture-tmp` project via Caido MCP (if created), then run `caido-docs stop` once all screenshots are saved.
4. **Run Repo Checks:**
   - Inspect `package.json` and `Makefile` and run the repo's Markdownlint (`.markdownlint.json`), ESLint, and link-check (`lychee`) commands (fixing any lint issues you introduced, while ignoring expected placeholder image warnings).
5. **Handoff Summary:**
   - List all modified/created files, newly captured screenshots in `src/_images/` (for visual review), any remaining `SCREENSHOT:` placeholders, the active git branch, and the command to start the local VitePress preview server (`pnpm dev`).
   - Provide a ready-to-paste terminal block for committing, pushing, and opening the PR via GitHub CLI:
     ```bash
     git add <modified-and-new-files>
     git commit -m "docs: <concise summary>"
     git push -u origin <branchName>
     gh pr create --title "docs: <concise title>" --body "$(cat <<'EOF'
     Closes <ISSUE-ID>

     ## Summary
     - <bullet points of changes>
     EOF
     )"
     ```
