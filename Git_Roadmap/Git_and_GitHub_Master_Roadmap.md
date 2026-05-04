# 🐙 Git & GitHub Master Roadmap

A complete, technical guide to mastering Version Control and Team Collaboration for professional software engineering.

---

## 🏗️ Phase 1: Git Basics (Local Workflow)
**Timeline:** Week 1 (Days 1-3)

### 📋 Detailed Topics:
- **What is Git:** Version Control vs File Saving, The ".git" folder.
- **Environment Setup:** Installing Git, `git config` (User name/Email).
- **Initialization:** `git init` (Creating a repo), `git clone` (Downloading a repo).
- **The Three States:** Working Directory, Staging Area, Repository.
- **Core Commands:**
    - `git status`: Checking file states.
    - `git add`: Staging specific files vs all files (`git add .`).
    - `git commit -m`: Creating permanent snapshots.
    - `git log`: Viewing history (Oneline, Graph views).
- **Undoing Changes:** `git checkout -- <file>` (Discarding local changes).
- **Excluding Files:** `.gitignore` syntax and best practices.

### 🔗 Dependencies:
- Basic understanding of the Command Line / Terminal.

### 🛠️ Projects to Master:
- **Local History Lab:** Create a project, make 10 commits with different file changes, and navigate between versions using `git log`.

---

## 🌿 Phase 2: Branching & Cloud Sync (GitHub)
**Timeline:** Week 1 (Days 4-7)

### 📋 Detailed Topics:
- **What are Branches:** Isolation of features, The "Main" branch concept.
- **Branch Management:**
    - `git branch`: Listing and creating branches.
    - `git checkout` / `git switch`: Moving between branches.
    - `git checkout -b`: Creating and switching in one step.
    - `git branch -d`: Deleting branches safely.
- **Remote Repositories:** Creating repos on GitHub.
- **Connecting to Cloud:** `git remote add origin`, `git remote -v`.
- **Syncing Data:**
    - `git push`: Sending local commits to GitHub.
    - `git pull`: Fetching and merging remote changes.
    - `git fetch`: Inspecting remote changes without merging.

### 🔗 Dependencies:
- **Phase 1 Completion:** Mastery of Add/Commit/Status.

### 🛠️ Projects to Master:
- **Feature Branch Lab:** Build a small HTML site where every new page is developed on a separate branch and then merged into `main`.

---

## 🤝 Phase 3: Team Collaboration (Professional Workflow)
**Timeline:** Week 2 (Days 1-4)

### 📋 Detailed Topics:
- **Collaboration Models:**
    - **Forking:** Creating a personal copy of an external project.
    - **Cloning:** Direct access workflow.
- **The Pull Request (PR) Process:**
    - Opening a PR on GitHub.
    - Writing effective PR descriptions.
    - Link PRs to Issues (using "closes #1").
- **Code Reviews:**
    - Reviewing code diffs.
    - Leaving constructive comments.
    - Approving, Commenting, or Requesting Changes.
- **Merging Strategies:** Merge Commits, Squash and Merge.
- **GitHub Strategy:** "Green Square" consistency, Meaningful commit messages.

### 🔗 Dependencies:
- **Phase 2 Completion:** Understanding of Push/Pull and Branching.

### 🛠️ Projects to Master:
- **Open Source Simulation:** Find a friend's repo (or create a second account), Fork it, make a change, and submit a professional Pull Request.

---

## ⚔️ Phase 4: Merge Conflicts & Advanced Git
**Timeline:** Week 2 (Days 5-7)

### 📋 Detailed Topics:
- **Merge Conflicts:** Why they happen (Parallel edits on the same line).
- **Conflict Resolution:**
    - Reading conflict markers (`<<<<`, `====`, `>>>>`).
    - Resolving in VS Code vs Command Line.
    - Completing the merge with `git add` and `git commit`.
- **The Temporary Pocket:** `git stash`, `git stash pop`, `git stash list`.
- **Time Travel (Advanced Undoing):**
    - `git revert`: Safe undoing via a new commit.
    - `git reset` (Soft vs Hard): Deleting commits (Internal use only).
- **Clean History:** `git rebase` basics, `git cherry-pick` (Applying specific commits).

### 🔗 Dependencies:
- **Phase 3 Completion:** Experience with PRs and basic merging.

### 🛠️ Projects to Master:
- **Conflict Lab:** Intentionally create a conflict by editing the same line in two branches, and resolve it manually.

---

## ✅ Git Mastery Checklist
- [ ] Initialize and Clone repos
- [ ] Understand the Staging Area vs Commit
- [ ] Use `.gitignore` effectively
- [ ] Create and Manage Feature Branches
- [ ] Push/Pull/Fetch from GitHub
- [ ] Open and Manage professional Pull Requests
- [ ] Perform Code Reviews
- [ ] Resolve Merge Conflicts confidently
- [ ] Use `git stash` for temporary work
- [ ] Understand Revert vs Reset
