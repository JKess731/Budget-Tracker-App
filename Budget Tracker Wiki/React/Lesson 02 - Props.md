# Lesson 2: Props

In Lesson 1 you built components and used JSX to put them on screen. But every value was hard-coded — the income was always `2400`, the name was always `'Jared'`, the month was always `'April'`. That works for a static page, but a real app needs components that can display different data depending on where and how they're used.

Props are how you pass data into a component. They're what turn a rigid, one-purpose function into a flexible, reusable building block. By the end of this lesson, you'll have a `SummaryCard` component that you can reuse three times with different data — the foundation of your tracker's summary bar.

---

## 2.1 What Are Props?

Props (short for properties) are the inputs to a component. You pass them in when you use the component, and the component reads them to decide what to render.

Think of a component without props as a function with no parameters:

```jsx
function greet() {
  return 'Hello, Jared!';
}
```

It always says the same thing. A component with props is like a function with parameters:

```jsx
function greet(name) {
  return `Hello, ${name}!`;
}
```

Now it can say hello to anyone. Props work exactly the same way — they're the parameters of a component.

> [!tip] Unity Analogy 🎮
> In Unity, you expose public fields on a script so you can set different values in the Inspector without changing the code. Props work the same way. You define what inputs a component accepts, then pass in different values each time you use it — without touching the component's code.

---

## 2.2 Passing Props

You pass props the same way you set attributes on an HTML element — as name/value pairs on the component tag:

```jsx
<SummaryCard label='Balance' amount={1450} />
```

- `label='Balance'` — passes a string. String values use quotes.
- `amount={1450}` — passes a number. Any JavaScript expression uses `{ }`.

You can pass any JavaScript value as a prop: strings, numbers, booleans, arrays, objects, even other components. The rule is simple: strings use quotes, everything else uses `{ }`.

```jsx
<SummaryCard label='Balance'   amount={1450}   positive={true} />
<SummaryCard label='Income'    amount={2400}   positive={true} />
<SummaryCard label='Expenses'  amount={950}    positive={false} />
```

Three uses of the same component, three different sets of data. The component code is written once.

---

## 2.3 Reading Props Inside a Component

Every component receives its props as a single object — conventionally named `props` — passed as the first argument to the function:

```jsx
function SummaryCard(props) {
  return (
    <div>
      <p>{props.label}</p>
      <p>${props.amount}</p>
    </div>
  );
}
```

`props` is just a plain JavaScript object. If you passed `label='Balance'` and `amount={1450}`, then inside the component `props.label` is `'Balance'` and `props.amount` is `1450`.

Here's the full picture — passing props and reading them:

```jsx
function SummaryCard(props) {
  return (
    <div>
      <p>{props.label}</p>
      <p>${props.amount}</p>
    </div>
  );
}

function App() {
  return (
    <div>
      <SummaryCard label='Balance'   amount={1450} />
      <SummaryCard label='Income'    amount={2400} />
      <SummaryCard label='Expenses'  amount={950}  />
    </div>
  );
}
```

The page renders three cards, each showing different data — from a single component definition.

---

## 2.4 Destructuring Props

Reading `props.label`, `props.amount` everywhere gets verbose. The standard React convention is to destructure props directly in the function signature. This is just JavaScript destructuring — nothing React-specific:

```jsx
// Instead of this:
function SummaryCard(props) {
  return <p>{props.label}: ${props.amount}</p>;
}

// Write this:
function SummaryCard({ label, amount }) {
  return <p>{label}: ${amount}</p>;
}
```

Both are identical — destructuring just makes it cleaner. You'll see this pattern everywhere in React code. Use it from the start and it'll feel natural quickly.

You can also set default values while destructuring:

```jsx
function SummaryCard({ label, amount, currency = '$' }) {
  return <p>{label}: {currency}{amount}</p>;
}
```

If no `currency` prop is passed, it falls back to `'$'`. More on defaults in section 2.6.

---

## 2.5 Props Are Read-Only

This is one of the most important rules in React: **a component must never modify its own props.**

Props flow one direction — from parent to child. The parent owns the data and passes it down. The child reads and displays it. If the data needs to change, the parent changes it and passes new props down. The child never reaches up and changes what it received.

```jsx
function SummaryCard({ amount }) {
  // ❌ WRONG — never modify props
  amount = amount * 2;

  // ✅ CORRECT — derive a new value, leave the prop alone
  const doubled = amount * 2;

  return <p>${amount}</p>;
}
```

This one-way flow is what makes React apps predictable. Data has a single source of truth — the parent — and components only ever display what they're given. You'll understand why this matters more when you reach state in Lesson 3.

