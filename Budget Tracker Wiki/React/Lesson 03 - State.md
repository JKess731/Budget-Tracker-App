# Lesson 3: State

Props let you pass data into a component. But props are read-only — the component that receives them can't change them. That's by design. So how does a component track data that changes over time — like the current balance, a list of transactions, or whether a form is open?

The answer is state. State is data that belongs to a component and can change. When state changes, React automatically re-renders the component to reflect the new data. You never manually update the DOM — you update state, and React handles the rest.

This is one of the biggest mental shifts in React. By the end of this lesson, your budget tracker will have a working form that lets you add transactions and update the balance in real time.

---

## 3.1 What Is State?

State is a component's private, mutable data. Unlike props (which come from outside and are read-only), state is owned and managed by the component itself.

Here's the key behavior: **when state changes, React re-runs the component function and updates what's on screen.** That's the entire mechanism — no manual DOM manipulation, no `document.getElementById`, no `innerHTML`. You change state, React does the rest.

Think of it this way:

| | **Props** | **State** |
| --- | --- | --- |
| **Where it comes from** | Parent component | The component itself |
| **Who can change it** | Only the parent | The component that owns it |
| **What triggers re-render** | Parent re-renders with new props | Component calls its state setter |
| **Read-only?** | Yes | No — that's the whole point |

> [!tip] Unity Analogy 🎮
> In Unity, a `public float health` field exposed in the Inspector is like a prop — set from outside. A `private float _currentSpeed` that your script updates at runtime is like state — owned and managed internally. When `_currentSpeed` changes, the object's behavior updates automatically on the next frame. React works the same way: when state changes, the component re-renders on the next cycle.

---

## 3.2 The useState Hook

React gives you state through a function called `useState`. It's a **hook** — a special function that lets you tap into React features from inside a component. Hooks always start with the word `use`.

You import `useState` from React and call it at the top of your component:

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Add one</button>
    </div>
  );
}
```

`useState(0)` does two things: it creates a state variable initialised to `0`, and it returns an array with two items:

1. **The current value** — `count` — what you read and display
2. **The setter function** — `setCount` — what you call to change it

The `const [count, setCount]` syntax is array destructuring — the same idea as object destructuring in Lesson 2, just for arrays. The names are up to you; the convention is `value` and `setValue`.

> [!important] Never Modify State Directly
> You must always use the setter function to change state. Never do this:
> ```jsx
> count = count + 1;       // ❌ WRONG — React won't know it changed
> count++;                  // ❌ WRONG — same problem
> ```
> Always do this:
> ```jsx
> setCount(count + 1);     // ✅ CORRECT — React knows, re-renders happen
> ```
> Assigning directly to the variable bypasses React's tracking. The variable updates in memory, but the screen never changes. Always go through the setter.

---

## 3.3 How Re-Renders Work

When you call a setter function, React schedules a re-render. On the next render, the component function runs again from top to bottom — but `useState` returns the new value this time instead of the initial value.

Walk through what happens when the button is clicked in the counter example:

1. Initial render: `useState(0)` → `count` is `0`. Screen shows `Count: 0`.
2. User clicks the button → `setCount(count + 1)` → `setCount(1)` is called.
3. React schedules a re-render.
4. Component function runs again. `useState(0)` → this time returns `1` (React remembers the updated value).
5. Screen updates to `Count: 1`.

The initial value `0` in `useState(0)` is only used on the very first render. After that, React manages the value internally.

> [!info] React Batches Updates
> If you call multiple setters in the same event handler, React batches them and re-renders once — not once per setter call. This is an optimisation you don't need to manage; just know the screen updates once even if you update several state variables at the same time.

---

## 3.4 State Based on Previous State

When new state depends on the current value, pass a function to the setter instead of a value:

```jsx
// ❌ Can be wrong in some edge cases:
setCount(count + 1);

