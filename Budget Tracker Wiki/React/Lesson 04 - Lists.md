# Lesson 4: Lists

In Lesson 3 you built a form that adds income and expenses and updates the summary in real time. But right now, those transactions disappear into the void — they update a running total, but you never see them listed anywhere. A budget tracker without a transaction history is half an app.

This lesson is about rendering lists of data. You'll learn why loops don't work directly in JSX, how `.map()` solves that, what the `key` prop is and why React requires it, and how to filter and conditionally render content. By the end, your tracker will have a live, scrollable transaction history that updates every time a new transaction is added.

---

## 4.1 Why for Loops Don't Work in JSX

You already know from Lesson 1 that only expressions go inside `{ }` in JSX — things that produce a value. A `for` loop is a statement. It executes code, but it doesn't return anything. So this doesn't work:

```jsx
// ❌ WRONG — for is a statement, produces nothing
function TransactionList({ transactions }) {
  return (
    <div>
      {for (let t of transactions) {
        <p>{t.label}</p>
      }}
    </div>
  );
}
```

To render a list in JSX, you need something that produces a value — specifically, an array of JSX elements. The tool for that is `.map()`.

---

## 4.2 Array.map() — The React Way to Render Lists

`.map()` is a standard JavaScript array method. It takes a function, runs it on every item in the array, and returns a new array of the results. When the results are JSX elements, React renders them all.

```jsx
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2);
// doubled: [2, 4, 6]
```

Applied to rendering:

```jsx
const names = ['Alice', 'Bob', 'Carol'];

function NameList() {
  return (
    <ul>
      {names.map(name => (
        <li>{name}</li>
      ))}
    </ul>
  );
}
```

`.map()` returns an array of `<li>` elements. React sees an array of JSX and renders each item in order. The `{ }` wrapping `.map()` is just the standard JSX expression syntax from Lesson 1 — you're using an expression that produces an array, and React renders the array.

> [!tip] Unity Analogy 🎮
> Think of `.map()` like instantiating prefabs in a loop. Instead of calling `Instantiate(prefab)` for each item in a list, `.map()` takes each data item and returns a component for it. The result is a collection of rendered components — one per data item.

---

## 4.3 The key Prop

If you run the example above, React will show a warning in the console:

```
Warning: Each child in a list should have a unique "key" prop.
```

When React renders a list, it needs to track each item so it can efficiently update only the items that changed. Without keys, React would have to re-render the entire list every time anything changes. With keys, it can identify exactly which item was added, removed, or moved.

The `key` prop must be:
- **Unique** among siblings in the same list
- **Stable** — the same item should always get the same key
- **Not the array index** if the list can be reordered, filtered, or items can be removed

```jsx
// ❌ Index as key — breaks when items are reordered or removed
{transactions.map((t, index) => (
  <TransactionRow key={index} transaction={t} />
))}

// ✅ Unique ID as key — stable, doesn't change when list changes
{transactions.map(t => (
  <TransactionRow key={t.id} transaction={t} />
))}
```

`key` is not a prop your component receives — it's used internally by React and never shows up in `props`. Don't try to read `props.key` inside a component; it will be `undefined`.

> [!important] Keys Must Come From Your Data
> The best key is an ID that your data already has — a database ID, a UUID, or any string that uniquely identifies the item and won't change. If your data doesn't have IDs yet, add them when you create the items. A common pattern is `Date.now()` or a simple counter, though a proper UUID library is better for production apps. For this course, `Date.now()` is fine.

---

## 4.4 Structuring Transaction Data

Before rendering a list, you need the list. In Lesson 3, your form added to running `income` and `expenses` totals but didn't store the individual transactions. Now you'll store them.

A transaction needs at minimum: a unique ID, a label, an amount, and a type:

```js
{
  id:     1,
  label:  'Paycheck',
  amount: 2400,
  type:   'income'    // 'income' | 'expense'
}
```

In `App`, replace the separate `income` and `expenses` state variables with a single `transactions` array:

```jsx
const [transactions, setTransactions] = useState([]);
```

Adding a new transaction means appending to the array. Because state must never be mutated directly, you always create a new array:

```jsx
function handleAddTransaction(label, amount, type) {
  const newTransaction = {
    id:     Date.now(),   // good enough for local data
    label,
    amount: Number(amount),
    type,
  };

  setTransactions(prev => [...prev, newTransaction]);
}
```

