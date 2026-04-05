# Lesson 1: JSX & Components

This lesson covers everything you need before writing your first line of React: what kind of app you're actually building, how to create and structure a React project, and then the two core ideas React is built on — components and JSX. By the end, you'll have a running project and a solid understanding of how React apps are structured.

---

## Before We Start: Web App vs Desktop App

You mentioned wanting to build a desktop app. Before writing a single line of React, it's worth understanding exactly what React is, what it isn't, and how a 'desktop app' actually gets built with it — because the answer might surprise you.

### What React Actually Is

React is a tool for building web UIs. It runs in a browser. When you write a React app, you're building a web page — HTML, CSS, and JavaScript running inside Chrome, Firefox, or Edge. Out of the box, React has no concept of a desktop window, a system tray, or access to your file system.

So how do people build desktop apps with React? They use a wrapper called Electron.

### What Is Electron?

Electron is a framework that bundles a web browser (specifically Chromium, the engine behind Chrome) and Node.js into a single installable application. When you open an Electron app, you're actually opening a hidden browser window running your React code — it just looks like a normal desktop window.

This is how some of the most popular desktop apps in the world are built:

- VS Code — the editor you're using right now is an Electron app
- Slack — Electron
- Discord — Electron
- Figma desktop — Electron
- Notion desktop — Electron

So 'desktop app built with React' really means: a React web app, wrapped in Electron, packaged as a .exe or .app installer. Your React code stays exactly the same — Electron just gives it a desktop window to live in and unlocks access to the operating system.

> [!important] The Key Insight
> You don't choose between 'web app' and 'desktop app' at the React level. You write React either way. The difference is whether you wrap it in Electron at the end. Learn React first. Add Electron later — it's a separate step that doesn't change your React code.

### Web App vs Desktop App — Side by Side

|  | **Web App (React alone)** | **Desktop App (React + Electron)** |
| --- | --- | --- |
| **Where it runs** | In a browser tab | In a standalone window |
| **How you open it** | Go to a URL | Double-click an icon |
| **Installation** | None — just visit the site | .exe / .app installer |
| **File system** | No access | Full access via Node.js |
| **Your React code** | Runs in browser | Runs in Electron (same code) |
| **Data storage** | Browser localStorage or a server | Local files, SQLite, etc. |
| **Difficulty** | Simpler to start | Extra setup step at the end |

### Which Should You Build?

For learning React, start with a plain web app. The development experience is faster, the tooling is simpler, and everything you learn transfers directly to Electron later. A plain React web app already works great as a personal budget tracker — it runs in your browser, your data stays on your machine, and you can even install it to your desktop as a Progressive Web App (PWA) with one setting.

Once you've finished the course and built the tracker, adding Electron is a straightforward additional step. The React code doesn't change at all — you just wrap it.

### What About Tauri?

Tauri is a newer alternative to Electron. Instead of bundling a full browser engine, it uses your operating system's built-in web renderer — which means much smaller file sizes and better performance. It's worth knowing about, but Electron is more established and better documented for beginners. Either way, you write the same React code.

> [!note] For This Course
> We will build a plain React web app — no Electron, no Tauri. This is the right choice while learning. Add the desktop wrapper after you've finished the course and have a working app you want to package. Everything you learn here applies 1:1 to Electron when you get there.

---

## Creating a React App — Your Options

React is just a JavaScript library — a collection of functions you import into your project. But setting up a project that can actually run React (with JSX compilation, a local dev server, fast refresh, and bundling for production) used to require a lot of manual configuration. That's why tools exist to do it for you.

There are three main options you'll encounter:

### Option 1: Vite (Recommended — What We Use)

Vite is a modern build tool that sets up a React project in seconds. It gives you a local development server with instant hot reloading, handles JSX compilation automatically, and bundles your app for production. It's fast, simple, and the current industry standard for new projects.

```bash
# Run this once in your terminal to create the project
npm create vite@latest budget-tracker -- --template react

# Move into the new project folder
cd budget-tracker

# Install dependencies (React, Vite, etc.)
npm install

# Start the development server
npm run dev
```

After running `npm run dev`, Vite prints a local URL — usually `http://localhost:5173`. Open that in your browser. You'll see a default Vite + React page. That's your app running. Every time you save a file, the browser updates instantly.

### Option 2: Create React App (Older — Avoid for New Projects)