// ✅ Always correct — uses the guaranteed current value:
setCount(prevCount => prevCount + 1);
```

The function receives the current state value as its argument and returns the next value. React guarantees that `prevCount` is the actual current value, even if multiple updates are batched together.

For simple cases in this course, the direct form is fine. But when you find yourself incrementing, toggling booleans, or pushing to arrays — use the function form as a habit:

```jsx
setIsOpen(prev => !prev);           // toggle a boolean
setCount(prev => prev + 1);         // increment
setItems(prev => [...prev, newItem]); // add to array (more on this in Lesson 4)
```

---

## 3.5 Multiple State Variables

A component can have as many state variables as it needs. Call `useState` once per variable:

```jsx
function App() {
  const [income,   setIncome]   = useState(0);
  const [expenses, setExpenses] = useState(0);
  const [month,    setMonth]    = useState('April');

  const balance = income - expenses;  // derived — not state

  return (
    <div>
      <p>{month}</p>
      <p>Income:   ${income}</p>
      <p>Expenses: ${expenses}</p>
      <p>Balance:  ${balance}</p>
    </div>
  );
}
```

Notice that `balance` is not state — it's derived from `income` and `expenses`. You don't need to store derived values in state. Calculate them directly from the state you have. This avoids the problem of state getting out of sync: if `income` changes, `balance` updates automatically because it's recalculated every render.

> [!important] Derived Values Are Not State
> A common beginner mistake is storing everything in state — including values that can be calculated from other state. Only put in state what genuinely cannot be derived. If a value can be computed from existing state or props, just compute it. Keeping state minimal means fewer places where data can get out of sync.

---

## 3.6 State vs Props — When to Use Each

The decision is straightforward once you have a clear rule:

- **Use props** when a value is passed in from outside and the component just displays it
- **Use state** when a value is owned by this component and can change over time

A component can receive props and also have its own state — they're not mutually exclusive. A `TransactionForm` might receive an `onSubmit` prop (function passed in from the parent) while also having its own `inputValue` state (what the user is currently typing).

---

## 3.7 Controlled Inputs

A controlled input is a form element whose value is driven by React state. Instead of the browser tracking what's in the input, React tracks it — which keeps your state and the UI in sync at all times.

Here's the pattern:

```jsx
function AddTransactionForm() {
  const [label, setLabel] = useState('');

  return (
    <input
      type='text'
      value={label}
      onChange={e => setLabel(e.target.value)}
    />
  );
}
```

Two things are happening:

1. `value={label}` — the input displays whatever is in `label` state. React controls the displayed value.
2. `onChange={e => setLabel(e.target.value)}` — every keystroke fires `onChange`. The event object `e` contains the input's current value at `e.target.value`. You call the setter with that value, which updates state, which causes a re-render, which updates the input's displayed value.

This loop — type → onChange → setLabel → re-render → input shows new value — happens fast enough to be invisible. From the user's perspective, the input just works normally.

> [!warning] value Without onChange Is a Trap
> If you set `value={label}` but don't include `onChange`, React locks the input to the initial value and the user can't type anything. React will warn you about this. Always pair `value` with `onChange` on controlled inputs.

---

## 3.8 Handling Form Submission

To handle a form submission, attach an `onSubmit` handler to the `<form>` element. Always call `e.preventDefault()` first — otherwise the browser tries to navigate to a new page (the default HTML form behaviour), which reloads the page and loses all your state.

```jsx
function AddTransactionForm() {
  const [label,  setLabel]  = useState('');
  const [amount, setAmount] = useState('');

  function handleSubmit(e) {
    e.preventDefault();                       // stop page reload

    if (!label || !amount) return;            // basic validation

    console.log('New transaction:', label, Number(amount));

    setLabel('');                             // clear the form
    setAmount('');
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type='text'
        placeholder='Label (e.g. Rent)'
        value={label}
        onChange={e => setLabel(e.target.value)}
      />
      <input
        type='number'
        placeholder='Amount'
        value={amount}
        onChange={e => setAmount(e.target.value)}
      />
      <button type='submit'>Add</button>
    </form>
  );
}
```

After submission, both inputs are cleared by setting their state back to `''`. Because the inputs are controlled — their value is tied to state — clearing state clears the inputs automatically.

> [!note] amount Is a String
> Input values in React (and HTML) are always strings, even for `type='number'`. When you use the amount as a number, convert it: `Number(amount)` or `parseFloat(amount)`. Forgetting this leads to `'100' + '50'` equalling `'10050'` instead of `150`.

---

## 3.9 Lifting State Up

Right now the form and the summary display are in separate components. If `AddTransactionForm` has its own internal `income` and `expenses` state, `SummaryCard` can't see those values — they're locked inside the form.

The solution is **lifting state up**: move the state to the nearest common ancestor (usually `App`), then pass it down as props to the components that need to read it, and pass setter functions down as props to components that need to change it.

```jsx
function App() {
  const [income,   setIncome]   = useState(0);
  const [expenses, setExpenses] = useState(0);

  const balance = income - expenses;

  function handleAddIncome(amount) {
    setIncome(prev => prev + amount);
  }

  function handleAddExpense(amount) {
    setExpenses(prev => prev + amount);
  }

  return (
    <div>
      <SummaryCard label='Income'   amount={income}   positive={true} />
      <SummaryCard label='Expenses' amount={expenses} positive={false} />
      <SummaryCard label='Balance'  amount={balance}  positive={balance >= 0} />

      <AddTransactionForm
        onAddIncome={handleAddIncome}
        onAddExpense={handleAddExpense}
      />
    </div>
  );
}
```

`App` owns the data. `SummaryCard` receives it as props. `AddTransactionForm` receives handler functions as props — it calls them when the form is submitted, which updates state in `App`, which flows back down as updated props. This is the one-way data flow from Lesson 2, now with state driving it.

> [!tip] Unity Analogy 🎮
> This is like a Unity GameManager that holds shared game data — score, player health, current level — while individual components (HUD, enemy AI, player controller) read from or send events to the manager. The manager owns the state; the components communicate through it.

---

## 3.10 Building the Live Summary

Here's the full working version of your app at the end of this lesson. State in `App` drives both the summary cards and form.

```jsx
// src/App.jsx
import { useState } from 'react';
import SummaryCard from './SummaryCard';

