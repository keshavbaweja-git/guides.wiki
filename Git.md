|Description|Command|
|-----------|-------|
|Clone a repo|`git clone <repo_url>`|
|Show remote url|`git remote show origin` <br> `git config --get remote.origin.url`|
|Set remote|`git remote add origin <remote_url>`|
|List all branches|`git branch --all`|
|List branch with upstream branch|`git branch -vv`|
|Set upstream branch|`git branch --set-upstream-to origin/<remote_branch_name>`|
|Checkout remote branch|`git fetch <br> git checkout <remote_branch_name>`|
|Checkout remote branch|`git checkout --track origin/<remote_branch_name>`|
|Delete a local branch|`git branch -d <local_branch_name>`|
|Delete a remote branch|`git push origin --delete <remote_branch_name>`|
|Revert changes made to working copy(not yet staged)|`git checkout .`|
|Remove untracked files and directories|`git clean -fd`|
|Hard reset local repo|`git fetch origin` <br> `git reset --hard origin/master`|
|Create a tag|`git tag -a <tag_name> -m "comment"`|
|Push all tags|`git push origin --tags`|
|Push a specific tags|`git push origin <tag_name>`|
|List files in a commit|`git diff-tree --no-commit-id --name-only -r <commit_id>`|

