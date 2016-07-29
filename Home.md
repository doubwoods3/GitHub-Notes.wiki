Welcome to the GitHub-Notes wiki!

git config --global alias.lol "log --oneline --decorate --graph --all"


> ## Notes
### Workflow Review Project: GitHub Games
**Fork and Pull Workflow**
- There are two types of accounts on GitHub: User and Organization
- We are forking (copying to our own accout) from the organization [GitHub School](https://github.com/githubschool)
- Navigate to [the github-games repository](https://github.com/githubschool/github-games)
- Fork the repository by clicking the `fork` button on the top right hand side of the browser view
- Navigate to your own fork of the repository. At the top of the page, it should say `your-user-name/github-games`, NOT `githubschool/github-games`
- Clone your repository to your local environment by copying the HTTPS link in your browser and typing `git clone <your-URL>` into your terminal
- Type `cd github-pages` to enter the repository locally

**Make local changes**
- Create a new branch and checkout to the branch at the same time by typing `git checkout -b readme-update`
- Edit the `readme.md` file with your text editor so the link on line 5 reflects your username instead of `githubschool`
- Save those changes, and exit the text editor
- Type `git status` to see your current branch and current stages of each file

**Share changes to GitHub**
- Type `git add readme.md` to move your files from working to staging
- Type `git commit -m "update link in readme"` to move files to history
- To push the changes to the remote repository in the correct branch to reflect your local branch, type `git push -u readme-update`.
- See your changes on GitHub.com

**Change the colors**
- Checkout to the shape-colors branch: `git checkout shape-colors`.
- Open `inde.html` locally.
- Around line 115, change the colors of the block. 
- Save the file and close your text editor.
- Add the changes: `git add -A`
- Commit the changes: `git commit -m "Enter your commit message here"`
- Send changes up to GitHub: `git push`

**Create your Pull Request**
- On GitHub.com, navigate to your own repository of githubgames.
- Click 'pull request'. Make sure the fork is your own copy for both comparisons, and  the 'Base: gh-pages' and 'Compare: shape-colors'.
- Click 'Create pull request'.
- See that there's a merge conflict where normally there would be a big, green button.
- Update your remote: `git pull`
- We are going to do a 'reverse merge', merging the functional main branch into our feature branch to resolve the merge conflict.
- Merge changes locally: `git merge gh-pages`.
- Merge conflict! Open `inde.html` in your favorite text editor and look for the merge conflict markers. 
- Delete one copy of the code as well as the merge conflict markers. 
- Save and close.
- Type `git status` to see the current status of your files.
- Commit the changes: `git commit -m "Enter commit message"`.
- Push up to GitHub: `git push`.
- Checkout back to our main branch: `git checkout gh-pages`
- Merge our changes with a recursive merge: `git merge --no-ff shape-colors`
- Push the changes up to GitHub: `git push`
- Go back to GitHub.com to see how the merge conflict has updated on the pull request. 
- Merge the pull request and delete the branch.

**Clean up the local environment**
- Make sure you have all of the remote tracking branches: `git pull --prune`
- See what branches are merged: `git branch --merged`
- Delete branches that have been merged: `git branch -d shape-colors stats-update`

### Reverting Commits
- `git revert` creates a new commit that is the exact opposite of the selected commit. This is important to note when thinking about impact on history!
- Revert a commit by typing `git revert <first-4-of-commit#>`.

### Fixing the broken game
- See the commit history: `git lol`.
- Find the commit where index.html was renamed to inde.html and copy the first 4 characters of that commit ID
- Revert that commit: `git revert <first-4-characters>`.
- Complete the commit message in your text editor, save, and close.
- Push your local changes to the remote repository: `git push mygame`.
- See your working game by going to the new link in the README on you




> ### Rewriting History With Git Reset
- `git reset` moves the branch pointer along the current branch
- To practice, create a new branch: `git checkout -b <demo-branch-name>`
- Add text to the README with: `echo 'lorem ipsum' >> README.md`
- Commit these changes with `git commit -am"add first dummy line`
- Add more files
  - `echo 'a second line' >> README.md`
  - `git commit -am"a second line"`
  - `echo 'a third line' >> README.md`
  - `git commit -am"a third line"`
- See your recent log history: `git lga-5`
- Reset soft back to one of the earlier commits: `git reset --soft <first 4 of commit ID>`
- See that log: `git lga -5`
- Check our status to see what is staged: `git status`
- `git diff --staged`
- `git commit -m"add additional two lines"`
- `git reset soft` moves head and moves the files back to staging
- The default for `git reset` is `git reset --mixed`.
- Try it with `git reset <first four of commit ID>`
  - Don't forget to use `git lga -5` and `git status` to see how it works
- Now, let's use `git reset --hard <first 4 of commit ID>`
  - Warning: If you `git reset --hard` and there are uncommitted changes, they will be gone forever. :( 
- See how these changes work with `git log --oneline`, `git status`, and `cat README.md`

- In case you were worried that `git reset` had done some damage to your commits, you should know about `git reflog`
- `git reflog` shows every place your HEAD has been, including commits and resets. 
- This means you can `git reset` **back** to the commits you just got rid of!
- Warning: The commits in the reflog do not live forever!
  - Reflog information exists only 30-90 days based on your settings.
  - Reflog information is only local - not on the remote repository or any other collaborator's repositories


### Git cherry-pick
- This command, `git cherry-pick` is not part of the every-day workflow
- `git cherry-pick` will bring back specific commits that may have been undone with `git reset` 
- It's also used to grab a single commit off of a feature branch and replay it on master.
- Practice by typing `git cherry-pick <commit-ID>` of a commit that has been undone
- It's important to only use `git cherry-pick` with commits that have not been pushed to a remote repository as it changes the commit ID of the same information

### Merge Strategies: Rebase
**About Rebase**
- The `rebase` command enables you to modify your commit history in a variety of ways.
- For today’s class, we’ll be using interactive rebase: `git rebase --interactive`, or git `rebase -i` for short.
- Because changing your commit history can make things difficult for everyone else using the repository, it’s considered bad practice to rebase commits you’ve already pushed to a repository.

**Get ready to practice Rebase**
- Type `git checkout -b rebase-me`
- Create 2-3 new files on your branch (HINT: you can use `touch file1.md file2.md file3.md`)
- `Add` and `commit` each file seperately.
- Type `git checkout master`
- Create 2-3 new files on master (e.g. `touch file4.md file5.md file6.md`)
- Take a look at your history by typing `git log --oneline --graph --decorate --all`

**Begin the Rebase**
- Type `git checkout rebase-me`
- Start the merge by typing `git rebase -i master`
- Your text editor will open, allowing you to see the commits to be rebased
- Save and close the `rebase-todo`
- Watch your rebase happen on the Command Line

**Check it Out**
- See your cool changes by typing `git log --oneline --graph --decorate --all`
- Go back to master by typing `git checkout master`
- Merge your changes in to master by typing `git merge rebase-me`