> [!important] One-Way Data Flow
> Data in React flows down the component tree — from parent to child, never the other way. A child component can read its props. It cannot change them. This is called one-way data flow, and it's one of React's core design decisions.

---

## 2.6 Default Props

When a prop isn't passed, its value is `undefined`. If your component tries to use it, you'll get `undefined` rendering as nothing — or an error if you try to call a method on it. Default values prevent this.

The cleanest way is to set defaults directly in the destructuring:

```jsx
function SummaryCard({ label = 'Total', amount = 0, positive = true }) {
  return (
    <div>
      <p>{label}</p>
      <p style={{ color: positive ? 'green' : 'red' }}>
        ${amount}
      </p>
    </div>
  );
}
```

Now `<SummaryCard />` with no props at all renders safely: label shows `'Total'`, amount shows `0`, and the color defaults to green.

> [!note] When to Use Defaults
> Use defaults for optional props that have a sensible fallback. Don't use defaults to paper over required data that should always be passed — if a prop is truly required, let it fail loudly so you catch the missing data early.

---

## 2.7 The children Prop

There's one special prop that every component receives automatically: `children`. It contains whatever is placed between the component's opening and closing tags:

```jsx
// Instead of a self-closing tag:
<Card label='Balance' />

// You can use an opening/closing tag and put content inside:
<Card>
  <h2>Balance</h2>
  <p>$1,450</p>
</Card>
```

Inside `Card`, you access that content via `props.children` (or just `{ children }` when destructuring):

```jsx
function Card({ children }) {
  return (
    <div className='card'>
      {children}
    </div>
  );
}
```

`Card` doesn't need to know what's inside it — it just renders whatever was passed between its tags. This makes it a generic container that works with any content.

```jsx
function App() {
  return (
    <div>
      <Card>
        <h2>Balance</h2>
        <p>$1,450</p>
      </Card>

      <Card>
        <h2>Income</h2>
        <p>$2,400</p>
      </Card>
    </div>
  );
}
```

> [!tip] Unity Analogy 🎮
> Think of `children` like a placeholder in a Unity prefab — a slot in the parent that child content gets inserted into at runtime. The parent defines the container and layout; the caller decides what goes inside.

---

## 2.8 Passing Dynamic Data as Props

So far the props in examples have been hard-coded in JSX. In real apps, the data usually comes from variables. You pass variables as props using `{ }`:

```jsx
function App() {
  const income   = 2400;
  const expenses = 950;
  const balance  = income - expenses;

  return (
    <div>
      <SummaryCard label='Balance'   amount={balance}   positive={balance >= 0} />
      <SummaryCard label='Income'    amount={income}    positive={true} />
      <SummaryCard label='Expenses'  amount={expenses}  positive={false} />
    </div>
  );
}
```

`App` owns the data and does the calculation. `SummaryCard` just displays what it's given. This separation — one component owns the data, another displays it — is a pattern you'll use constantly.

Notice `positive={balance >= 0}`: you can pass the result of any expression as a prop. The expression evaluates first, and the result is what the component receives.

---

## 2.9 Passing Objects as Props

You can pass an entire object as a single prop instead of several individual props:

```jsx
// Individual props:
<SummaryCard label='Balance' amount={1450} positive={true} />

// As an object:
const card = { label: 'Balance', amount: 1450, positive: true };
<SummaryCard data={card} />

// Inside the component:
function SummaryCard({ data }) {
  return <p>{data.label}: ${data.amount}</p>;
}
```

There's also a shorthand for spreading all the properties of an object directly as props using the spread operator `...`:

```jsx
const card = { label: 'Balance', amount: 1450, positive: true };

// Spread passes each key as a separate prop:
<SummaryCard {...card} />

// This is exactly the same as:
<SummaryCard label='Balance' amount={1450} positive={true} />
```

The spread is convenient when you already have data in an object and don't want to manually list each key. You'll use this more once data comes from an array — which is covered in Lesson 4.

> [!warning] Don't Over-Spread
> Spreading props can make it hard to tell at a glance what a component actually receives. Use individual props when there are only a few. Reserve spreading for cases where data is already in an object shape and manually listing props would be redundant.

---

## 2.10 Building the SummaryCard Component

You now have everything you need to build a real piece of your Budget Tracker. Let's put it together properly.

Create a new file: `src/SummaryCard.jsx`

```jsx
// src/SummaryCard.jsx

function SummaryCard({ label, amount, positive = true }) {
  return (
    <div style={{
      border: '1px solid #ccc',
      borderRadius: '8px',
      padding: '16px',
      width: '140px',
      textAlign: 'center',
    }}>
      <p style={{ margin: '0 0 8px', color: '#666', fontSize: '14px' }}>
        {label}
      </p>
      <p style={{
        margin: 0,
        fontSize: '24px',
        fontWeight: 'bold',
        color: positive ? 'green' : 'red',
      }}>
        ${amount}
      </p>
    </div>
  );
}

export default SummaryCard;
```