Create React App (CRA) was the official way to start React projects for years. You'll find it in a lot of tutorials and Stack Overflow answers. It still works, but it's significantly slower than Vite and is no longer actively maintained. If you see a tutorial using `npx create-react-app`, know that it's older — the concepts still apply, but use Vite for your actual project.

### Option 3: Next.js (Too Much for Now)

Next.js is a React framework that adds server-side rendering, file-based routing, and a lot of other features on top of React. It's widely used for production web apps. For a personal desktop tool like a budget tracker, it's overkill — and it adds concepts you don't need yet. We'll stick with plain Vite.

> [!info] Why npm?
> npm stands for Node Package Manager. It's the tool that downloads and manages JavaScript libraries — including React itself. When you run `npm install`, it reads a file called `package.json` and downloads everything the project needs into a folder called `node_modules`. You never edit `node_modules` manually. Just run `npm install` once per project and npm takes care of the rest.

### Understanding the Project Structure

When Vite creates your project, you get this folder structure:

```
budget-tracker/
├── node_modules/     ← installed libraries (never touch this)
├── public/           ← static files (favicon, etc.)
├── src/              ← YOUR CODE LIVES HERE
│   ├── App.jsx       ← root component (this is where you'll work)
│   ├── App.css       ← styles for App (you can delete or ignore this)
│   ├── main.jsx      ← entry point (mounts App into the HTML page)
│   └── index.css     ← global styles
├── index.html        ← the single HTML file (React injects into this)
├── package.json      ← project config and dependency list
└── vite.config.js    ← Vite configuration
```

The only folder you'll work in is `src/`. Everything else is infrastructure that Vite manages. For the first several lessons, the only file you need to touch is `src/App.jsx`.

### What main.jsx Does

You don't need to edit `main.jsx`, but it's helpful to understand it. It's the bridge between React and the HTML page:

```jsx
// src/main.jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'

ReactDOM.createRoot(document.getElementById('root')).render(<App />)
```

This finds the `<div id='root'>` inside `index.html` and renders your entire React app inside it. That one div is the only HTML element React needs — everything else is built by your components.

### Cleaning Up the Default Files

Vite's default project includes some example code and styles you don't need. Before starting, clean up:

- Open `src/App.jsx` — delete everything inside and replace with a minimal component (shown below)
- Open `src/App.css` — delete all the contents (or delete the file entirely)
- Open `src/index.css` — delete all the contents (keep the file, but empty it)

Your clean starting `App.jsx` should look like this:

```jsx
function App() {
  return (
    <div>
      <h1>My Budget Tracker</h1>
    </div>
  );
}

export default App;
```

Save it. Your browser should update and show just 'My Budget Tracker' on a plain white page. You now have a clean slate.

---

## 1.1 What Is React, and Why Does It Exist?

Before React existed, building interactive web pages meant writing a lot of repetitive code to manually find HTML elements and update them whenever data changed. If your bank balance updated, you'd have to write JavaScript that searched the page for the balance element and swapped out its text. It worked, but it was tedious and error-prone.

React was created by Facebook in 2013 to solve this problem. Its core idea: describe what your UI should look like for a given state of data, and React figures out how to update the page efficiently. You stop thinking about 'change this specific element' and start thinking about 'here's what the page should show.'

> [!tip] Unity Analogy 🎮
> In Unity, you build scenes by placing GameObjects — each with its own mesh, scripts, and behaviors. React works the same way. You build UIs by placing components — each with its own structure, logic, and appearance. Just like a Unity scene is a tree of GameObjects, a React app is a tree of components.

React is also just JavaScript. There's no special React language to learn — it's a library that runs in the browser like any other JavaScript file. Your C# instincts around functions, variables, conditionals, and loops all carry over directly.

---

## 1.2 What Is a Component?

A component is a JavaScript function that returns a description of what should appear on screen. That's the whole definition. Here's the simplest one possible:

```jsx
function Greeting() {
  return <h1>Hello, world!</h1>;
}
```

That `<h1>` tag sitting inside a JavaScript function looks strange at first. That's JSX — we'll explain it in the next section. For now, just know this function is a complete React component. It has a name (`Greeting`), it has no inputs, and it returns something to display.

Components have three core qualities:

- **They are reusable.** Write it once, use it as many times as you need.
- **They are composable.** You build complex UIs by nesting simple components inside each other.
- **They are self-contained.** Each component manages its own structure and, eventually, its own data.

A real budget tracker app might have components like `Header`, `SummaryCard`, `TransactionRow`, and `AddTransactionForm`. Each one handles a small, specific piece of the UI. `App.jsx` combines them all.

