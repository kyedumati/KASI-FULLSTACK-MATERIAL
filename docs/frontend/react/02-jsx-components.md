---
lesson: true
category: React
short: JSX
description: JSX and components in React - what JSX is and how it becomes JavaScript, the five JSX rules (one root, closed tags, className, camelCase, curly braces), putting JavaScript values and expressions inside JSX, writing components as functions, one component per file with import and export, composing components into a page, and building the KSR Care header, hero, doctor card and footer.
---

# JSX & Components

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Explain what **JSX** is and what the browser actually receives
    - Follow the **five rules** that make JSX different from HTML
    - Put JavaScript **values and expressions** inside JSX with `{ }`
    - Write a **component**, put it in its own file, and import it
    - **Compose** components into a page: header, hero, doctor card, footer

**Prerequisites:** [Why React & Your First App](01-why-react-first-app.md)

!!! tip "Joining here?"
    Download the [project as lesson 1 left it](../../assets/frontend/react/ksr-care-lesson-01.zip), unzip it, and run `npm install` and then `npm run dev` inside the `ksr-care` folder.

## Where We Are

`App.jsx` shows a heading and a paragraph:

```{ .jsx .no-run title="src/App.jsx" }
function App() {
  return (
    <main className="container">
      <h1>KSR Care</h1>
      <p>Book a doctor's appointment in minutes.</p>
    </main>
  );
}

export default App;
```

A real page has a header, a banner, a list of doctors and a footer. If all of that goes into `App`, the function grows to hundreds of lines. This lesson splits the page into **components**, and explains the HTML-like syntax they return.

## What Is JSX?

The tags inside `return ( ... )` are not HTML and not a string. They are **JSX**: a syntax that lets you write what looks like HTML inside JavaScript.

Browsers don't understand JSX. Vite converts each tag into an ordinary JavaScript function call before the browser sees it:

=== "What you write (JSX)"

    ```{ .jsx .no-run }
    <h1 className="title">KSR Care</h1>
    ```

=== "What the browser receives (JavaScript)"

    ```{ .js .no-run }
    jsx("h1", { className: "title", children: "KSR Care" });
    ```

That function call creates a small JavaScript **object** that describes an `<h1>`. React reads those objects and creates the real DOM elements.

So JSX **is JavaScript**. Two things follow from that, and they explain every rule below:

1. JSX can go anywhere a JavaScript value can go: in a variable, in a `return`, inside an `if`.
2. JSX must follow JavaScript's rules, which are stricter than HTML's.

## The Five Rules of JSX

### Rule 1: Return one root element

A function returns **one** value, so a component returns **one** element. Two side-by-side elements are an error:

```{ .jsx .no-run }
// ✗ Error: Adjacent JSX elements must be wrapped in an enclosing tag
return (
  <h1>KSR Care</h1>
  <p>Book a doctor's appointment in minutes.</p>
);
```

Wrap them in a parent. If you don't want an extra `<div>` in the page, use a **fragment**, written as empty tags `<> </>`. A fragment groups elements without adding anything to the DOM:

```{ .jsx .no-run }
// ✓ A fragment: one root, no extra element on the page
return (
  <>
    <h1>KSR Care</h1>
    <p>Book a doctor's appointment in minutes.</p>
  </>
);
```

### Rule 2: Close every tag

HTML lets you write `<img>` and `<br>`. JSX doesn't. Tags without content close themselves with `/>`:

```{ .jsx .no-run }
<img src="/favicon.svg" alt="KSR Care logo" />
<br />
<input type="text" />
```

### Rule 3: `className`, not `class`

`class` is a reserved word in JavaScript (it declares a class), so JSX uses `className`. For the same reason, a label's `for` becomes `htmlFor`.

```{ .jsx .no-run }
<p className="doctor-meta">MBBS, MD</p>
<label htmlFor="email">Email</label>
```

### Rule 4: camelCase for attributes

Attributes made of several words are written in camelCase, like JavaScript properties:

| HTML | JSX |
|------|-----|
| `class` | `className` |
| `for` | `htmlFor` |
| `onclick` | `onClick` |
| `tabindex` | `tabIndex` |
| `maxlength` | `maxLength` |

Two exceptions keep their hyphens: `aria-*` and `data-*` attributes (`aria-label`, `data-id`).

### Rule 5: Curly braces switch to JavaScript

Inside JSX, text is just text. To use a JavaScript value, wrap it in `{ }`:

```{ .jsx .no-run }
const city = "Hyderabad";

<h1>Find the right doctor in city</h1>      // shows the word "city"
<h1>Find the right doctor in {city}</h1>    // shows "Hyderabad"
```

Rule 5 is the one you'll use most, so the next section looks at it closely.

## JavaScript Inside JSX

