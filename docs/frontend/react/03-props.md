---
lesson: true
category: React
short: Props
description: Props in React - passing data from a parent component to a child, reading props with destructuring, strings versus braces for prop values, default values, why props are read-only, the children prop for wrapper components, one-way data flow, and making the KSR Care doctor card, avatar, badge and section components reusable.
---

# Props

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Pass data to a component with **props** and read it with destructuring
    - Choose between **quotes** and **braces** for a prop's value
    - Give a prop a **default value**
    - Explain why props are **read-only**, and what one-way data flow means
    - Build wrapper components with the **`children`** prop

**Prerequisites:** [JSX & Components](02-jsx-components.md)

!!! tip "Joining here?"
    Download the [project as lesson 2 left it](../../assets/frontend/react/ksr-care-lesson-02.zip), unzip it, and run `npm install` and then `npm run dev` inside the `ksr-care` folder.

## The Problem: Three Copies of One Doctor

The page shows `<DoctorCard />` three times, and every card says Dr. Asha Rao, because her details are typed inside the component:

```{ .jsx .no-run title="src/components/DoctorCard.jsx" }
<h3>Dr. Asha Rao</h3>
<p className="doctor-speciality">Cardiologist</p>
```

One fix would be a separate component per doctor: `AshaRaoCard`, `ImranKhanCard`, and so on. With 200 doctors, that's 200 files that differ only in their text.

You've solved this problem before. A function that always returns the same thing becomes useful when you give it **parameters**:

```{ .js .no-run }
function greet() { return "Hello, Asha"; }            // fixed
function greet(name) { return `Hello, ${name}`; }     // reusable
```

Components are functions, so they can take parameters too. In React, a component's parameters are called **props** (short for properties).

## What Are Props?

Props are the values a **parent** component passes to a **child** component. They are written like HTML attributes:

```{ .jsx .no-run }
<DoctorCard name="Dr. Asha Rao" fee={600} />
```

React collects all the attributes into **one object** and passes it to the component function as its only argument:

```{ .js .no-run }
{ name: "Dr. Asha Rao", fee: 600 }
```

!!! example "Real-life analogy: the appointment slip"
    Reception fills in a printed appointment slip: patient name, doctor, time. The slip's design is the same for everyone (the component); the handwritten details differ (the props). The patient can read the slip but can't change what reception wrote on it. Keep that last point in mind for later in this lesson.

## Your First Props

### Example 1: One prop

Start with the smallest change. Make only the name a prop. In `DoctorCard.jsx`, add a `props` parameter and use it for the heading:

```{ .jsx .no-run title="src/components/DoctorCard.jsx" hl_lines="1 9" }
function DoctorCard(props) {
  return (
    <article className="doctor-card">
      <div className="doctor-top">
        <div className="avatar" aria-hidden="true">
          AR
        </div>
        <div>
          <h3>{props.name}</h3>
          <p className="doctor-speciality">Cardiologist</p>
          {/* the rest stays the same for now */}
```

In `App.jsx`, give each card a name:

```{ .jsx .no-run title="src/App.jsx" }
<DoctorCard name="Dr. Asha Rao" />
<DoctorCard name="Dr. Imran Khan" />
<DoctorCard name="Dr. Meera Nair" />
```

Save. The three cards now have three different names. Everything else is still Dr. Rao's, because only the name is a prop so far.

### Example 2: Destructuring

Writing `props.` before every value gets noisy. Since `props` is an object, **destructure** it right in the parameter list. This is how almost all React code is written:

```{ .jsx .no-run }
function DoctorCard({ name }) {      // same as: const { name } = props;
  return <h3>{name}</h3>;
}
```

!!! warning "Don't forget the curly braces"
    `function DoctorCard(name)` (without braces) makes `name` the **whole props object**, and `{name}` in the JSX then fails with *Objects are not valid as a React child*. The braces in `({ name })` pick the `name` property out of the object.

### Example 3: Every detail as a prop

