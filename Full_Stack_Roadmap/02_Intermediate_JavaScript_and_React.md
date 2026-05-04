# Phase 2: Intermediate JS & React (Weeks 3-5)

This phase turns you from a static site builder into a dynamic application developer.

## 1. Advanced JavaScript
### Concepts to Learn
- **ES6+ Syntax:** Destructuring, Spread/Rest operators, Optional chaining.
- **Asynchronous JS:** Promises, `async/await`, Fetch API.
- **Under the Hood:** Execution Context, Event Loop, Closures, Hoisting.
- **Modules:** Import/Export.

### Why it is important
Understanding the Event Loop and Async code is vital for handling API calls and ensuring your app doesn't "freeze" during data fetching.

### Practical Tasks
- **Mini-Project:** Build a Weather App fetching real-time data from an external API.
- **Challenge:** Re-implement the `Array.map` function from scratch to understand closures.

### Common Mistakes
- Forgetting `await` inside an `async` function.
- Mutating state directly instead of creating copies.

---

## 2. React Fundamentals
### Concepts to Learn
- **JSX & Components:** Functional components, Props.
- **State Management:** `useState` hook, Lifting state up.
- **Handling Events:** Forms in React, Controlled Components.
- **React Router:** SPA Navigation, Dynamic Routing (`/user/:id`).

### Why it is important
React is the most popular frontend library. Mastering "State" is the key to building interactive UIs.

### Practical Tasks
- **Mini-Project:** Build a Recipe Search App with categories and dynamic routes.
- **Challenge:** Build a "Counter" app that persists its value using `useEffect` and `localStorage`.

---

## 3. Advanced React & Performance
### Concepts to Learn
- **Context API:** Managing global state without "Prop Drilling."
- **Custom Hooks:** Reusing logic (e.g., `useFetch`, `useAuth`).
- **Optimization:** `useMemo`, `useCallback`, `React.memo`.
- **Form Libraries:** React Hook Form or Formik.

### Why it is important
Prop drilling makes code unmaintainable. Context and Custom Hooks make your codebase scalable and clean.

### Practical Tasks
- **Mini-Project:** Build a Dark/Light Mode toggle that works across the entire app using Context.
- **Challenge:** Optimize a list of 1,000 items to prevent unnecessary re-renders.

### Tools/Libraries
- **Vite:** For fast project initialization.
- **Lucide React:** For modern icons.
- **Framer Motion:** For subtle animations.
