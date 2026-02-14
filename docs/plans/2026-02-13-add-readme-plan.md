# Add README Quick Start Section — Implementation Plan

**Goal:** Add a Quick Start section to README.md so new users see the two essential setup commands immediately without scrolling through the full Installation section.

**Architecture:** A single Markdown edit to README.md. The Quick Start section is inserted between the project description paragraph and the "Skills Included" table. No code, configuration, or test infrastructure changes are needed.

**Tech Stack:** Markdown only.

---

## Context

This is a documentation-only change to the project's `README.md`. The project is a Claude Code plugin marketplace (`skills-repo`) containing curated IBKR engineering skills. The README already has a detailed Installation section with three options (marketplace, local, per-project config), but new users must scroll past the Skills table to find it.

The brainstorm design document (`docs/brainstorms/2026-02-13-add-readme-design.md`) established that a concise Quick Start section near the top would improve onboarding.

---

## Files Modified

| File | Action | Description |
|------|--------|-------------|
| `README.md` | Modify | Insert Quick Start section (10 lines) after line 3 (project description) |

---

## Implementation Steps

### Task 1: Add Quick Start section to README.md

**File:** `README.md`

**What to do:** Insert the following block between the project description (line 3: `A Claude Code plugin marketplace...`) and the `## Skills Included` heading:

```markdown
## Quick Start

```bash
# Add the marketplace and install
/plugin marketplace add dodabuilt/skills-repo
/plugin install ibkr-engineering-skills@dodabuilt-skills-repo
```

Once installed, just ask Claude to build IBKR UI — the skills activate automatically.
```

**Verification:**
```bash
# Confirm the Quick Start section exists and is in the right position
grep -n "## Quick Start" README.md
# Expected: line 4 (after the title and description)

# Confirm it appears before Skills Included
grep -n "## " README.md | head -5
# Expected order: Quick Start, Skills Included, Installation, ...
```

**Expected diff against main:**
```diff
@@ -2,6 +2,16 @@
 A Claude Code plugin marketplace...

+## Quick Start
+
+```bash
+# Add the marketplace and install
+/plugin marketplace add dodabuilt/skills-repo
+/plugin install ibkr-engineering-skills@dodabuilt-skills-repo
+```
+
+Once installed, just ask Claude to build IBKR UI — the skills activate automatically.
+
 ## Skills Included
```

### Task 2: Verify README structure

**Command:**
```bash
# Check full heading structure is intact
grep "^## " README.md
```

**Expected output:**
```
## Quick Start
## Skills Included
## Installation
## Verify Installation
## Usage
## What the Skills Enforce
## Updating
## Repository Structure
## Contributing
## License
```

### Task 3: Commit

```bash
git add README.md
git commit -m "Add Quick Start section to README"
```

---

## Pre-existing Implementation Note

The above changes have **already been implemented** on the `feature/add-readme` branch:

- Commit `f9ebe9d`: "Add Quick Start section to README"
- Commit `4834a1c`: "Add design document for README update"

The Torch (Code) stage should verify the implementation matches this plan and proceed to review/testing if it does. No additional code changes are required.

---

## Testing Strategy

Since this is a Markdown-only change with no code, there are no unit tests. Verification is:

1. **Structural:** `grep "^## " README.md` confirms heading order is correct
2. **Content:** The Quick Start section contains the two correct commands (`/plugin marketplace add` and `/plugin install`)
3. **Diff:** `git diff main..HEAD -- README.md` shows only the Quick Start insertion with no unintended changes
