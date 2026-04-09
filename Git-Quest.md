# Git Quest Challenge - Command Reference

This file documents all commands executed during the Git Quest challenge for reference and learning purposes.

## Phase 1: Initialization & Configuration

1. `git --version` - Confirmed Git installation and version
2. `git config --global user.name "Md Sakibul Islam"` - Set global user name
3. `git config --global user.email "msis3@kth.se"` - Set global user email
4. `git init team-notes` - Initialized the repository
5. `git add .` - Staged all files for commit
6. `git commit -m "Initial commit"` - Created the first commit

## Phase 2: Repository Inspection

7. `git status` - Checked repository status with uncommitted changes
8. `git diff README.md` - Inspected specific file changes
9. `git log --oneline -5` - Viewed last 5 commits in compact format
10. `git show HEAD` - Displayed full details of HEAD commit

## Phase 3: Branching Strategy

11. `git checkout -b feature/readme-update` - Created and switched to feature branch
12. `git add README.md` - Staged README changes
13. `git commit -m "docs: Add Task 5 update notes to README"` - Committed feature changes
14. `git checkout main` - Switched back to main branch
15. `git merge feature/readme-update` - Merged feature branch to main

## Common Git Workflows

### Making Changes
```
git status                                    # Check what's changed
git add <file>                               # Stage specific file
git diff <file>                              # Preview changes
git commit -m "type: description"            # Commit with message
```

### Working with Branches
```
git checkout -b <branch-name>                # Create and switch branch
git checkout <branch-name>                   # Switch to existing branch
git merge <branch-name>                      # Merge branch to current
git branch -l                                # List all branches
```

### Reviewing History
```
git log --oneline -n <count>                 # Show recent commits
git show <commit>                            # Show commit details
git blame <file>                             # Show who changed each line
```

## Commit Message Convention

Following conventional commits:
- `feat:` - New feature
- `docs:` - Documentation changes
- `fix:` - Bug fixes
- `refactor:` - Code refactoring
- `test:` - Test additions/updates

---

*Last Updated: April 9, 2026*
*All commands executed and verified during Git Quest Programming Challenge*

## Phase 4: Interactive Staging with git add -p

16. `git add -p` - Started interactive staging mode
    - Allows per-hunk staging decisions
    - Useful for splitting unrelated changes into separate commits
    - Commands: y (yes), n (no), s (split), e (edit), ? (help)
