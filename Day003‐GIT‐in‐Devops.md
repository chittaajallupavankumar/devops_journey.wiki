#  1. Affirmation of the Day: 

**_I am becoming a Git expert – version control is the foundation of modern DevOps._**


# 2. Core concepts of GIT :

1. Repository = project folder with history
1. Commit = snapshot of changes + message
1. Branch = independent line of development (main/master is default)
1. Staging area = what you select to commit (git add)
1. Remote = GitHub (origin)

# 3. Git Introduction – Commits & Branching

## Git Basics Recap
- Git: Distributed version control system.
- Tracks changes, enables collaboration, rollback, branching.

## Key Git Workflow
1. Modify files
2. `git add <file>` → stage changes
3. `git commit -m "message"` → create snapshot
4. `git push` → send to remote (GitHub)

## Important Commands
| Command                    | Purpose                              | Example                              |
|----------------------------|--------------------------------------|--------------------------------------|
| git status                | See what's changed/staged            | git status                           |
| git add <file>            | Stage file for commit                | git add notes/day3.md                |
| git add .                 | Stage all changes                    | git add .                            |
| git commit -m "msg"       | Commit staged changes                | git commit -m "Add Day 3 notes"      |
| git log                   | View commit history                  | git log --oneline                    |
| git branch                | List branches                        | git branch                           |
| git branch <name>         | Create new branch                    | git branch feature-login             |
| git checkout <branch>     | Switch branch                        | git checkout feature-login           |
| git switch <branch>       | Modern alternative to checkout       | git switch main                      |
| git checkout -b <name>    | Create + switch to new branch        | git checkout -b day3-practice        |
| git merge <branch>        | Merge branch into current            | git merge feature-login              |
| git push origin <branch>  | Push branch to GitHub                | git push origin main                 |

## Why Branching?
- Work on features/bugs without breaking main code.
- Standard flow: main → create feature branch → work → PR → merge.

## Best Practices
- Commit often, small logical changes.
- Write clear commit messages (imperative mood: "Add X", "Fix Y").
- Never commit sensitive data (use .gitignore).