function AddTransactionForm({ onAddIncome, onAddExpense }) {
  const [label,  setLabel]  = useState('');
  const [amount, setAmount] = useState('');
  const [type,   setType]   = useState('expense');

  function handleSubmit(e) {
    e.preventDefault();
    if (!label || !amount) return;

    const value = Number(amount);
    if (type === 'income') {
      onAddIncome(value);
    } else {
      onAddExpense(value);
    }

    setLabel('');
    setAmount('');
  }

  return (
    <form onSubmit={handleSubmit} style={{ marginTop: '24px' }}>
      <input
        type='text'
        placeholder='Label (e.g. Rent)'
        value={label}
        onChange={e => setLabel(e.target.value)}
      />
      <input
        type='number'
        placeholder='Amount'
        value={amount}
        onChange={e => setAmount(e.target.value)}
      />
      <select value={type} onChange={e => setType(e.target.value)}>
        <option value='income'>Income</option>
        <option value='expense'>Expense</option>
      </select>
      <button type='submit'>Add</button>
    </form>
  );
}

function App() {
  const [income,   setIncome]   = useState(0);
  const [expenses, setExpenses] = useState(0);

  const balance = income - expenses;

  return (
    <div style={{ padding: '24px' }}>
      <h1>My Budget Tracker</h1>

      <div style={{ display: 'flex', gap: '16px', marginTop: '16px' }}>
        <SummaryCard label='Balance'   amount={balance}   positive={balance >= 0} />
        <SummaryCard label='Income'    amount={income}    positive={true} />
        <SummaryCard label='Expenses'  amount={expenses}  positive={false} />
      </div>

      <AddTransactionForm
        onAddIncome={amount  => setIncome(prev  => prev + amount)}
        onAddExpense={amount => setExpenses(prev => prev + amount)}
      />
    </div>
  );
}

export default App;
```

Fill in the form and click Add — the summary cards update in real time. That's React state working: form submission triggers state updates in `App`, which re-renders the whole tree, which passes new numbers as props to `SummaryCard`.

---

## Exercises

> [!todo] Exercise 1 — Basic useState
> Create a component called `Toggle` in `App.jsx`. It should have a button that toggles between showing and hiding a `<p>` tag with the text `'This is visible.'`
>
> Use a `useState` boolean to track whether the text is shown:
> ```jsx
> const [isVisible, setIsVisible] = useState(true);
> ```
>
> The button label should change to match the current state: `'Hide'` when visible, `'Show'` when hidden. Use a ternary.

> [!todo] Exercise 2 — Controlled Input
> Build a component called `LiveGreeting`. It should have a text input and display:
> ```
> Hello, [whatever is typed]!
> ```
> live as the user types — no button needed.
>
> Use controlled input state. If the input is empty, show `'Hello, stranger!'` instead.

> [!todo] Exercise 3 — Form Submission
> Build a component called `SimpleForm` with two inputs: `name` (text) and `score` (number). Add a submit button.
>
> On submit:
> - Prevent the default page reload
> - Validate that both fields are non-empty
> - `console.log` the submitted name and score (score as a number, not a string)
> - Clear both inputs after submission
>
> Open DevTools to verify the log output.

> [!todo] Exercise 4 — Lifted State
> Build a small app with two components:
> - `Counter` — receives a `count` prop and a `onIncrement` prop. Renders the count and a `+1` button that calls `onIncrement`.
> - `App` — owns the `count` state, renders two `Counter` components side by side, each with their own independent count.
>
> Both counters should work independently. `App` holds two separate state variables.

---

## Challenge

> [!danger] 🔥 Challenge
> Extend the working budget tracker from section 3.10 so that it tracks a reset feature:
>
> Add a `Reset` button below the form. When clicked, it should:
> - Set income back to `0`
> - Set expenses back to `0`
>
> Then add a second feature: a `Starting Balance` input at the top of `App`. This is a number input (not a form — no submit button) that sets an initial balance offset. The displayed balance should be `startingBalance + income - expenses`.
>
> The starting balance should be its own state variable, controlled by the input. Changing it should immediately update the displayed balance.

---

## Lesson 3 Summary

- State is a component's private, mutable data — owned and managed by the component itself
- `useState(initialValue)` returns `[currentValue, setterFunction]`
- Call the setter to update state — never assign to the variable directly
- Every state update triggers a re-render; the component function runs again with the new value
- Derived values (like `balance = income - expenses`) are not state — calculate them each render
- Controlled inputs tie an input's `value` to state and update it via `onChange`
- `e.preventDefault()` stops form submission from reloading the page
- Lift state up to the nearest common ancestor when multiple components need to share it

> When you can complete all four exercises and the challenge without looking anything up, you're ready for **Lesson 4: Lists**.