---

## 1.3 What Is JSX?

JSX stands for JavaScript XML. It's a syntax extension that lets you write HTML-like markup directly inside JavaScript. When you write:

```jsx
return <h1>Hello, world!</h1>;
```

...React's build tools (specifically a tool called Babel) transform that into a regular JavaScript function call behind the scenes:

```jsx
// What you write:
return <h1>Hello, world!</h1>;

// What it becomes after transformation:
return React.createElement('h1', null, 'Hello, world!');
```

You never need to write `React.createElement` yourself — JSX handles that translation. The reason JSX exists is simple: it's much easier to read and write HTML-like markup than nested function calls. Imagine writing a full page layout using only `React.createElement` — it would be unreadable.

> [!important] Key Insight
> JSX is not a separate language. It compiles down to plain JavaScript. It's just a more readable way to describe UI structure. You write JSX; the build tools translate it before the browser ever sees it.

---

## 1.4 JSX Rules — The Things That Trip Everyone Up

JSX looks like HTML, but it's not. There are a handful of rules that differ from HTML, and breaking them causes errors. Learn these now and you'll avoid a lot of frustration.

### Rule 1: One Root Element

A component can only return one top-level element. If you need to return multiple elements side by side, wrap them in a single parent:

```jsx
// ❌ WRONG — two elements at the top level
function App() {
  return (
    <h1>Title</h1>
    <p>Paragraph</p>
  );
}

// ✅ CORRECT — wrapped in a <div>
function App() {
  return (
    <div>
      <h1>Title</h1>
      <p>Paragraph</p>
    </div>
  );
}

// ✅ ALSO CORRECT — use an empty 'Fragment' <> </> to avoid extra div
function App() {
  return (
    <>
      <h1>Title</h1>
      <p>Paragraph</p>
    </>
  );
}
```

The empty tag `<> </>` is called a Fragment. It groups elements without adding any extra HTML to the page. Use it when you don't want or need a wrapping div.

### Rule 2: className, Not class

In HTML you write `class="..."`. In JSX you write `className="..."` — because `class` is a reserved keyword in JavaScript, so React uses `className` to avoid conflicts:

```jsx
// ❌ WRONG
<div class='card'>...</div>

// ✅ CORRECT
<div className='card'>...</div>
```

### Rule 3: Self-Closing Tags

In HTML, some tags don't need a closing tag: `<img>`, `<input>`, `<br>`. In JSX, all tags must either have a closing tag or self-close with a slash:

```jsx
// ❌ WRONG in JSX
<img src='photo.jpg'>
<input type='text'>

// ✅ CORRECT
<img src='photo.jpg' />
<input type='text' />
```

### Rule 4: JavaScript Goes in Curly Braces { }

Anything inside `{ }` is treated as a JavaScript expression. You can put variables, calculations, function calls, ternary operators — anything that produces a value:

```jsx
function App() {
  const name    = 'Jared';
  const balance = 1450;

  return (
    <div>
      <h1>Welcome, {name}</h1>
      <p>Balance: ${balance}</p>
      <p>Double: ${balance * 2}</p>
    </div>
  );
}
```

The `{ }` acts like a portal from JSX back into JavaScript. Everything outside the braces is treated as markup. Everything inside is evaluated as JavaScript.

> [!warning] What Can't Go in { }
> Only expressions go in `{ }` — things that produce a value. Statements (like `if/else` or `for` loops) cannot go directly in JSX.
>
> ```jsx
> // ❌ WRONG — if is a statement, not an expression
> { if (balance > 0) { <p>Positive</p> } }
>
> // ✅ CORRECT — ternary is an expression
> { balance > 0 ? <p>Positive</p> : <p>Negative</p> }
> ```
>
> We'll cover how to handle lists (for loops) with `.map()` in Lesson 4.

### Rule 5: Inline Styles Are Objects, Not Strings

In HTML, you write styles as a string: `style="color: red"`. In JSX, you pass a JavaScript object with camelCase property names:

```jsx
// ❌ WRONG — string style doesn't work in JSX
<p style='color: red; font-size: 18px'>...</p>

// ✅ CORRECT — style takes a JavaScript object
<p style={{ color: 'red', fontSize: '18px' }}>...</p>
//           ^outer { } = JSX expression
//            ^inner { } = JavaScript object literal
```

The outer `{ }` tells JSX 'this is a JavaScript expression'. The inner `{ }` is the actual JavaScript object. CSS properties with hyphens (`font-size`, `background-color`) become camelCase in JSX (`fontSize`, `backgroundColor`).

