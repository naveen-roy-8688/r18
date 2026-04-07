# r18
What is React and why use it?
Answer: React is a component-based UI library that uses a virtual DOM to efficiently update the UI.
Why it matters:
Faster rendering
Reusable components
Easier state management
Examples:
Instead of reloading the whole page when clicking a button, React updates only that component.
A navbar component reused across Home, Dashboard, Profile pages.
------------------------
2. What is Virtual DOM?
Answer: Virtual DOM is a lightweight copy of real DOM. React compares (diffs) previous and current states and updates only changed parts.
Examples:
Typing in an input → only input updates, not entire page.
Adding item to list → only new list item rendered
---------------------------
