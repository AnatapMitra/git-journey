This is a boilerplate on how to use git and github practices 

Git and GitHub Practical Boilerplate Tutorial
SSH setup, everyday workflows, branches, merging, pushing, pulling, and common fixes


# 0. Big Picture

Git is the version control system installed on your computer. GitHub is the remote hosting platform where your repository lives online. Your local repository and GitHub repository communicate through a remote, usually called origin.
Term | Meaning
--- | ---
Local repo | The project folder on your machine containing the hidden .git directory.
Remote repo | The copy of your repository on GitHub.
origin | The default name for the GitHub remote URL.
branch | A separate line of development, for example main, experiment, feature-login.
commit | A saved snapshot of your staged changes.
push | Send local commits to GitHub.
pull | Download and merge remote commits into your current local branch.
fetch | Download remote information without merging it into your current files.
merge | Combine one branch into another.

# 1. One-Time Setup for GitHub SSH

Recommended practice: use SSH for your own GitHub repositories. Once SSH is configured, clone, push, pull, and fetch all work without username/password prompts.

## 1.1 Check existing SSH keys

```
ls ~/.ssh
```
Look for files such as id_ed25519 and id_ed25519.pub. The .pub file is the public key; the file without .pub is private and should never be shared.

## 1.2 Create an SSH key if needed

```
ssh-keygen -t ed25519 -C "your_email@example.com"
```
Press Enter for the default path. You may set a passphrase, or leave it empty for convenience on your own machine.

## 1.3 Copy the public key

```
cat ~/.ssh/id_ed25519.pub
```
Copy the full line, including the email/comment at the end. That email is only a label for the key and is normal.

## 1.4 Add the key to GitHub

GitHub path: Settings -> SSH and GPG keys -> New SSH key. Paste the public key. Give it a title like MacBook Air SSH key.

## 1.5 Test SSH

```
ssh -T git@github.com
```
The first time, type yes when asked about authenticity. A successful message looks like: Hi username! You have successfully authenticated, but GitHub does not provide shell access.

# 2. One-Time Git Identity Setup

Git commits contain an author name and email. If GitHub email privacy is enabled, use your GitHub noreply email to avoid GH007 push rejection.

## 2.1 Find your GitHub noreply email

GitHub path: Settings -> Emails. Copy the email that looks like 12345678+USERNAME@users.noreply.github.com.

## 2.2 Set global Git identity

```
git config --global user.name "Anatap Mitra"
git config --global user.email "YOUR_NOREPLY_EMAIL@users.noreply.github.com"
```

## 2.3 Check identity

```
git config --global user.name
git config --global user.email
```
You can override this for only one repository by running the same commands without --global inside that repository.

# 3. SSH vs HTTPS

URL type | Example | Recommended use
--- | --- | ---
SSH | git@github.com:AnatapMitra/repo_name.git | Best for your own GitHub work after SSH setup.
HTTPS | https://github.com/AnatapMitra/repo_name.git | Works with tokens, but may trigger username/token problems.
If a repository remote is SSH, then git push, git pull, and git fetch all use SSH automatically. You choose SSH or HTTPS by the remote URL, not by the push command itself.
```
git remote -v
```
If you see https://..., convert it to SSH:
```
git remote set-url origin git@github.com:AnatapMitra/repo_name.git
```

# 4. Everyday Clean Workflow

Use this when local and GitHub are already connected and you are starting work for the day.
```
cd path/to/project

git status
git pull

# make changes

git status
git diff
git add .
git commit -m "Describe your change"
git push
```
If upstream is not set, use explicit branch names:
```
git pull origin main
git push origin main
```

# 5. Scenario A: Local and GitHub Already Exist, Both Up to Date

Goal: pull latest from GitHub, merge it into local, make changes, commit, and push.
```
cd path/to/project

git status
git remote -v
git pull origin main

# edit files

git status
git diff
git add .
git commit -m "Update project"
git push origin main
```
After you have previously used git push -u origin main, you can shorten to git pull and git push.

# 6. Scenario B: You Already Ran git init Locally and Now Want to Push to GitHub

