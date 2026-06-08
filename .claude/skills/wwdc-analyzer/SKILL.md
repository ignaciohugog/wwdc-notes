---
name: wwdc-analyzer
description: >
  Use this skill whenever the user shares a WWDC session URL (developer.apple.com/videos/play/wwdc...)
  or asks to analyze, summarize, or extract Swift code from any Apple WWDC video or session page.
  Also trigger when the user says things like "analyze this WWDC session", "summarize this Apple video",
  "give me the Swift code from this session", or pastes a developer.apple.com video link.
  This skill fetches the session transcript/content, produces a structured summary and Swift code snippets,
  saves the note under <year>/<topic>/ in this repo, and pushes to GitHub automatically.
---

# WWDC Session Analyzer

Fetches a WWDC session page, extracts the content, produces a structured markdown note, saves it to `<repo-root>/<year>/<topic>/`, commits, and pushes to GitHub.

---

## Step 1 — Locate the repo root

Run:
```bash
git rev-parse --show-toplevel
```
Use the output as `<repo-root>` for all file paths in the steps below.

---

## Step 2 — Fetch the session page

Use `web_fetch` on the URL provided by the user. WWDC session pages are at:
`https://developer.apple.com/videos/play/wwdc<year>/<session-id>/`

Fetch the page and extract:
- Session **title**
- Session **year** and **number**
- **Transcript** or main body text
- Any **code samples** already present in the page HTML

If the transcript isn't inline, also try fetching:
`https://devimages-cdn.apple.com/wwdc-services/articles/<session-id>/transcript.json`
or look for a `data-transcript` attribute or a `<script>` tag with transcript data.

---

## Step 3 — Analyze the content

From the fetched content, extract and structure:

### Summary sections
1. **TL;DR** — One single sentence capturing the core message
2. **Key Takeaways** — Bullet list of the most important announcements or concepts (5–8 bullets max)
3. **When to Use** — Practical guidance on which scenarios or app types should adopt what's shown
4. **Code-Level Details** — Noteworthy implementation specifics: method signatures, new APIs, important parameters, deprecations

### Swift code snippets
- Extract or reconstruct **short, self-contained Swift snippets** illustrating each key concept
- Each snippet must have:
  - A **title** (the concept it illustrates)
  - A **1–2 sentence explanation** before the code block
  - Correct, modern Swift syntax (Swift 5.9+ unless the session is older)
  - Inline comments where helpful
  - Minimal scope — one concept at a time, not a full app

Aim for 3–7 snippets depending on how code-heavy the session is. If the session is conceptual/design-focused, 1–2 snippets are fine.

---

## Step 4 — Determine topic folder

Infer the single best-matching topic from this list (use the exact casing below):

`Swift` · `SwiftUI` · `UIKit` · `AppKit` · `Xcode` · `Performance` · `Concurrency` · `Networking` · `Security` · `Accessibility` · `ARKit` · `RealityKit` · `CoreData` · `CloudKit` · `WidgetKit` · `WatchKit` · `visionOS` · `MachineLearning` · `Privacy` · `Testing` · `Debugging` · `Other`

If a session spans multiple topics, pick the primary one.

---

## Step 5 — Save the file

Save the note to:
```
<repo-root>/<year>/<topic>/<kebab-case-session-title>.md
```

Example: `<repo-root>/2025/SwiftUI/whats-new-in-swiftui.md`

Create directories if needed:
```bash
mkdir -p "<repo-root>/<year>/<topic>"
```

Use this structure for the file content:

```markdown
# WWDC<year> — <Session Title>

**URL:** <the original session URL>
**Topic:** <topic>

---

## TL;DR
<one sentence>

---

## Key Takeaways
- ...
- ...

---

## When to Use
- ...
- ...

---

## Code-Level Details
- ...
- ...

---

## Swift Code Snippets

### <Concept Name>
<1–2 sentence explanation>

```swift
// snippet here
```

### <Next Concept>
...
```

---

## Step 6 — Commit and push

After saving the file, run these shell commands in sequence:

```bash
cd <repo-root>
git add "<year>/<topic>/<filename>.md"
git commit -m "Add WWDC<year> - <Session Title>"
git push
```

If `git push` fails because the remote doesn't exist yet, tell the user to run:
```
gh repo create wwdc-notes --public --source=. --remote=origin --push
```
or create the repo manually on GitHub and run `git remote add origin <url> && git push -u origin main`.

---

## Step 7 — Confirm to the user

Give a **2–3 sentence conversational summary** in chat: what the session covers, the single most useful takeaway, and confirm the note was pushed to GitHub with the relative file path.

---

## Notes & edge cases

- If the page requires JavaScript and the transcript isn't in the HTML, try the Apple developer JSON transcript endpoint or a static text version.
- If no Swift code is present (e.g. a design/UX session), skip the snippets section and note this in the file.
- If the URL 404s or redirects, tell the user and ask them to double-check the link.
- Always use the session's actual year for Swift syntax assumptions.
