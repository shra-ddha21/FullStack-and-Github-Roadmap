# Phase 4: Merge Conflicts & Advanced Git

## 1. What is a Merge Conflict?
**Explanation:** Imagine two people edit the **exact same line** of the same file and try to save it. Git gets confused and says: *"I don't know which version to keep. You decide!"*

---

## 2. Step-by-Step Conflict Resolution
When a conflict happens, Git will pause the merge and mark the file like this:

```text
<<<<<<< HEAD
Our version (the one currently on your branch)
=======
Their version (the one you are trying to merge in)
>>>>>>> branch-name
```

### How to fix it:
1. Open the file in VS Code.
2. Choose which part to keep (or keep both).
3. Delete the `<<<<`, `====`, and `>>>>` markers.
4. Save the file.
5. Run `git add .`
6. Run `git commit -m "chore: resolve merge conflict"`

---

## 3. Advanced Tools

### `git stash` (The Temporary Pocket)
- **Scenario:** You're in the middle of a feature, and your boss says "Fix this emergency bug NOW!"
- **Solution:** `git stash` hides your current work. You fix the bug, then `git stash pop` to bring your work back.

### `git reset` vs `git revert`
- **Reset:** "Delete the last commit like it never happened." (Dangerous if you already pushed).
- **Revert:** "Create a NEW commit that does the exact opposite of the last commit." (Safe way to undo changes).

### `git rebase`
- **Explanation:** Instead of a "Merge Commit," it moves your whole branch to the tip of the `main` branch. It keeps a cleaner, linear history.

### `git cherry-pick`
- **Explanation:** You see a specific commit on another branch and you want ONLY that commit on your branch.
- **Command:** `git cherry-pick <commit-hash>`

---

## 4. Merge vs Rebase (Basic Rule)
- Use **Merge** to bring features into `main`.
- Use **Rebase** to keep your feature branch updated with the latest changes from `main`.
