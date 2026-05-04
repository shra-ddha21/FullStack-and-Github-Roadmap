# Best Practices & Hands-on Exercises

## 🛡 Git Best Practices

### 1. Commit Message Standards
Bad: `git commit -m "fixed stuff"`
Good: `git commit -m "fix: resolve login button alignment on mobile"`

**The Conventional Commits Format:**
- `feat:` A new feature.
- `fix:` A bug fix.
- `docs:` Documentation only.
- `chore:` Updating build tasks, package manager configs, etc.

### 2. Branch Naming
- `feature/name-of-feature`
- `bugfix/issue-description`
- `hotfix/emergency-fix`

### 3. Commit Often, Push Daily
Small commits are easier to debug than one giant commit that changes 50 files.

---

## 🏋️ Hands-on Exercises

### Exercise 1: The Basics
1. Create a folder named `git-practice`.
2. Initialize Git.
3. Create a file `hello.txt` and write "Hello World".
4. Add and commit with message `feat: initial commit`.
5. Check `git log`.

### Exercise 2: Branching
1. Create a branch `new-style`.
2. Switch to it.
3. Create `style.css`.
4. Commit it.
5. Switch back to `main`. (Notice `style.css` disappears! That's Git working).

### Exercise 3: The PR Simulation (Solo)
1. Create a Repo on GitHub.
2. Push your local `main` branch.
3. Create a feature branch locally, add a file, and push that branch.
4. Go to GitHub and open a Pull Request.
5. Merge it yourself on the website.

---

## 🤝 Real-World Team Workflow (Example)
**The Scenario:** You and a friend are building a Portfolio.

1. **Friend** creates the repo on GitHub and adds you as a "Collaborator."
2. **You** `git clone` the repo.
3. **You** create a branch `feat/about-section`.
4. **Friend** creates a branch `feat/contact-form`.
5. **You** finish and push your branch.
6. **You** open a PR on GitHub.
7. **Friend** reviews your code, leaves a comment "Add a profile picture," and you update it.
8. **Friend** approves and merges.
9. **Friend** now runs `git pull origin main` to get your About section before they finish their Contact form.

**This is how software is built.**
