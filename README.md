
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
What are Components?

Answer:
Components are reusable building blocks of UI.

Types:

Functional Components (modern)
Class Components (legacy)

Example:

function Welcome() {
  return <h1>Hello User</h1>;
}

-----------------------------------------
4. What are Props?

Answer:
Props are used to pass data from parent to child components (read-only).

Example:

function User(props) {
  return <h1>{props.name}</h1>;
}

// Usage
<User name="Naveen" />
-------------------------------------------
5. What is State?

Answer:
State is used to manage dynamic data inside a component.

Example:

import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      {count}
    </button>
  );
}
------------------------------
6. Props vs State
Props	State
Read-only	Mutable
Passed from parent	Managed inside component
Used for communication	Used for dynamic UI
------------------------