Use this when your project is local, git init has already been done, and you have files/changes but no GitHub remote yet.
```
cd path/to/local_project

git status
git branch -M main

git config user.name "Anatap Mitra"
git config user.email "YOUR_NOREPLY_EMAIL@users.noreply.github.com"

git add .
git commit -m "Initial commit"
```
Then create an empty repository on GitHub. Do not initialize it with README, .gitignore, or license if your local project already has files.
```
git remote add origin git@github.com:AnatapMitra/repo_name.git
git remote -v
git push -u origin main
```
The -u option sets upstream, so future push/pull can be simply git push and git pull.

# 7. Scenario C: Clone a Repo First, Then Work

Use this when the GitHub repository already exists and you want to download it first.
```
cd ~/Desktop

git clone git@github.com:AnatapMitra/repo_name.git
cd repo_name

git remote -v
git status
git pull

# make changes

git status
git diff
git add .
git commit -m "Describe your change"
git push
```
Do not clone the same repo every day. Clone once. After that, go inside the existing folder and use git pull to get updates.

# 8. Branches: Working with More Than main


## 8.1 See branches

```
git branch
git branch -a
```
The branch with * is your current branch.

## 8.2 Create and switch to a new branch

```
git checkout -b experiment
```
Modern Git also supports:
```
git switch -c experiment
```

## 8.3 Switch branches

```
git checkout main
git checkout experiment
```
Or with newer syntax:
```
git switch main
git switch experiment
```

## 8.4 Push a branch first time

```
git checkout experiment

# make and commit changes
git add .
git commit -m "Work on experiment"

git push -u origin experiment
```
Shortcut for pushing the current branch first time:
```
git push -u origin HEAD
```
If you push main and experiment separately, GitHub will also have both branches. Pushing experiment does not change main until you merge it.

## 8.5 Push an already tracked branch

```
git push
```

## 8.6 Pull current branch

```
git pull
```

## 8.7 Merge a feature branch into main locally

```
git checkout main
git pull origin main
git merge experiment
git push origin main
```
On GitHub, the common alternative is to push the feature branch and open a Pull Request from experiment into main.

# 9. Pull, Fetch, and Merge

Command | What it does | When to use
--- | --- | ---
git fetch | Downloads remote branch information but does not modify your working files. | When you want to inspect remote changes first.
git pull | Runs fetch + merge for the current branch. | Normal daily sync before working.
git merge branch_name | Combines branch_name into your current branch. | When a feature branch is ready.

## 9.1 Inspect remote updates without merging

```
git fetch origin
git log --oneline --graph --decorate --all --max-count=20
```

## 9.2 Compare local main with remote main

```
git fetch origin
git log --oneline main..origin/main
```
This shows commits present on GitHub main but not in your local main.

# 10. Handling Merge Conflicts

A merge conflict happens when Git cannot automatically combine changes. Git marks the file with conflict markers.
```
<<<<<<< HEAD
Your local version
=======
Incoming version
>>>>>>> branch-name
```
Fix the file manually by keeping the correct final content, then run:
```
git status
git add conflicted_file.py
git commit
```
If the conflict happened during pull, committing after resolving finishes the merge. If it happened during rebase, use git rebase --continue instead.

# 11. Common Safety Habits

- Always run git status before add, commit, pull, merge, and push.
- Use git diff before committing so you know exactly what you changed.
- Pull before starting work, especially if multiple machines or collaborators use the repo.
- Commit related changes together, not a huge mixed commit.
- Use meaningful commit messages: Fix path bug, Add README, Implement data loader.
- Do not commit secrets, passwords, API keys, large datasets, checkpoints, or generated build folders.

# 12. .gitignore Basics

A .gitignore file tells Git which files should not be tracked. Create it at the project root.
```
touch .gitignore
```
Example Python/ML .gitignore:
```
__pycache__/
*.pyc
.env
.venv/
env/
.DS_Store
.ipynb_checkpoints/
outputs/
checkpoints/
*.pth
*.pt
*.ckpt
*.log
data/
datasets/
```
If a file was already tracked before adding it to .gitignore, remove it from tracking without deleting locally:
```
git rm --cached filename
git commit -m "Stop tracking generated file"
```

# 13. Viewing History

```
git log --oneline
git log --oneline --graph --decorate --all
```
Check recent commit authors/emails:
```
git log --format="%h %an <%ae>" -5
```
Show what changed in a commit:
```
git show COMMIT_HASH
```