---

## 1.5 Writing Your First Component

If you followed the setup steps at the start of this lesson, you should have a running Vite project and a clean `App.jsx` that shows 'My Budget Tracker' in your browser. If not, go back to the 'Creating a React App' section and complete those steps first.

Your `App.jsx` right now should look like this — a single function that returns JSX:

```jsx
function App() {
  return (
    <div>
      <h1>My Budget Tracker</h1>
    </div>
  );
}

export default App;
```

Every time you save, Vite's hot module replacement pushes the change to your browser instantly — no manual refresh needed. This tight feedback loop is one of the things that makes React development fast.

> [!info] What Is 'export default'?
> Every component file needs to export its component so other files can import and use it. `export default App` means: this is the main thing this file provides. When another file writes `import App from './App'`, it gets this component. `src/main.jsx` uses this to mount your App into the HTML page's `<div id='root'>`. You don't need to touch `main.jsx` — just know that's where the connection lives.

---

## 1.6 Using JavaScript Expressions in JSX

JSX is most useful when it's dynamic — showing values that come from variables rather than hard-coded text. Let's add some real data to your app:

```jsx
function App() {
  const appName  = 'My Budget Tracker';
  const month    = 'April';
  const year     = 2026;
  const income   = 2400;
  const expenses = 950;
  const balance  = income - expenses;  // calculated, not hard-coded

  return (
    <div>
      <h1>{appName}</h1>
      <p>{month} {year}</p>

      <p>Income:   ${income}</p>
      <p>Expenses: ${expenses}</p>
      <p>Balance:  ${balance}</p>
    </div>
  );
}

export default App;
```

The balance is calculated automatically from income and expenses. This is a fundamental React pattern: derive values from data rather than storing them separately. If income changes, balance updates on its own — you don't manage it manually.

### Ternary Expressions

A ternary is a compact if/else that returns a value. The syntax is: `condition ? valueIfTrue : valueIfFalse`. This makes it perfect for JSX because it's an expression, not a statement:

```jsx
function App() {
  const balance = 1450;

  return (
    <div>
      <p>Balance: ${balance}</p>
      <p>
        Status: {balance >= 0 ? '✅ In the green' : '❌ Overspent'}
      </p>
    </div>
  );
}
```

You can also use a ternary to change how something looks — not just what it says:

```jsx
function App() {
  const balance = 1450;

  return (
    <div>
      <p style={{ color: balance >= 0 ? 'green' : 'red' }}>
        ${balance}
      </p>
    </div>
  );
}
```

---

## 1.7 Creating Multiple Components

One big component that does everything isn't a great pattern. Real React apps split the UI into smaller, focused components that each handle one thing. This makes your code easier to read, easier to change, and easier to reuse.

Here's how you define multiple components in the same file and compose them together:

```jsx
// Component 1: just the header section
function Header() {
  return (
    <div>
      <h1>My Budget Tracker</h1>
      <p>April 2026</p>
    </div>
  );
}

// Component 2: just the balance display
function BalanceSummary() {
  const income   = 2400;
  const expenses = 950;
  const balance  = income - expenses;

  return (
    <div>
      <p>Income:   ${income}</p>
      <p>Expenses: ${expenses}</p>
      <p>Balance:  ${balance}</p>
    </div>
  );
}

// App: combines both components
function App() {
  return (
    <div>
      <Header />
      <BalanceSummary />
    </div>
  );
}

export default App;
```

Notice that `<Header />` and `<BalanceSummary />` are used exactly like HTML tags. That's the convention: your custom components use PascalCase (capital first letter), which is how React tells them apart from built-in HTML tags like `<div>` and `<p>`.

> [!warning] PascalCase Is Not Optional
> React uses capitalization to tell components apart from HTML elements.
>
> - `<header />` → React treats this as an HTML `<header>` element
> - `<Header />` → React treats this as your `Header` component
>
> Always name your components with a capital first letter. This is enforced by React itself.

---

## 1.8 How Components Relate to Each Other

React apps are organized as a tree. At the top is `App`. `App` renders child components. Those children can render their own children. This tree structure mirrors how HTML itself works, just with your custom components instead of raw HTML tags.

For your budget tracker, the component tree will eventually look something like this:

```
App
├── Header
├── SummaryBar
│   ├── SummaryCard  (Balance)
│   ├── SummaryCard  (Income)
│   └── SummaryCard  (Expenses)
├── TransactionForm
└── TransactionList
    ├── TransactionRow
    ├── TransactionRow
    └── TransactionRow
```

