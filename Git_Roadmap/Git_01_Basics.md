# Phase 1: Git Basics (The Foundation)

## 1. What is Version Control?
**Explanation:** Imagine you are writing a book. Instead of saving files like `book_v1.docx`, `book_v2_final.docx`, `book_v3_really_final.docx`, Git keeps **one** file and remembers every single change you ever made. You can travel back to any "save point."

---

## 2. Repositories (Local vs Remote)
- **Local Repo:** A folder on your computer that Git is watching.
- **Remote Repo:** A copy of that folder hosted on the internet (GitHub/GitLab).

---

## 3. Essential Commands

### `git init`
- **What:** Initializes a new Git repository in your current folder.
- **Usage:** Run this once at the start of a new project.
- **Command:**
  ```bash
  git init
  ```

### `git clone`
- **What:** Downloads an existing repository from the internet to your computer.
- **Command:**
  ```bash
  git clone https://github.com/username/project.git
  ```

### `git status`
- **What:** Shows you which files Git is watching and which ones have changes.
- **Important:** Run this command **constantly**. It tells you exactly what's happening.

### `git add`
- **What:** Tells Git "I want to include these changes in my next save." (Moving files to the **Staging Area**).
- **Commands:**
  ```bash
  git add index.html      # Add one file
  git add .               # Add all changed files
  ```

### `git commit`
- **What:** Creates a permanent "Save Point" (Commit) in history.
- **Example:**
  ```bash
  git commit -m "feat: add login form"
  ```

### `git log`
- **What:** Shows the history of all your "Save Points."

---

## 4. The `.gitignore` File
**Explanation:** Some files (like passwords, secret keys, or huge folders like `node_modules`) should **never** be saved to Git. 
- Create a file named `.gitignore`.
- Write the names of files/folders inside it.
- **Mistake to Avoid:** Committing `.env` files with secret passwords.

---

## 5. Real-World Usage Scenario
You start a new project today. You run `git init`. You create `index.html`. You run `git add .` then `git commit -m "initial commit"`. Now your project's birth is recorded forever.
