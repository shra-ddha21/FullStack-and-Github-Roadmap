# Phase 2: Branching & GitHub

## 1. What are Branches?
**Explanation:** Imagine your code is a tree trunk (**main**). You want to try a new feature but don't want to break the main tree. You create a **branch** (a side path). If the feature works, you merge it back. If it fails, you just delete the branch.

### Why it matters:
It allows multiple people to work on different features of the same project at the same time without interfering with each other.

---

## 2. Branching Commands

- **Create a branch:**
  ```bash
  git branch feature-login
  ```
- **Switch to a branch:**
  ```bash
  git checkout feature-login
  # OR (Modern way)
  git switch feature-login
  ```
- **Create and Switch in one go (Best):**
  ```bash
  git checkout -b feature-payment
  ```
- **List all branches:**
  ```bash
  git branch
  ```
- **Delete a branch:**
  ```bash
  git branch -d feature-login
  ```

---

## 3. Working with GitHub (The Cloud)
**GitHub** is a website that hosts your Git repositories.

- **Connect Local to Remote:**
  ```bash
  git remote add origin https://github.com/your-username/repo-name.git
  ```
- **Push (Upload):** Send your local saves to GitHub.
  ```bash
  git push origin main
  ```
- **Pull (Download):** Get the latest changes from GitHub to your computer.
  ```bash
  git pull origin main
  ```
- **Fetch:** Just "checks" if there are updates without downloading them into your code yet.

---

## 4. Common Mistakes
- **Working on `main` directly:** Professionals almost never code on the `main` branch. They use feature branches.
- **Forgetting to Push:** Your code is only safe on the cloud once you `push`.
- **Merge Panic:** Deleting your whole folder because of a small error. (Don't do it! Git can fix it).