You'll build toward this structure across the lessons. For now, the key mental model is: each box in this tree is a function that returns JSX. They nest inside each other the same way HTML elements do.

---

## 1.9 Comments in JSX

One last practical thing: how to write comments inside JSX. Regular JavaScript `//` comments don't work inside JSX markup. You have to use the curly brace syntax:

```jsx
function App() {
  // This is a regular JS comment — fine outside JSX

  return (
    <div>
      {/* This is how you comment inside JSX */}
      <h1>My Budget Tracker</h1>

      {/*
        Multi-line comments work too.
        Wrap them in curly braces just the same.
      */}
      <p>April 2026</p>
    </div>
  );
}
```

---

## Exercises

Work through these in order. Each one builds on the last. Write the code yourself — don't copy-paste. The act of typing it reinforces the patterns.

> [!todo] Exercise 1 — Your First Component
> Open `src/App.jsx` and delete everything inside. Write a component called `App` that returns:
> - An `<h1>` with the text 'My Budget Tracker'
> - A `<p>` with your name
> - A `<p>` that shows today's date using a JavaScript variable
>
> Hint for the date:
> ```js
> const today = new Date().toLocaleDateString();
> ```
>
> Don't forget: `export default App;` at the bottom. Save and confirm the page updates in your browser.

> [!todo] Exercise 2 — Expressions and Calculations
> Add these four variables to your `App` component:
> ```js
> const income   = 2400;
> const expenses = 980;
> const balance  = income - expenses;
> const name     = 'your name here';
> ```
>
> Display all four values on screen using `{ }` expressions in your JSX. Then add one more line using a ternary that shows either:
> - `'You are saving money this month!'` if balance is positive
> - `'You are overspending this month.'` if balance is zero or negative
>
> Test it by changing the `expenses` value and saving — the message should switch.

> [!todo] Exercise 3 — Conditional Styling
> Take the balance from Exercise 2 and display it with dynamic color:
> - Green text when balance is positive
> - Red text when balance is zero or negative
>
> Use an inline style with a ternary expression:
> ```jsx
> style={{ color: balance > 0 ? 'green' : 'red' }}
> ```
>
> **Bonus:** Also make the font bold when the balance is negative.
> ```jsx
> style={{ color: ..., fontWeight: balance < 0 ? 'bold' : 'normal' }}
> ```

> [!todo] Exercise 4 — Multiple Components
> Split your `App` into three separate components, all in the same file:
> - **Header** — renders the app title and current month/year
> - **Summary** — renders income, expenses, and the calculated balance (move the variables and balance calculation here)
> - **App** — renders `<Header />` and `<Summary />` and nothing else
>
> Rules:
> - Each component must be its own function
> - `App` should contain zero financial variables — they live in `Summary`
> - The page should look identical to Exercise 3 after the refactor
> - `export default App;` stays at the bottom

---

## Challenge

> [!danger] 🔥 Challenge
> Add a third component called `TransactionPreview` to your app. It should display a small, hard-coded list of three recent transactions — for now, just write them out as plain `<p>` tags or `<div>` rows, no loops yet.
>
> Each transaction row should show:
> - The transaction label (e.g. 'Rent', 'Paycheck', 'Groceries')
> - The amount in green for income and red for expense
> - The type: 'Income' or 'Expense'
>
> Use a separate variable for each transaction's amount and type, and use ternary expressions for the colors.
>
> Render `<TransactionPreview />` inside `App`, below `<Summary />`.
>
> This is a preview of how your real transaction list will look — in Lesson 4 you'll replace the hard-coded rows with a dynamic `.map()`.

---

## Lesson 1 Summary

- React is a JavaScript library for building UIs from reusable components
- A component is a JavaScript function that returns JSX
- JSX is HTML-like syntax that compiles down to regular JavaScript
- JSX rules: one root element, `className` not `class`, self-closing tags, `{ }` for JS expressions
- Inline styles in JSX use JavaScript objects with camelCase property names
- Expressions in `{ }` can be variables, calculations, function calls, or ternaries
- Components are named with PascalCase and used like HTML tags: `<Header />`
- Comments inside JSX use the `{/* ... */}` syntax
- You split your UI into multiple components and compose them in `App`

> When you can complete all four exercises and the challenge comfortably — without looking anything up — you're ready to move to **Lesson 2: Props**.