Now update `src/App.jsx` to import and use it:

```jsx
// src/App.jsx
import SummaryCard from './SummaryCard';

function App() {
  const income   = 2400;
  const expenses = 950;
  const balance  = income - expenses;

  return (
    <div style={{ padding: '24px' }}>
      <h1>My Budget Tracker</h1>

      <div style={{ display: 'flex', gap: '16px', marginTop: '16px' }}>
        <SummaryCard label='Balance'   amount={balance}   positive={balance >= 0} />
        <SummaryCard label='Income'    amount={income}    positive={true} />
        <SummaryCard label='Expenses'  amount={expenses}  positive={false} />
      </div>
    </div>
  );
}

export default App;
```

Save both files. You should see three side-by-side cards: Balance in green, Income in green, Expenses in red. That's one component used three times with different props — the whole point of this lesson.

> [!info] One Component Per File
> You could define `SummaryCard` inside `App.jsx`, but the convention is to give each component its own file. The file name matches the component name. `App.jsx` imports what it needs. This keeps files focused and small. As your app grows, you'll have a file for each component — and the `src/` folder becomes a clear map of what your app contains.

---

## Exercises

Work through these in order. Each builds on the last.

> [!todo] Exercise 1 — Your First Prop
> Create a `Greeting` component in `App.jsx` that accepts a `name` prop and renders:
> ```
> Hello, [name]! Welcome to your budget tracker.
> ```
>
> Use it in `App` like this:
> ```jsx
> <Greeting name='Jared' />
> ```
>
> Then add a second prop: `month`. Display it so the component renders:
> ```
> Hello, Jared! Your April summary is below.
> ```

> [!todo] Exercise 2 — Reusable Component
> Write a `StatRow` component that accepts two props: `label` and `value`. It should render a single line like:
> ```
> Income: $2,400
> ```
>
> Use it three times in `App` — once for income, once for expenses, once for balance. All three should use the same `StatRow` component with different props.

> [!todo] Exercise 3 — Conditional Prop
> Extend your `StatRow` from Exercise 2 with a third prop: `highlight`. When `highlight` is `true`, render the value in bold. When `false` or not passed, render it normally.
>
> Pass `highlight={true}` for the balance row only. The income and expense rows should not pass this prop — let the default handle it.
>
> Hint: `fontWeight: highlight ? 'bold' : 'normal'`

> [!todo] Exercise 4 — The children Prop
> Create a `Section` component that accepts a `title` prop and a `children` prop. It should render:
> ```jsx
> <div>
>   <h2>{title}</h2>
>   {children}
> </div>
> ```
>
> Wrap your three `StatRow` components from Exercise 3 inside a `<Section title='April Summary'>`. The output should look the same, but `Section` now provides the heading.
>
> Then add a second `<Section title='Quick Info'>` below it with any two `<p>` tags of your choice inside.

---

## Challenge

> [!danger] 🔥 Challenge
> Build a `TransactionRow` component that displays a single transaction. It should accept these props:
> - `label` — transaction name (e.g. `'Rent'`, `'Paycheck'`)
> - `amount` — the dollar amount
> - `type` — either `'income'` or `'expense'`
>
> Requirements:
> - Show the label and the amount on the same line
> - Amount is green for income, red for expense
> - Show a `+` before income amounts and a `-` before expense amounts: `+$2,400` / `-$950`
> - If no `type` is passed, default to `'expense'`
>
> Use it in `App` to display three hard-coded transactions:
> ```jsx
> <TransactionRow label='Paycheck'  amount={2400} type='income'  />
> <TransactionRow label='Rent'      amount={950}  type='expense' />
> <TransactionRow label='Groceries' amount={120}  type='expense' />
> ```
>
> This is the component you'll eventually render dynamically from a list in Lesson 4. Get the display right now, so the Lesson 4 upgrade is just swapping hard-coded tags for a `.map()`.

---

## Lesson 2 Summary

- Props are the inputs to a component — passed as attributes, read inside the function
- Strings use quotes: `label='Balance'`. Everything else uses `{ }`: `amount={1450}`
- Destructure props in the function signature instead of reading from `props.x`
- Set default values in destructuring: `{ label = 'Total', amount = 0 }`
- Props are read-only — a component never modifies what it receives
- Data flows one direction: parent passes props down, child reads them
- `children` is a special prop that contains whatever is placed between a component's tags
- One component per file, named to match the component

> When you can complete all four exercises and the challenge without looking anything up, you're ready for **Lesson 3: State**.
