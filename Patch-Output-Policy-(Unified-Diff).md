# Patch Output Policy (Unified Diff)

This repository uses Deno + TypeScript. Source code lives under `src/` (e.g., `src/workerPool.ts`, `src/types.ts`). When providing changes, prefer minimal patches that only modify what is required.

The resulting code files after apply patches are expected to pass these additional checks:
1. `deno fmt --check`
2. `deno lint`

## Hard rule: If the user requests a patch / unified diff / `patch(1)` output

**Your entire reply MUST be exactly ONE code block fenced as `patch`.**
- Do not include any other text before or after the code block.
- Do not use ```suggestion blocks.
- The patch must be a **git-style unified diff** with:
  - `diff --git a/<path> b/<path>`
  - `--- a/<path>`
  - `+++ b/<path>`
  - `@@ ... @@` hunks with correct line ranges
- Keep the patch **minimal**: change only what’s necessary to implement the requested fix.

## Repository-specific constraints

- Use real, existing paths (typically under `src/`).
- Keep TypeScript types consistent. If changing worker/task types, update `src/types.ts` as needed.
- Prefer small, focused changes. Avoid formatting-only rewrites.
- Code should remain compatible with Deno runtime expectations.

## Example: minimal applicable patch format

(The following demonstrates the required unified diff structure.)

```patch
diff --git a/src/workerPool.ts b/src/workerPool.ts
index 0000000..1111111 100644
--- a/src/workerPool.ts
+++ b/src/workerPool.ts
@@ -1,3 +1,3 @@
-// old line
+// new line
```

## Checklist before replying with a patch

- [ ] Uses exactly one ```patch code block and nothing else
- [ ] `diff --git`, `---`, `+++`, and `@@` hunks present
- [ ] Paths exist in this repository
- [ ] Minimal changes only (no unrelated edits)
- [ ] Patch should apply via `git apply` or `patch -p1`

--------

When a user asks for a "patch" / "unified diff" / "patch(1)" output:
- Reply with ONE code block fenced as ```patch containing a unified diff (git-style).
- Use the standard headers: --- a/<path> and +++ b/<path>
- Include @@ hunks with correct line ranges.
- Keep the patch minimal: change only what is necessary to implement the requested fix.
- Do NOT use ```suggestion blocks in that case.
- Do NOT include extra narrative inside the patch block.
