Test1
"TASK: Create a repo, make 3 commits on a feature branch, and merge it into main through a pull request.
CHECK: History shows the branch and the merge; nothing pushed straight to main."


Test2
"TASK: Make two branches edit the same line, then resolve the merge conflict.
CHECK: Conflict markers are removed, the file still works, and the merge is committed."


Test3
"TASK: You committed a password two commits ago. Remove it and explain what else you must do.
CHECK: Amend/reset or revert plus .gitignore; rotate the secret because history keeps it."


Test4
"TASK: Squash your last 4 commits into one with an interactive rebase. When should you NOT rebase?
CHECK: git rebase -i; never rebase commits already shared with others."


Test5
"TASK: Find the commit that introduced a bug using git bisect.
CHECK: Mark good/bad commits until it names the culprit; finish with git bisect reset."
