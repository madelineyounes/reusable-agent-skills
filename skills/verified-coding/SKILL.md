---
name: verified-coding
description: "Use for a repository change with an observable outcome when you need to verify a fix, preserve a neighboring behavior, and hand back evidence for review."
---

# Verified coding

1. Find the instructions that apply to the files you will change. Identify the normal entry point and the repository's usual check command. Preserve changes already in the checkout.
2. Turn the requested outcome into a check you can run. For a bug, look for one case that fails before the edit and one existing behavior that should keep passing. Record their initial results if you can run them.
3. Change the code that owns the behavior. Keep the patch focused. Preserve the assertions you used to establish the baseline. If an assertion needs to change, explain which requested behavior changed.
4. Rerun the same checks through the normal entry point. Run the repository's relevant test or build command. Inspect the final diff for unrelated edits and verify any files the task says to preserve.
5. Report what changed and give the exact commands and observed outcomes. Distinguish failed checks, unavailable checks, and successful checks. If you hand work off, include the revision or diff, the remaining question, and the command that reproduces it.
