# Week 6 – Advanced Git Branching and History

## Objectives
- Practice `git rebase` on a feature branch and compare it with merging.
- Use `git cherry-pick` to apply one commit to another branch.
- Clean up commit history with `git rebase -i` by squashing and reordering commits.

## Project Structure

```text
Week-06-Advanced-Git-Branching-History/
├── README.md
├── src/
│   ├── app.py
│   └── feature.py
└── practice-notes/
    └── commands.md
```

## 1. Rebase a Feature Branch

Initialize and create the first commit:

```bash
git init
git add .
git commit -m "Initial project setup"
git branch -M main
git switch -c feature/greeting
```

Edit `src/app.py` and add:

```python
def welcome_message(name):
    return f"Welcome, {name}. Keep learning Git!"
```

Commit the feature:

```bash
git add src/app.py
git commit -m "Add welcome message"
```

Now make a separate commit on `main`:

```bash
git switch main
```

Add this function to `src/app.py`:

```python
def app_version():
    return "Version 1.0"
```

Then commit:

```bash
git add src/app.py
git commit -m "Add application version"
```

Rebase the feature branch on main:

```bash
git switch feature/greeting
git rebase main
git log --oneline --graph --all
```

Finish by fast-forwarding main:

```bash
git switch main
git merge feature/greeting
```

## 2. Compare with Merge

For a fair comparison, recreate the same starting commits in a fresh practice repository (or a fresh clone before rebasing). Then use:

```bash
git switch main
git merge feature/greeting
git log --oneline --graph --all
```

**Difference:** Rebase replays feature commits on top of the target branch and creates a linear history with new commit IDs. Merge preserves the branch history and may create a merge commit.

## 3. Cherry-pick One Commit

Create a branch and add a small feature:

```bash
git switch -c feature/tax-helper
```

Add this function to `src/feature.py`:

```python
def calculate_tax(amount, rate):
    return amount * rate
```

Commit it:

```bash
git add src/feature.py
git commit -m "Add tax calculation helper"
git log --oneline
```

Copy the commit hash, switch to the destination branch, and apply that one commit:

```bash
git switch main
git cherry-pick COMMIT_ID
```

Replace `COMMIT_ID` with the real hash. Verify:

```bash
git log --oneline --graph --all
```

Cherry-pick applies the selected change as a new commit on the current branch. The original commit remains on its source branch.

## 4. Interactive Rebase – Squash and Reorder

Create three commits on a practice branch. Make a small edit to `src/app.py` before each commit:

```bash
git switch -c practice/cleanup
git add src/app.py
git commit -m "Add first greeting change"
```

Make another small edit and commit:

```bash
git add src/app.py
git commit -m "Update greeting text"
```

Make a third small edit and commit:

```bash
git add src/app.py
git commit -m "Fix greeting output"
```

Start interactive rebase:

```bash
git rebase -i HEAD~3
```

The editor lists commits oldest to newest. Keep the first as `pick` and change the next two from `pick` to `squash` (or `s`). Save and close, then enter the combined commit message.

To reorder commits, run `git rebase -i HEAD~3` again and move the commit lines into the desired order. Save and close. Reordering may cause conflicts if commits depend on one another.

Check the result:

```bash
git log --oneline --graph
```

**Warning:** Interactive rebase rewrites history. Use it on local commits that have not been shared with others.

## Conflict Handling

If a rebase or cherry-pick reports conflicts:

1. Run `git status`.
2. Edit the conflicted files and resolve conflict markers.
3. Stage the resolved files using `git add <file>`.
4. Continue with `git rebase --continue` or `git cherry-pick --continue`.

Abort if needed:

```bash
git rebase --abort
git cherry-pick --abort
```

## Submission Checklist

- [ ] Practiced rebase on a feature branch.
- [ ] Compared rebase and merge commit graphs.
- [ ] Cherry-picked one commit to another branch.
- [ ] Squashed commits using interactive rebase.
- [ ] Reordered commits using interactive rebase.
- [ ] Updated `practice-notes/commands.md`.
- [ ] Added screenshots of your actual terminal output.
- [ ] Pushed the project to GitHub.

## Suggested Screenshots

Create a `screenshots/` folder and add your own actual terminal screenshots:

- `01-rebase-history.png`
- `02-merge-history.png`
- `03-cherry-pick.png`
- `04-interactive-rebase.png`

Do not use fabricated screenshots; capture the commands and results from your own terminal.

## GitHub Submission

Suggested repository name: `Week-06-Advanced-Git-Branching-History`

```bash
git add .
git commit -m "Add Week 6 advanced Git practice"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

If the repository is already initialized, do not run `git init` again. Replace the remote URL with your own GitHub repository URL.