Any JavaScript **expression** can go between `{ }`. An expression is code that produces a value.

```{ .jsx .no-run }
const doctorCount = 8;
const fee = 600;
const name = "Dr. Asha Rao";

<p>{doctorCount} doctors</p>                    // a variable            → 8 doctors
<p>{doctorCount * 6} slots every day</p>        // arithmetic            → 48 slots every day
<p>{name.toUpperCase()}</p>                     // a method call         → DR. ASHA RAO
<p>{fee > 500 ? "Premium" : "Standard"}</p>     // a ternary             → Premium
<p>{`Fee: ₹${fee}`}</p>                         // a template literal    → Fee: ₹600
```

Statements don't produce a value, so they are **not** allowed inside `{ }`: no `if`, no `for`, no `let`. Use a ternary instead of `if` (lesson 4 covers this in detail).

Braces also work for **attribute values**. Use quotes for a fixed string and braces for a JavaScript value, never both:

```{ .jsx .no-run }
const logoUrl = "/favicon.svg";

<img src="/favicon.svg" alt="Logo" />     // a fixed string: quotes
<img src={logoUrl} alt="Logo" />          // a JavaScript value: braces
<img src="{logoUrl}" alt="Logo" />        // ✗ the text "{logoUrl}", not the variable
```

| What you put in `{ }` | What appears |
|-----------------------|--------------|
| A string or number | The text |
| `true`, `false`, `null`, `undefined` | **Nothing** (useful in lesson 4) |
| An array | Each item, one after another (lesson 4) |
| An object | An error: *Objects are not valid as a React child* |

!!! note "The `style` attribute takes an object"
    In JSX, `style` is a JavaScript object with camelCase properties, so you'll see double braces: the outer pair means "JavaScript here", the inner pair is the object.

    ```{ .jsx .no-run }
    <p style={{ color: "teal", fontSize: "1.2rem" }}>Open today</p>
    ```

    Prefer `className` and a stylesheet. Use `style` only for values calculated in JavaScript.

Comments inside JSX also need braces:

```{ .jsx .no-run }
<main>
  {/* The list of doctors goes here */}
</main>
```

## Components

A **component** is a JavaScript function that returns JSX. You already have one: `App`.

Three rules:

1. The name **starts with a capital letter**. React treats `<header>` as an HTML tag and `<Header />` as your component.
2. It **returns JSX** (one root element).
3. You use it like a tag: `<Header />`.

!!! example "Real-life analogy: the prescription pad"
    A clinic prints one prescription pad design: clinic name at the top, space for medicines in the middle, signature at the bottom. Every doctor uses the same design, and each sheet has different content. A component is the pad design. Each time you write `<DoctorCard />`, you tear off one sheet.

### Example 1: Your first extra component

Start in the same file. Add a `Hero` function above `App`, and use it inside `App`:

```{ .jsx .no-run title="src/App.jsx" }
function Hero() {
  return (
    <section className="hero">
      <h1>Find the right doctor in Hyderabad</h1>
      <p>8 doctors, 48 appointment slots every day.</p>
    </section>
  );
}

function App() {
  return (
    <main className="container">
      <Hero />
    </main>
  );
}

export default App;
```

Save, and the banner appears. `App` is now the **parent**, and `Hero` is its **child**.

### Example 2: One component per file

Real projects keep each component in its own file, in a `components` folder. Create the folder `src/components`, then create `Hero.jsx` inside it. This version also uses values in braces instead of typing the numbers into the text:

```jsx title="src/components/Hero.jsx"
function Hero() {
  const city = "Hyderabad";
  const doctorCount = 8;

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

Two things make a component file work:

- `export default Hero;` at the bottom shares the component.
- `import Hero from "./components/Hero.jsx";` at the top of another file uses it.

Delete the `Hero` function from `App.jsx` and import it instead:

```{ .jsx .no-run title="src/App.jsx" }
import Hero from "./components/Hero.jsx";

function App() {
  return (
    <main className="container">
      <Hero />
    </main>
  );
}

export default App;
```

The page looks the same. The code is now organised.

| File naming convention | Example |
|------------------------|---------|
| Component files: PascalCase, same name as the component | `DoctorCard.jsx` |
| One component per file, exported as default | `export default DoctorCard;` |
| Other JavaScript files: lowercase | `format.js`, `doctors.js` |

### Example 3: The rest of the page

Create three more components in `src/components`.

**The header**, with the site name and navigation. The links go nowhere yet; real pages arrive with the router in a later lesson.

```jsx title="src/components/Header.jsx"
function Header() {
  return (
    <header className="site-header">
      <div className="container header-inner">
        <a className="brand" href="/">
          KSR <span>Care</span>
        </a>
        <nav className="site-nav" aria-label="Main">
          <a href="/">Find doctors</a>
          <a href="/">My appointments</a>
          <a href="/">Log in</a>
        </nav>
      </div>
    </header>
  );
}