Now make all of the doctor's details props. Replace `DoctorCard.jsx`:

```{ .jsx .no-run title="src/components/DoctorCard.jsx" }
function DoctorCard({ name, speciality, qualification, experience, fee }) {
  return (
    <article className="doctor-card">
      <div className="doctor-top">
        <div className="avatar" aria-hidden="true">
          AR
        </div>
        <div>
          <h3>{name}</h3>
          <p className="doctor-speciality">{speciality}</p>
          <p className="doctor-meta">
            {qualification} · {experience} years experience
          </p>
        </div>
      </div>
      <div className="doctor-row">
        <span className="doctor-fee">₹{fee} consultation</span>
      </div>
      <div className="doctor-actions">
        <button type="button" className="btn btn-primary">
          Book appointment
        </button>
      </div>
    </article>
  );
}

export default DoctorCard;
```

And pass the details from `App.jsx`:

```{ .jsx .no-run title="src/App.jsx" }
<DoctorCard
  name="Dr. Asha Rao"
  speciality="Cardiologist"
  qualification="MBBS, MD"
  experience={14}
  fee={600}
/>
```

## Quotes or Braces?

Look at the props above: some use quotes, some use braces.

| Value | Syntax | Example |
|-------|--------|---------|
| A fixed **string** | Quotes | `name="Dr. Asha Rao"` |
| A **number** | Braces | `fee={600}` |
| A **boolean** | Braces | `availableToday={true}` |
| A **variable** or expression | Braces | `fee={baseFee + 100}` |
| An **object** or **array** | Braces | `doctor={doctor}` |
| A **function** | Braces | `onSelect={handleSelect}` |

The rule from lesson 2 still applies: quotes mean text, braces mean JavaScript.

!!! warning "`fee=\"600\"` is a string"
    With quotes, the component receives the string `"600"`, not the number `600`. It looks the same on screen, but `fee + 100` gives `"600100"`. Numbers always go in braces.

**Boolean shorthand:** writing only the prop name means `true`. Leaving the prop out means `undefined`.

```{ .jsx .no-run }
<DoctorCard availableToday={true} />   // true
<DoctorCard availableToday />          // also true (shorthand)
<DoctorCard />                         // undefined
```

## Default Values

If a parent doesn't pass a prop, its value is `undefined`. Give it a default with `=` in the destructuring, exactly like default parameters in any JavaScript function:

```{ .jsx .no-run }
function DoctorCard({ name, fee, availableToday = false }) {
```

Now a card without `availableToday` treats the doctor as not available today.

## Building Small Reusable Components

With props, small components become useful everywhere. Build three.

### A helper file first

Two pieces of logic don't belong inside a component: formatting rupees, and turning a name into initials for the avatar. Create a `utils` folder for plain JavaScript helpers:

```js title="src/utils/format.js"
export function formatRupees(amount) {
  return amount.toLocaleString("en-IN", {
    style: "currency",
    currency: "INR",
    maximumFractionDigits: 0,
  });
}

// "Dr. Asha Rao" -> "AR"
export function getInitials(name) {
  return name
    .replace("Dr. ", "")
    .split(" ")
    .map((word) => word[0])
    .join("");
}
```

These are named exports, so they're imported with braces: `import { formatRupees } from "../utils/format.js";`.

### Avatar: a prop used in a calculation

```jsx title="src/components/Avatar.jsx"
import { getInitials } from "../utils/format.js";

function Avatar({ name }) {
  return (
    <div className="avatar" aria-hidden="true">
      {getInitials(name)}
    </div>
  );
}

export default Avatar;
```

`<Avatar name="Dr. Imran Khan" />` shows **IK**. A prop doesn't have to be displayed directly; here it's the input to a function.

### Badge: a prop that changes the style

```jsx title="src/components/Badge.jsx"
function Badge({ tone = "muted", children }) {
  return <span className={`badge badge-${tone}`}>{children}</span>;
}

export default Badge;
```

