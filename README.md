# Mini Project: Fetch and Display List from an API (React)

This project demonstrates how to build a functional React component that fetches data from a public API and displays a list of items using a reusable list component. It follows best practices in component reusability and separation of concerns.

---

## Features

- Fetches data from a public API (JSONPlaceholder).
- Handles loading and error states gracefully.
- Implements a reusable, generic `<ListComponent />`.
- Uses React functional components with hooks (`useState`, `useEffect`).
- Uses semantic HTML for accessibility.
- Handles edge cases (empty lists, API errors).

---

## Complete Example (Single File)

Below is a single-file implementation. You can copy all code into a file like `App.tsx` in a [Create React App](https://create-react-app.dev/) (TypeScript) or [Vite](https://vitejs.dev/) project.

```tsx
import React, { useEffect, useState } from "react";

// --- Reusable ListComponent ---
type ListComponentProps<T> = {
  items: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  emptyMessage?: string;
};

function ListComponent<T>({
  items,
  renderItem,
  emptyMessage = "No items to display.",
}: ListComponentProps<T>) {
  if (!items || items.length === 0) {
    return <div>{emptyMessage}</div>;
  }
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{renderItem(item, index)}</li>
      ))}
    </ul>
  );
}

// --- Main App Component ---
type User = {
  id: number;
  name: string;
  email: string;
};

const API_URL = "https://jsonplaceholder.typicode.com/users";

export default function App() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState<boolean>(false);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    setLoading(true);
    fetch(API_URL)
      .then((res) => {
        if (!res.ok) throw new Error("Failed to fetch users.");
        return res.json();
      })
      .then((data) => {
        setUsers(data);
        setError(null);
      })
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  return (
    <div style={{ maxWidth: 600, margin: "0 auto", padding: 24 }}>
      <h1>Mini Project: Fetch and Display List</h1>
      <h2>User List</h2>
      {loading && <div>Loading...</div>}
      {error && <div style={{ color: "red" }}>Error: {error}</div>}
      {!loading && !error && (
        <ListComponent
          items={users}
          renderItem={(user) => (
            <div>
              <strong>{user.name}</strong>
              <br />
              <span>{user.email}</span>
            </div>
          )}
          emptyMessage="No users found."
        />
      )}
    </div>
  );
}
```

---

## How it Works

- **ListComponent** is a generic, reusable React component for displaying an array of items.  
- **App** fetches data from JSONPlaceholder's `/users` endpoint on mount, manages loading/error states, and passes the result to `ListComponent`.
- The list is rendered as semantic HTML (`<ul><li>`), with a customizable rendering for each item.

---

## Usage

1. Copy the above code into `App.tsx` in your React (TypeScript) project.
2. Ensure you have React and TypeScript set up (e.g., using [Create React App](https://create-react-app.dev/) or [Vite](https://vitejs.dev/)).
3. Run your application:  
   ```bash
   npm install
   npm start
   ```
4. You should see a list of users fetched from the API.

---

## Customization

- To use `ListComponent` for other data, simply change the `items` array and provide a new `renderItem` function.
- Handles edge cases: loading, errors, and empty lists.

---

## References

- [React Docs: useEffect](https://react.dev/reference/react/useEffect)
- [JSONPlaceholder API](https://jsonplaceholder.typicode.com/)
- [Semantic HTML](https://developer.mozilla.org/en-US/docs/Glossary/Semantics#semantics_in_html)