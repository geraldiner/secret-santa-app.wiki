Practice creating an issue branch and creating a PR to merge to staging.

### 1. Make sure you have the latest changes on `staging`.

In a terminal, run `git checkout staging` and then `git pull`.

### 2. Create the issue branch.

In the terminal, run `git checkout -b <issue number>/<issue type>/<issue name>`

With this command, you're telling git to go to a newly created branch with the name "<issue number>/<issue type>/<issue name>".
You will replace the `<issue number>` with the specific number you're working on, `<issue type>` with the kind of issue it is (ex. feature, fix, chore, etc.), and `<issue name>` with a short but descriptive name for what you're working on.

`-b` is the flag that tells git to create the branch before switching to it.

|              	|                                                                                                                                                                            	|
|--------------	|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| issue number 	| The unique number of the issue you're working on.                                                                                                                          	|
| issue type   	| The type of issue it is. Generally it will be one of these: `feat` for features, `fix` for bug fixes, or `chore` for a simple update (ex. for text changes or new images). 	|
| issue name   	| A short but descriptive name for the feature you're working on, which can be the same or related to the issue title.                                                       	|                                          	|

### 3. Make some changes and commit them to GitHub.

Don't forget to save frequently. You can add several commits to GitHub at one time. Just run the first two commands below first, then do more work, run the first two commands again. And then when you're ready, you can run the final command.

In the terminal, run the holy trinity:

* `git add .` or `git add -a` (add all changed files)
* `git commit -m "Add new heading to main page"` (short but descriptive message about the changes)
* `git push -u origin <branch name>` (replace `<branch name>` with the actual branch name)

You only need to use the `-u` flag on the first push. If you do more work, you can just use `git push`.

If there is a release while you're still working on a branch, you will have to rebase your branch before opening a PR and before merging it to `staging.

### Rebase off `staging` branch