- `tone` builds the class name with a template literal: `tone="success"` gives `className="badge badge-success"`. The stylesheet has `badge-success`, `badge-muted` and `badge-brand`.
- `tone` defaults to `"muted"`.
- `children` is new. The next section explains it.

## The `children` Prop

So far, props were attributes. Components can also have **content between their tags**, like HTML elements:

```{ .jsx .no-run }
<Badge tone="success">Available today</Badge>
```

Whatever you put between `<Badge>` and `</Badge>` arrives in a special prop called **`children`**. The component decides where to place it:

```{ .jsx .no-run }
<span className="badge badge-success">{children}</span>
```

`children` can be text, HTML elements, or other components. That makes it ideal for **wrappers**: components that provide a frame and let the parent fill it.

### Section: a wrapper component

Every section of KSR Care has the same frame: a heading, a short note on the right, then some content. Only the content differs.

```jsx title="src/components/Section.jsx"
function Section({ title, note, children }) {
  return (
    <section className="section">
      <div className="section-head">
        <h2>{title}</h2>
        <p>{note}</p>
      </div>
      {children}
    </section>
  );
}

export default Section;
```

| You write | `Section` receives |
|-----------|--------------------|
| `title="Our doctors"` | `title` |
| `note="3 doctors"` | `note` |
| Everything between `<Section>` and `</Section>` | `children` |

## The Finished Doctor Card

Put it together. The card now uses `Avatar`, `Badge` and `formatRupees`, and takes an `availableToday` prop with a default:

```jsx title="src/components/DoctorCard.jsx"
import Avatar from "./Avatar.jsx";
import Badge from "./Badge.jsx";
import { formatRupees } from "../utils/format.js";

function DoctorCard({ name, speciality, qualification, experience, fee, availableToday = false }) {
  return (
    <article className="doctor-card">
      <div className="doctor-top">
        <Avatar name={name} />
        <div>
          <h3>{name}</h3>
          <p className="doctor-speciality">{speciality}</p>
          <p className="doctor-meta">
            {qualification} · {experience} years experience
          </p>
        </div>
      </div>
      <div className="doctor-row">
        <span className="doctor-fee">{formatRupees(fee)} consultation</span>
        <Badge tone={availableToday ? "success" : "muted"}>
          {availableToday ? "Available today" : "Next available tomorrow"}
        </Badge>
      </div>
      <div className="doctor-actions">
        <button type="button" className="btn btn-primary">
          Book appointment
        </button>
      </div>
    </article>
  );
}

export default DoctorCard;
```

Notice `<Avatar name={name} />`: the card received `name` as a prop and **passes it on** to its own child. Data flows down the tree, one level at a time.

Make the hero reusable too:

```jsx title="src/components/Hero.jsx"
function Hero({ city, doctorCount }) {
  return (
    <section className="hero">
      <h1>Find the right doctor in {city}</h1>
      <p>
        {doctorCount} doctors, {doctorCount * 6} appointment slots every day.
      </p>
    </section>
  );
}

export default Hero;
```

And pass everything from `App.jsx`:

```jsx title="src/App.jsx"
import Header from "./components/Header.jsx";
import Hero from "./components/Hero.jsx";
import Section from "./components/Section.jsx";
import DoctorCard from "./components/DoctorCard.jsx";
import Footer from "./components/Footer.jsx";

function App() {
  return (
    <>
      <Header />
      <main className="container">
        <Hero city="Hyderabad" doctorCount={3} />
        <Section title="Our doctors" note="3 doctors">
          <div className="doctor-grid">
            <DoctorCard
              name="Dr. Asha Rao"
              speciality="Cardiologist"
              qualification="MBBS, MD"
              experience={14}
              fee={600}
              availableToday={true}
            />
            <DoctorCard
              name="Dr. Imran Khan"
              speciality="Dermatologist"
              qualification="MBBS, DDVL"
              experience={9}
              fee={500}
              availableToday
            />
            <DoctorCard
              name="Dr. Meera Nair"
              speciality="Paediatrician"
              qualification="MBBS, DCH"
              experience={21}
              fee={450}
            />
          </div>
        </Section>
      </main>
      <Footer />
    </>
  );
}

export default App;
```