`[...prev, newTransaction]` creates a new array with all previous transactions plus the new one. `prev` is never modified — a new array is returned. This is the correct pattern for updating array state in React.

> [!warning] Never Push to State Arrays Directly
> ```jsx
> // ❌ WRONG — mutates state, React won't detect the change
> transactions.push(newTransaction);
> setTransactions(transactions);
>
> // ✅ CORRECT — creates a new array, React detects the change
> setTransactions(prev => [...prev, newTransaction]);
> ```
> React compares state by reference. If you mutate an array and pass the same reference back to the setter, React sees no change and doesn't re-render. Always return a new array or object.

---

## 4.5 Deriving Totals from the Array

With all transactions in a single array, income and expenses become derived values — calculated from the array rather than stored separately:

```jsx
const income   = transactions
  .filter(t => t.type === 'income')
  .reduce((sum, t) => sum + t.amount, 0);

const expenses = transactions
  .filter(t => t.type === 'expense')
  .reduce((sum, t) => sum + t.amount, 0);

const balance = income - expenses;
```

This is more powerful than separate state: you have one source of truth (the transactions array), and everything else is calculated from it. Adding a transaction automatically updates the totals — no manual syncing required.

> [!info] filter and reduce
> - `.filter(fn)` returns a new array containing only items where `fn` returns `true`
> - `.reduce(fn, initialValue)` iterates over an array and accumulates a single value
>
> `reduce((sum, t) => sum + t.amount, 0)` starts with `sum = 0` and adds each transaction's amount. The result is the total. You'll use this pattern throughout the app.

---

## 4.6 Rendering the Transaction List

Now render the array using `.map()`. Pull the `TransactionRow` component from the Lesson 2 challenge and update it to accept a `transaction` object:

```jsx
// src/TransactionRow.jsx
function TransactionRow({ transaction }) {
  const { label, amount, type } = transaction;
  const isIncome = type === 'income';

  return (
    <div style={{
      display:        'flex',
      justifyContent: 'space-between',
      padding:        '8px 0',
      borderBottom:   '1px solid #eee',
    }}>
      <span>{label}</span>
      <span style={{ color: isIncome ? 'green' : 'red', fontWeight: 'bold' }}>
        {isIncome ? '+' : '-'}${amount}
      </span>
    </div>
  );
}

export default TransactionRow;
```

Then in `App`, render the list:

```jsx
import TransactionRow from './TransactionRow';

// Inside the App return:
<div style={{ marginTop: '24px' }}>
  <h2>Transactions</h2>
  {transactions.map(t => (
    <TransactionRow key={t.id} transaction={t} />
  ))}
</div>
```

Add a transaction using the form — it appears instantly in the list below. The summary cards update too, because they're derived from the same array.

---

## 4.7 Conditional Rendering

When the transactions array is empty, showing a blank space looks unfinished. Conditional rendering lets you show different content based on state.

**Ternary** — for switching between two things:

```jsx
{transactions.length === 0
  ? <p style={{ color: '#999' }}>No transactions yet. Add one above.</p>
  : transactions.map(t => <TransactionRow key={t.id} transaction={t} />)
}
```

**Short-circuit (`&&`)** — for showing something only when a condition is true:

```jsx
{transactions.length > 0 && (
  <p>{transactions.length} transaction(s) recorded.</p>
)}
```

The `&&` operator evaluates the left side first. If it's truthy, it returns the right side (which React renders). If it's falsy, it returns `false`, which React renders as nothing.

> [!warning] The Zero Trap
> `0 && <Component />` renders `0` on screen — not nothing. That's because `0` is falsy but React renders it as text. The fix is to convert to a boolean first:
> ```jsx
> // ❌ Renders '0' when array is empty
> {transactions.length && <TransactionRow ... />}
>
> // ✅ Renders nothing when array is empty
> {transactions.length > 0 && <TransactionRow ... />}
> ```
> Always compare against a value (`> 0`, `=== 0`) rather than relying on truthiness for numbers.

---

## 4.8 Filtering Lists

`.filter()` before `.map()` lets you show only a subset of items. A common pattern is a type filter — showing only income, only expenses, or all transactions:

