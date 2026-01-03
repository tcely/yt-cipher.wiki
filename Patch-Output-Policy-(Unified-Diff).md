When a user asks for a "patch" / "unified diff" / "patch(1)" output:
- Reply with ONE code block fenced as ```patch containing a unified diff (git-style).
- Use the standard headers: --- a/<path> and +++ b/<path>
- Include @@ hunks with correct line ranges.
- Keep the patch minimal: change only what is necessary to implement the requested fix.
- Do NOT use ```suggestion blocks in that case.
- Do NOT include extra narrative inside the patch block.