export default Header;
```

**The doctor card.** For now, the doctor's details are typed straight into the JSX:

```jsx title="src/components/DoctorCard.jsx"
function DoctorCard() {
  return (
    <article className="doctor-card">
      <div className="doctor-top">
        <div className="avatar" aria-hidden="true">
          AR
        </div>
        <div>
          <h3>Dr. Asha Rao</h3>
          <p className="doctor-speciality">Cardiologist</p>
          <p className="doctor-meta">MBBS, MD · 14 years experience</p>
        </div>
      </div>
      <div className="doctor-row">
        <span className="doctor-fee">₹600 consultation</span>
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

**The footer**, with the current year calculated by JavaScript:

```jsx title="src/components/Footer.jsx"
const year = new Date().getFullYear();

function Footer() {
  return (
    <footer className="site-footer">
      <p>© {year} KSR Care · A practice project from the React module</p>
    </footer>
  );
}

export default Footer;
```

`year` is calculated once, **above** the component, because it never changes while the page is open. Code above the function runs once when the file loads; code inside the function runs every time React renders the component.

## Composing the Page

Now assemble the page in `App.jsx`. This is **composition**: building a big component out of smaller ones.

```jsx title="src/App.jsx"
import Header from "./components/Header.jsx";
import Hero from "./components/Hero.jsx";
import DoctorCard from "./components/DoctorCard.jsx";
import Footer from "./components/Footer.jsx";

function App() {
  return (
    <>
      <Header />
      <main className="container">
        <Hero />
        <section className="section">
          <div className="section-head">
            <h2>Our doctors</h2>
          </div>
          <div className="doctor-grid">
            <DoctorCard />
            <DoctorCard />
            <DoctorCard />
          </div>
        </section>
      </main>
      <Footer />
    </>
  );
}

export default App;
```

`App` returns three siblings (`Header`, `main`, `Footer`), so they're wrapped in a fragment (rule 1).

![KSR Care with a header, a hero banner and three identical doctor cards](../../assets/frontend/react/02-components.png){ .ksr-shot data-page="/" data-width="1100" data-height="560" }

`<DoctorCard />` is written three times, and the card appears three times. One function, three uses. That's the reuse components give you.

The components form a tree. Open the **Components** tab of React Developer Tools to see the same picture:

```mermaid
flowchart TD
  App --> Header
  App --> Hero
  App --> D1["DoctorCard"]
  App --> D2["DoctorCard"]
  App --> D3["DoctorCard"]
  App --> Footer
```

!!! warning "All three cards show Dr. Asha Rao"
    The component is reusable, but its content is fixed. A clinic with three copies of the same doctor isn't much use. The next lesson fixes this with **props**: a way to pass different data to each card.

## How It Works Behind the Scenes

When React renders `<App />`:

1. React calls `App()`. It returns a description that mentions `Header`, `Hero`, three `DoctorCard`s and `Footer`.
2. React calls each of those functions. They return descriptions made of HTML tags (`header`, `section`, `article`...).
3. When only HTML tags are left, React creates the real DOM elements inside `<div id="root">`.

You never call `Hero()` yourself. You write `<Hero />` and React calls the function when it needs to. This matters from lesson 5 onwards, when React starts calling your components again as data changes.

## Common Mistakes

| Mistake | Error / Symptom | Fix |
|---------|-----------------|-----|
| Two root elements | `Adjacent JSX elements must be wrapped in an enclosing tag` | Wrap in `<> </>` or a parent element |
| `<img>` or `<br>` not closed | `Expected corresponding JSX closing tag` | `<img />`, `<br />` |
| `class="..."` | Console warning: `Invalid DOM property 'class'` | `className` |
| `<hero />` (lowercase) | Nothing appears; React creates an unknown `<hero>` tag | `<Hero />` |
| Forgetting to import a component | `Hero is not defined` | `import Hero from "./components/Hero.jsx";` |
| Forgetting `export default` | `does not provide an export named 'default'` | Add `export default Hero;` |
| `return` with JSX on the next line and no `(` | The component renders nothing | Put `(` on the same line as `return` |
| `{doctor}` where `doctor` is an object | `Objects are not valid as a React child` | Show one property: `{doctor.name}` |
| `src="{logoUrl}"` | The literal text `{logoUrl}` is used | Braces without quotes: `src={logoUrl}` |
| Calling the component: `{Hero()}` | Works now, breaks later with state | Always `<Hero />` |

## Practice Exercises

**Easy**

1. In `Hero.jsx`, change `city` to your own city and `doctorCount` to `12`. What does the second line show now?
2. Add a fourth link, "Help", to the header's navigation.
3. In `Footer.jsx`, add a second paragraph showing "Open 8 am to 8 pm".

**Medium**

4. Create a `Notice` component in its own file that shows `<p className="notice">Free follow-up within 7 days of your visit.</p>`. Show it under the hero.
5. In `Hero.jsx`, add a constant `isOpen = true` and show "Open now" or "Closed now" using a ternary inside braces.
6. This component has four JSX errors. Find and fix them:

    ```{ .jsx .no-run }
    function clinicInfo() {
      return (
        <h2 class="title">KSR Care Clinic</h2>
        <img src="/favicon.svg" alt="Logo">
      );
    }
    ```

**Challenge**

7. Create a `Stats` component that shows three numbers side by side, calculated from constants inside the component: number of doctors, total slots per day (`doctors × 6`), and total minutes of consultation per day (`slots × 15`). Show it under the hero.

??? success "Solutions (click to expand)"

    **1.** "12 doctors, 72 appointment slots every day." The slots update because they're calculated from `doctorCount`.

    **4.**

    ```{ .jsx .no-run title="src/components/Notice.jsx" }
    function Notice() {
      return <p className="notice">Free follow-up within 7 days of your visit.</p>;
    }

    export default Notice;
    ```

    In `App.jsx`: `import Notice from "./components/Notice.jsx";` and `<Notice />` after `<Hero />`.

    **5.**

    ```{ .jsx .no-run }
    const isOpen = true;
    // inside the JSX:
    <p>{isOpen ? "Open now" : "Closed now"}</p>
    ```

    **6.** Lowercase name, `class`, two root elements, unclosed `<img>`:

    ```{ .jsx .no-run }
    function ClinicInfo() {
      return (
        <>
          <h2 className="title">KSR Care Clinic</h2>
          <img src="/favicon.svg" alt="Logo" />
        </>
      );
    }
    ```

    **7.**

    ```{ .jsx .no-run title="src/components/Stats.jsx" }
    function Stats() {
      const doctors = 8;
      const slots = doctors * 6;
      const minutes = slots * 15;

      return (
        <div className="doctor-row">
          <p>{doctors} doctors</p>
          <p>{slots} slots a day</p>
          <p>{minutes} minutes of care a day</p>
        </div>
      );
    }

    export default Stats;
    ```

!!! note "Mini Assignment"
    In your `my-clinic` project from lesson 1, split the page into at least four components in a `components` folder: a header, a banner, one "service card" (used three times) and a footer. Use braces for at least three values.

## Interview Questions

!!! interview "1. What is JSX?"
    A syntax extension that lets you write HTML-like tags inside JavaScript. A build tool converts each tag into a function call that creates a JavaScript object describing the element. Browsers never see JSX itself.

!!! interview "2. Why `className` instead of `class`?"
    JSX is JavaScript, and `class` is a reserved word in JavaScript. JSX attributes follow the DOM property names, which are camelCase: `className`, `htmlFor`, `onClick`.

!!! interview "3. What is a fragment, and why use one?"
    `<> </>` (or `<Fragment>`) groups several elements under one root without adding an element to the DOM. Use it when a component must return siblings and an extra `<div>` would be unnecessary or would break the layout.

!!! interview "4. Why must component names start with a capital letter?"
    React uses the case to tell them apart: lowercase tags like `<header>` are treated as HTML elements, and capitalised tags like `<Header />` are treated as components, meaning functions to call.

!!! interview "5. Can a component return more than one element?"
    It must return a single root, but that root can be a fragment or an array, so it can render many elements. It can also return `null` to render nothing.

!!! interview "Scenario: a teammate's component renders nothing and there is no error. The code is `return` on one line and the JSX on the next. What's wrong?"
    JavaScript inserts a semicolon after a bare `return`, so the function returns `undefined` and the JSX below is never reached. Put an opening parenthesis on the same line: `return (`.

## Summary

| Idea | Remember |
|------|----------|
| JSX | HTML-like syntax that becomes JavaScript function calls |
| One root | Wrap siblings in a parent or a fragment `<> </>` |
| Close every tag | `<img />`, `<br />`, `<input />` |
| Attribute names | `className`, `htmlFor`, camelCase |
| JavaScript in JSX | `{expression}`; no statements |
| Component | A capital-letter function that returns JSX |
| Files | One component per file in `src/components`, `export default` |
| Use a component | `import Hero from "./components/Hero.jsx";` then `<Hero />` |
| Composition | Big components are built from small ones |

Stuck? Download the [finished project for this lesson](../../assets/frontend/react/ksr-care-lesson-02.zip).

**Next lesson:** [Props](03-props.md), where each doctor card receives its own data.