```jsx
function App() {
  const [transactions, setTransactions] = useState([]);
  const [filter,       setFilter]       = useState('all');  // 'all' | 'income' | 'expense'

  const visibleTransactions = transactions.filter(t => {
    if (filter === 'all') return true;
    return t.type === filter;
  });

  return (
    <div>
      {/* Filter buttons */}
      <div style={{ display: 'flex', gap: '8px', marginBottom: '12px' }}>
        <button onClick={() => setFilter('all')}>     All      </button>
        <button onClick={() => setFilter('income')}>  Income   </button>
        <button onClick={() => setFilter('expense')}> Expenses </button>
      </div>

      {/* Filtered list */}
      {visibleTransactions.length === 0
        ? <p>No transactions to show.</p>
        : visibleTransactions.map(t => (
            <TransactionRow key={t.id} transaction={t} />
          ))
      }
    </div>
  );
}
```

The original `transactions` array is never modified. `visibleTransactions` is derived from it by filtering each render. Changing the filter just re-renders the derived list — clean and side-effect free.

---

## 4.9 Removing Items

To remove an item from a list, filter it out by ID and set that as the new state:

```jsx
function handleDelete(id) {
  setTransactions(prev => prev.filter(t => t.id !== id));
}
```

Pass this function down to `TransactionRow` as a prop, and add a delete button:

```jsx
function TransactionRow({ transaction, onDelete }) {
  const { id, label, amount, type } = transaction;
  const isIncome = type === 'income';

  return (
    <div style={{ display: 'flex', justifyContent: 'space-between', padding: '8px 0', borderBottom: '1px solid #eee' }}>
      <span>{label}</span>
      <div style={{ display: 'flex', gap: '12px', alignItems: 'center' }}>
        <span style={{ color: isIncome ? 'green' : 'red', fontWeight: 'bold' }}>
          {isIncome ? '+' : '-'}${amount}
        </span>
        <button onClick={() => onDelete(id)} style={{ color: 'red', border: 'none', background: 'none', cursor: 'pointer' }}>
          ✕
        </button>
      </div>
    </div>
  );
}
```

And in `App`, pass the handler down:

```jsx
{visibleTransactions.map(t => (
  <TransactionRow
    key={t.id}
    transaction={t}
    onDelete={handleDelete}
  />
))}
```

Clicking ✕ on any row filters it out of state. The summary cards update automatically because income and expenses are derived from the same array.

---

## 4.10 The Full App at This Stage

Here's the complete `App.jsx` integrating everything from Lessons 1–4:

```jsx
// src/App.jsx
import { useState } from 'react';
import SummaryCard    from './SummaryCard';
import TransactionRow from './TransactionRow';

function AddTransactionForm({ onAdd }) {
  const [label,  setLabel]  = useState('');
  const [amount, setAmount] = useState('');
  const [type,   setType]   = useState('expense');

  function handleSubmit(e) {
    e.preventDefault();
    if (!label || !amount) return;

    onAdd({ label, amount: Number(amount), type });
    setLabel('');
    setAmount('');
  }

  return (
    <form onSubmit={handleSubmit} style={{ display: 'flex', gap: '8px', marginTop: '24px' }}>
      <input
        type='text'
        placeholder='Label'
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
  const [transactions, setTransactions] = useState([]);
  const [filter,       setFilter]       = useState('all');

  function handleAdd({ label, amount, type }) {
    setTransactions(prev => [...prev, { id: Date.now(), label, amount, type }]);
  }

  function handleDelete(id) {
    setTransactions(prev => prev.filter(t => t.id !== id));
  }

  const income   = transactions.filter(t => t.type === 'income') .reduce((sum, t) => sum + t.amount, 0);
  const expenses = transactions.filter(t => t.type === 'expense').reduce((sum, t) => sum + t.amount, 0);
  const balance  = income - expenses;

  const visible = transactions.filter(t => filter === 'all' || t.type === filter);

  return (
    <div style={{ padding: '24px', maxWidth: '600px' }}>
      <h1>My Budget Tracker</h1>

      <div style={{ display: 'flex', gap: '16px', marginTop: '16px' }}>
        <SummaryCard label='Balance'   amount={balance}   positive={balance >= 0} />
        <SummaryCard label='Income'    amount={income}    positive={true} />
        <SummaryCard label='Expenses'  amount={expenses}  positive={false} />
      </div>

      <AddTransactionForm onAdd={handleAdd} />

      <div style={{ marginTop: '32px' }}>
        <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
          <h2 style={{ margin: 0 }}>Transactions</h2>
          <div style={{ display: 'flex', gap: '8px' }}>
            <button onClick={() => setFilter('all')}>     All      </button>
            <button onClick={() => setFilter('income')}>  Income   </button>
            <button onClick={() => setFilter('expense')}> Expenses </button>
          </div>
        </div>

        <div style={{ marginTop: '12px' }}>
          {visible.length === 0
            ? <p style={{ color: '#999' }}>No transactions to show.</p>
            : visible.map(t => (
                <TransactionRow key={t.id} transaction={t} onDelete={handleDelete} />
              ))
          }
        </div>
      </div>
    </div>
  );
}

export default App;
```