# 14. Undoing and Fixing Mistakes


## 14.1 Undo unstaged local changes in one file

```
git restore filename
```

## 14.2 Unstage a staged file

```
git restore --staged filename
```

## 14.3 Amend the last commit message or author

```
git commit --amend
```
To reset author using the current configured name/email:
```
git commit --amend --reset-author --no-edit
```

## 14.4 Revert a pushed commit safely

```
git revert COMMIT_HASH
git push
```
Revert creates a new commit that undoes an earlier commit. It is safer than rewriting history after pushing.

## 14.5 Reset local branch to GitHub version - destructive

Use only when you intentionally want to discard local commits/changes and match GitHub exactly.
```
git fetch origin
git reset --hard origin/main
```

# 15. Fixing the Issues You Encountered


## 15.1 Invalid username or token

Symptom: Git asks for Username for https://github.com and then fails with password authentication not supported. Cause: remote URL is HTTPS or saved token is invalid.
```
git remote -v
git remote set-url origin git@github.com:AnatapMitra/repo_name.git
ssh -T git@github.com
git push
```

## 15.2 SSH key added but Git still asks username/password

Cause: the repo remote is still HTTPS. Adding SSH key is not enough. Convert origin to SSH.
```
git remote set-url origin git@github.com:AnatapMitra/repo_name.git
```

## 15.3 GH007: push would publish a private email address

Cause: commits contain your private email while GitHub email privacy is enabled. Use GitHub noreply email and rewrite unpushed commits.
```
git config user.email "YOUR_NOREPLY_EMAIL@users.noreply.github.com"

git log --format="%h %an <%ae>" origin/main..HEAD

git rebase -i --exec 'git commit --amend --no-edit --reset-author' origin/main

git push origin main
```
If only one unpushed commit exists, this is enough:
```
git commit --amend --reset-author --no-edit
git push origin main
```

# 16. Recommended Boilerplate Commands


## 16.1 New local project to GitHub

```
cd path/to/project
git init
git branch -M main
git add .
git commit -m "Initial commit"
git remote add origin git@github.com:AnatapMitra/repo_name.git
git push -u origin main
```

## 16.2 Existing GitHub repo to local

```
cd ~/Desktop
git clone git@github.com:AnatapMitra/repo_name.git
cd repo_name
git status
git pull
```

## 16.3 Daily work

```
cd path/to/project
git status
git pull

# edit files

git status
git diff
git add .
git commit -m "Describe your change"
git push
```

## 16.4 New branch workflow

```
git checkout -b feature-name

# edit files

git add .
git commit -m "Add feature"
git push -u origin HEAD
```

## 16.5 Merge feature into main

```
git checkout main
git pull origin main
git merge feature-name
git push origin main
```

# 17. Good Branching Practice

- Keep main stable. Use feature branches for experiments or incomplete work.
- Name branches clearly: feature/readme-update, fix/image-path, experiment/qformer-loss.
- Push feature branches to GitHub if you want backup or collaboration.
- Merge into main only when the work is ready.
- Delete old branches after merging if they are no longer useful.
```
git branch -d feature-name
git push origin --delete feature-name
```

# 18. Clean Mental Model

Your current branch decides what git push and git pull operate on. Your remote URL decides whether Git uses SSH or HTTPS. Your commit email decides whether GitHub accepts the push when email privacy is enabled.
Question | Command
--- | ---
Where am I? | pwd
Is this a Git repo? | git status
Which branch am I on? | git branch
What remote is connected? | git remote -v
What changed? | git diff
What is staged? | git diff --staged
What commits exist? | git log --oneline --graph --decorate --all
What email will commits use? | git config user.email

# 19. Minimal Cheat Sheet

```
git status                         # inspect current state
git add .                          # stage all changes
git commit -m "message"             # create commit
git push                           # upload current branch
git pull                           # download + merge current branch
git fetch                          # download remote info only
git branch                         # list local branches
git checkout -b new_branch          # create and switch branch
git checkout branch_name            # switch branch
git merge branch_name               # merge into current branch
git remote -v                       # show remote URL
git log --oneline --graph --all     # compact history
```
End of boilerplate. Recommended default: SSH remote + GitHub noreply email + pull before work + status/diff before commit + push the branch you are currently working on.