![Three doctor cards, each with a different doctor, fee and availability badge](../../assets/frontend/react/03-props.png){ .ksr-shot data-page="/" data-width="1100" data-height="560" }

Check the three ways `availableToday` was passed: `={true}` for Dr. Rao, the shorthand for Dr. Khan, and left out for Dr. Nair (so the default `false` applies).

Open the **Components** tab of React Developer Tools and click a `DoctorCard`. The panel on the right lists its props and their values. This is the fastest way to answer "what did this component actually receive?".

## Props Are Read-Only

A component must **never change its own props**:

```{ .jsx .no-run }
function DoctorCard({ name, fee }) {
  fee = fee - 100;      // ✗ never do this
  ...
}
```

Props belong to the parent. The parent decides the values; the child only reads them. This is why the appointment slip analogy fits: the patient reads the slip but doesn't edit it.

If a component needs a different value, **calculate a new one** and leave the prop alone:

```{ .jsx .no-run }
const discountedFee = fee - 100;      // ✓ a new value; the prop is unchanged
```

This gives React apps **one-way data flow**: data moves **down** from parent to child through props, never sideways or upwards.

```mermaid
flowchart TD
  App -- "city, doctorCount" --> Hero
  App -- "title, note, children" --> Section
  App -- "name, speciality, fee, ..." --> DoctorCard
  DoctorCard -- "name" --> Avatar
  DoctorCard -- "tone, children" --> Badge
```

When something on screen is wrong, you look **upwards**: which parent passed this value? That makes bugs much easier to find than in code where anything can change anything.

"But what if the value needs to change when the user clicks?" Then it isn't a prop. It's **state**, which is lesson 5.

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| `function DoctorCard(name)` (no braces) | `Objects are not valid as a React child` | `function DoctorCard({ name })` |
| `fee="600"` | A string; arithmetic gives `"600100"` | `fee={600}` |
| Misspelt prop: `speciallity="..."` | The value is `undefined`; the text is blank; no error | Check spelling in parent and child |
| Changing a prop inside the component | Confusing bugs; lint errors | Calculate a new variable |
| `<Badge text="Available" />` when the component uses `children` | An empty badge | Put the content between the tags |
| Forgetting `{children}` in a wrapper | The content between the tags never appears | Render `{children}` |
| `class={...}` on your own component expecting styles | Nothing happens; it's just a prop called `class` | Pass `className` and use it inside the component |
| Passing a number without a default and doing maths | `NaN` on screen | Add a default: `{ experience = 0 }` |

## Practice Exercises

**Easy**

1. Add a fourth `DoctorCard` for "Dr. Vikram Reddy", Orthopaedic, "MBBS, MS", 17 years, ₹700, available today. Update the hero's `doctorCount` and the section's `note`.
2. Add a `city` prop to `DoctorCard` and show it after the experience: "MBBS, MD · 14 years experience · Hyderabad".
3. Change `Badge` so that `tone` defaults to `"brand"`. Which badge changes colour? Change it back.

**Medium**

4. Add a `rating` prop to `DoctorCard` with a default of `4.5`, and show it as "★ 4.8 rating" in a new `<p className="doctor-meta">`.
5. Create a `Button` component that takes `variant` (`"primary"` or `"outline"`, default `"primary"`) and `children`, and renders `<button type="button" className="btn btn-primary">`. Use it in `DoctorCard`.
6. A teammate wrote `<Avatar name={600} />` and the page crashed. Read the error in the Console and explain in one sentence why it happened.

**Challenge**

7. Create a `Card` wrapper component that renders `<article className="doctor-card">{children}</article>`. Rewrite `DoctorCard` to use it. Then use `Card` again to show a "Need help choosing?" box with a paragraph and a button, without writing any new CSS.

