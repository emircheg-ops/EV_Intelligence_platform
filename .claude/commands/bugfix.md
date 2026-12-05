---
description: Triage findings into Jira bugs and fix open bugs (highest severity first)
argument-hint: "[SCRUM-<bug key> | findings text | empty = all open bugs]"
---

Input: $ARGUMENTS

1. If the input contains raw findings (test output, alert, user report), delegate to `bug-reporter` to create/deduplicate the bug Tasks.
2. Determine the bugs to fix: the given key, or all open Tasks with label `bug` in SCRUM, ordered sev1 → sev4.
3. For each bug, delegate to `bug-fixer`. Run independent bugs in parallel only if they touch different modules.
4. Summarise: bug key | severity | root cause | PR | status. Remind the human that PRs need review/merge, then `deployer` and `qa-tester` verify the fix before bugs move to Done.
