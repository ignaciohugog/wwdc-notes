# WWDC Notes

Personal reference notes from Apple WWDC sessions — summaries, key takeaways, and Swift code examples.

## Structure

```
<year>/
  <topic>/
    <session-title>.md
```

Example:
```
2025/
  SwiftUI/
    whats-new-in-swiftui.md
  Concurrency/
    swift-concurrency-next-steps.md
2024/
  Performance/
    instruments-whats-new.md
```

## What's in each file

Every session note contains:

- **TL;DR** — one sentence summary
- **Key Takeaways** — 5–8 bullet points
- **When to Use** — practical guidance on when to apply what's shown
- **Code-Level Details** — API signatures, new methods, deprecations
- **Swift Code Snippets** — 3–7 annotated, minimal Swift examples

## How notes are added

Notes are generated automatically using the `wwdc-analyzer` Claude Code skill. Share a WWDC session URL and the skill fetches the transcript, produces the structured summary, saves it in the right folder, and pushes to this repo.