??? success "Solutions (click to expand)"

    **3.** No badge on this page changes, because every `<Badge>` in `DoctorCard` passes `tone` explicitly. A default only applies when the prop is missing.

    **4.**

    ```{ .jsx .no-run }
    function DoctorCard({ name, speciality, qualification, experience, fee, rating = 4.5, availableToday = false }) {
      // ...
      <p className="doctor-meta">★ {rating} rating</p>
    ```

    **5.**

    ```{ .jsx .no-run title="src/components/Button.jsx" }
    function Button({ variant = "primary", children }) {
      return (
        <button type="button" className={`btn btn-${variant}`}>
          {children}
        </button>
      );
    }

    export default Button;
    ```

    Used as `<Button>Book appointment</Button>` or `<Button variant="outline">Save</Button>`.

    **6.** `getInitials` calls `name.replace(...)`, and a number has no `replace` method: `name.replace is not a function`. The component expected a string.

    **7.**

    ```{ .jsx .no-run title="src/components/Card.jsx" }
    function Card({ children }) {
      return <article className="doctor-card">{children}</article>;
    }

    export default Card;
    ```

    ```{ .jsx .no-run }
    <Card>
      <h3>Need help choosing?</h3>
      <p className="doctor-meta">Call our help desk and we'll suggest a doctor.</p>
      <Button variant="outline">Call 1800 000 000</Button>
    </Card>
    ```

!!! note "Mini Assignment"
    In your `my-clinic` project, turn the "service card" into a component with at least four props (title, description, price, and a boolean such as `popular` with a default). Show a `Badge` when `popular` is true, and wrap the cards in a `Section` component that uses `children`.

## Interview Questions

!!! interview "1. What are props?"
    The inputs a parent component passes to a child component, written like attributes. The child receives them as a single object, usually destructured in the function's parameter list.

!!! interview "2. Can a component change its props?"
    No. Props are read-only. The parent owns the data, and the child only reads it. If a value must change over time, it belongs in state, and the component that owns the state passes the new value down.

!!! interview "3. What is the `children` prop?"
    The content placed between a component's opening and closing tags. The component renders it wherever it puts `{children}`. It's used for wrappers such as cards, sections, layouts and modals.

!!! interview "4. What is one-way data flow?"
    Data moves in one direction: down the component tree, from parent to child, through props. A child can't change the parent's data directly. This makes it easy to trace where a value came from.

!!! interview "5. What is the difference between `fee=\"600\"` and `fee={600}`?"
    Quotes pass the string `"600"`; braces pass the JavaScript number `600`. Braces are needed for anything that isn't a fixed string: numbers, booleans, variables, objects, arrays and functions.

!!! interview "Scenario: a card shows a blank where the speciality should be, and there's no error in the Console. How do you debug it?"
    Open React Developer Tools, select the card, and check its props. A missing or misspelt prop is `undefined`, which renders as nothing. Then compare the prop name in the parent (`speciallity`) with the name the child destructures (`speciality`).

## Summary

| Task | Code |
|------|------|
| Pass props | `<DoctorCard name="Dr. Asha Rao" fee={600} />` |
| Read props | `function DoctorCard({ name, fee }) { ... }` |
| String value | `name="Dr. Asha Rao"` |
| Anything else | `fee={600}`, `availableToday={true}`, `doctor={doctor}` |
| Boolean shorthand | `<DoctorCard availableToday />` |
| Default value | `function Badge({ tone = "muted" }) { ... }` |
| Content between tags | `function Section({ children }) { ... {children} ... }` |
| Rule | Props are read-only; data flows down |

Stuck? Download the [finished project for this lesson](../../assets/frontend/react/ksr-care-lesson-03.zip).

**Next lesson:** [Lists & Conditional Rendering](04-lists-conditional-rendering.md), where the cards come from an array of doctors instead of being typed by hand.
