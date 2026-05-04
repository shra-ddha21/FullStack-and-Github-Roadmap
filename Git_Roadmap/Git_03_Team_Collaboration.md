# Phase 3: Team Collaboration Workflow

This is how developers at companies like Google, Meta, and startups work together.

## 1. Fork vs Clone
- **Clone:** You have direct access to the project. You download it to work on it.
- **Fork:** You don't have access (like an Open Source project). You create a *personal copy* on your GitHub, make changes, and then ask the owner to accept them.

---

## 2. The Pull Request (PR) Workflow
This is the "Golden Standard" for collaboration.

1. **Sync:** Pull the latest code from `main`.
2. **Branch:** Create a new branch `git checkout -b feat-header`.
3. **Code:** Make your changes and commit them.
4. **Push:** `git push origin feat-header`.
5. **PR:** Go to GitHub and click **"New Pull Request"**.
6. **Review:** Your teammates look at your code, leave comments, and ask for changes.
7. **Merge:** Once approved, your code is merged into `main`.

---

## 3. Code Review Etiquette
- **As a Submitter:** Don't take feedback personally. It's about the code, not you.
- **As a Reviewer:** Be kind. Point out *why* something should change, not just *that* it should change.

---

## 4. Approving & Requesting Changes
On GitHub, a reviewer can:
- **Comment:** General questions.
- **Approve:** "Looks good to me (LGTM)!"
- **Request Changes:** "You need to fix this bug before we merge."

---

## 5. Real-World Scenario
You are hired to add a "Forgot Password" feature.
- You create a branch `task-forgot-password`.
- You push it and open a PR.
- A senior engineer says "Hey, use a more secure hashing library."
- You update your code, push again, and they click **Merge**.
- Success! Your code is now live.
