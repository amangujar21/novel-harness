---
description: Draft one chapter (or append a scene to an existing chapter) from a card or brief, run the local prose checker, and pause for review.
argument-hint: <card-path or short scene brief>
---

Draft one chapter/scene from `$ARGUMENTS`.

## Steps
1. **Load only what is missing from this session's context:**
   - Core (skip if already read this session): `novel/bible/voice.md`, `novel/bible/taste.md`, `novel/bible/premise.md`, `novel/bible/cast.md`.
   - Card / brief: if `$ARGUMENTS` is a file path, read it; otherwise treat `$ARGUMENTS` as the scene brief.
   - Continuity: read `novel/bible/ledger.md` (active lines only; never read `ledger-archive.md`) and the last ~10 lines of `novel/bible/timeline.md`.
   - Handoff: read only the **last ~40 lines** of the most recent file in `novel/chapters/` (e.g., `tail -n 40` or equivalent). Never open the full file.
2. **Determine the target chapter file:**
   - Each chapter lives in its own `.md` file: `novel/chapters/NNN_slug.md` (next sequential 3-digit number, starting with `# Chapter N` on line 1).
   - If the card explicitly says `append to novel/chapters/NNN_slug.md`, append the new scene to that file after a `---` scene break instead of creating a new file.
3. **Draft the prose** (~700–1,400 words unless the card specifies otherwise):
   - Match the cadence, paragraph weight, restraint, and punctuation of `novel/bible/voice.md`.
   - Enter close to the friction; leave on the turn.
   - Do not explain subtext or narrate emotions.
   - Write directly to `novel/chapters/NNN_slug.md`.
4. **Run the local checker:**
   ```bash
   node scripts/prose-check.mjs novel/chapters/NNN_slug.md
   ```
5. **Clean hard flags once (surgical edits only):**
   - If the checker reports any `FIX` items (AI clichés, exclamation marks, stated emotions, italic thought spans), repair ONLY those specific lines with targeted edits and re-run `prose-check.mjs` once.
   - Do not rewrite clean paragraphs. Do not act on `WATCH` items; they are advisory (the source novel trips them too).
   - `prose-check.mjs` automatically respects `ALLOW:` rules in `novel/bible/taste.md`.
6. **Report and stop:**
   - Show the output file path, word count, and the checker summary line plus the `WATCH` count and at most 5 `WATCH` notes, listed for the author, not fixed.
   - Do NOT update `ledger.md`, `timeline.md`, or draft the next chapter until the author reviews and approves.
