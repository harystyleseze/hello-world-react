
# Hello World React App

This is a simple React app created with Vite. It displays:

```html
<h1>Hello World</h1>
```

## Project Overview

- **Purpose:** Quick introduction to React and JSX for beginners.
- **Tech Stack:** React 18+, Vite, JavaScript.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- [npm](https://www.npmjs.com/) (comes with Node.js)
- [VS Code](https://code.visualstudio.com/) or any code editor

### Setup Instructions

1. **Clone the repository:**
    ```bash
    git clone https://github.com/harystyleseze/hello-world-react.git
    cd hello-world-react
    ```
2. **Install dependencies:**
    ```bash
    npm install
    ```
3. **Start the development server:**
    ```bash
    npm run dev
    ```
4. **Open your browser:** Visit the link shown in the terminal (usually [http://localhost:5173/](http://localhost:5173/)).

## Project Structure

```
hello-world-react/
├── public/
│   └── vite.svg
├── src/
│   ├── App.jsx       # Main component
│   ├── main.jsx      # App entry point
│   ├── App.css
│   ├── index.css
│   └── assets/
│       └── react.svg
├── index.html
├── package.json
├── vite.config.js
├── eslint.config.js
└── README.md
```

## How to Show "Hello World"

Edit `src/App.jsx` to:

```jsx
function App() {
   return (
      <div>
         <h1>Hello World</h1>
      </div>
   );
}

export default App;
```

## Best Practices

- Use **semantic HTML** (`<h1>`, `<p>`, etc.)
- Prefer **functional components**
- Use **JSX** for mixing HTML and JavaScript

## Checklist

- [x] React 18+ via Vite
- [x] Functional component (`App`)
- [x] "Hello World" shown with `<h1>`
- [x] JSX syntax
- [x] App runs in browser without errors

---

For more info, see the [official repo](https://github.com/harystyleseze/hello-world-react).

