Deno and typescript are mostly used.

As such, new code is expected to cleanly pass:

- `deno fmt --check`
- `deno lint`


[Patches](Patch-Output-Policy-(Unified-Diff))
***

When working with patch files, they should at a minimum be useful for patch(1) and better yet `git apply`.

An example of such a patch is usually obtained by running `git show` in the repository.