This is a fully functional budget tracker: add transactions, see them in the list, watch the summary update, filter by type, delete individual rows. Every lesson has contributed a piece.

---

## Exercises

> [!todo] Exercise 1 — Basic .map()
> Create a component called `NumberList` that accepts a `numbers` prop (an array of numbers) and renders each one in a `<li>` inside a `<ul>`. Each `<li>` should show the number and its square, e.g. `3 → 9`.
>
> Use it in `App` with:
> ```jsx
> <NumberList numbers={[1, 2, 3, 4, 5]} />
> ```
>
> Don't forget the `key` prop. Use the number itself as the key (it's unique in this case).

> [!todo] Exercise 2 — Dynamic List with State
> Build a component called `ShoppingList`. It should have a text input and an `Add` button. When submitted, the entered item is added to a list rendered below the input with `.map()`.
>
> Requirements:
> - Store the list in `useState` (an array of strings)
> - Clear the input after each submission
> - Show `'List is empty.'` when there are no items
> - Use `Date.now()` to generate keys: store objects `{ id, name }` instead of plain strings

> [!todo] Exercise 3 — Filter
> Extend the `ShoppingList` from Exercise 2 with a search input. As the user types in the search box, the list should filter in real time to show only items that contain the search text (case-insensitive).
>
> The full list should remain in state — only the displayed list is filtered. Clearing the search input should show all items again.
>
> Hint: derive `filteredItems` from the list using `.filter()` before rendering.

> [!todo] Exercise 4 — Delete
> Add a delete button to each row of your `ShoppingList`. Clicking it removes that item from the list.
>
> Write the `handleDelete(id)` function in the parent component. Pass it down to each row as a prop.

---

## Challenge

> [!danger] 🔥 Challenge
> Add two features to the full budget tracker from section 4.10:
>
> **Feature 1 — Sort Order**
> Add a sort toggle above the transaction list with two options: `Newest First` (default) and `Oldest First`. Since `Date.now()` IDs increase over time, you can sort by `id` to get chronological order:
> ```js
> const sorted = [...visible].sort((a, b) =>
>   sortOrder === 'newest' ? b.id - a.id : a.id - b.id
> );
> ```
> Render `sorted.map(...)` instead of `visible.map(...)`.
>
> **Feature 2 — Transaction Count Badge**
> Next to each filter button (`All`, `Income`, `Expenses`), show a count of how many transactions match that filter:
> - All (5)
> - Income (2)
> - Expenses (3)
>
> Calculate the counts from the `transactions` array. Do not store them in state — derive them.

---

## Lesson 4 Summary

- `for` loops are statements — they don't produce a value and can't go in JSX
- `.map()` transforms an array of data into an array of JSX elements, which React renders
- Every item in a rendered list needs a unique, stable `key` prop — use an ID, not the index
- Never mutate array state — always return a new array: `[...prev, newItem]` to add, `.filter()` to remove
- Derive totals and filtered views from the source array rather than storing duplicated state
- Use ternary (`? :`) to switch between two things; use `&&` to conditionally show one thing
- Watch out for the zero trap with `&&` — always compare numbers to a value, not rely on truthiness
- `.filter()` before `.map()` is the standard pattern for filtered lists

> When you can complete all four exercises and the challenge without looking anything up, you're ready for **Lesson 5: useEffect and Side Effects**.
