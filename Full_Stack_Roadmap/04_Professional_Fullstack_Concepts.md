# Phase 4: Professional Full-Stack Concepts (Weeks 9-11)

Connecting the pieces and making the application "Production-Ready."

## 1. Authentication & Authorization
### Concepts to Learn
- **JWT (JSON Web Tokens):** Issuing, verifying, and refreshing tokens.
- **Bcrypt:** Password hashing and security.
- **Cookies vs LocalStorage:** Where to store tokens (Security implications).
- **RBAC (Role-Based Access Control):** Admin vs User permissions.
- **OAuth:** "Login with Google/GitHub" (using Passport.js or Firebase).

### Why it is important
Security is non-negotiable. Protecting user data is the most critical responsibility of a full-stack developer.

### Practical Tasks
- **Mini-Project:** Build a Login/Sign-up system with password hashing.
- **Challenge:** Create a "Private Route" in React that only authenticated users can access.

---

## 2. Full-Stack Integration
### Concepts to Learn
- **CORS:** Handling cross-origin requests.
- **Proxying:** Connecting React Dev Server to Express.
- **Loading States & Toasts:** Improving UX during API calls (React Hot Toast).
- **File Uploads:** Using Multer (local) or Cloudinary (cloud).

### Why it is important
Integration is where most bugs happen. Learning how to handle errors gracefully across the stack is key.

### Practical Tasks
- **Mini-Project:** Build a "Profile Picture" upload feature.
- **Challenge:** Implement a "Search-as-you-type" feature with debouncing on the frontend.

---

## 3. System Design & Scalability
### Concepts to Learn
- **Folder Structure:** Scalable MERN structure (see Resources).
- **Config Management:** Centralized config files.
- **Basic Caching:** Using Redis (conceptually) or Simple In-Memory cache.
- **Performance:** Compression, Minification, Image Optimization.

### Common Mistakes
- Leaving `console.log` in production code.
- Hardcoding URLs (e.g., `localhost:5000`) instead of using environment variables.

---

## 4. Deployment (The Final Step)
### Concepts to Learn
- **Frontend:** Vercel / Netlify.
- **Backend:** Render / Railway / DigitalOcean.
- **CI/CD:** Basic GitHub Actions for automated testing/deployment.
- **Domain & SSL:** Connecting a custom domain.

### Practical Tasks
- **Task:** Deploy your first full-stack app and ensure it works with the production database.
- **Challenge:** Set up a GitHub Action that runs `npm test` before every merge.
