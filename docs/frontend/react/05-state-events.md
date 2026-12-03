---
lesson: true
category: React
short: State
description: State and events in React - handling clicks with onClick, why a normal variable cannot update the screen, the useState hook, how setting state makes React render the component again, state as a snapshot and the updater function, each component instance keeping its own state, passing a function as a prop so a child can change a parent's state, and building the KSR Care save button, speciality filter and time slot picker.
---

# State & Events

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Respond to clicks with **event handlers**
    - Explain why a normal variable can't update the screen, and use **`useState`** instead
    - Describe what happens when state changes: React **renders the component again**
    - Use the **updater function** when the new state depends on the old state
    - Let a child change a parent's state by passing a **function as a prop**

**Prerequisites:** [Lists & Conditional Rendering](04-lists-conditional-rendering.md)

!!! tip "Joining here?"
    Download the [project as lesson 4 left it](../../assets/frontend/react/ksr-care-lesson-04.zip), unzip it, and run `npm install` and then `npm run dev` inside the `ksr-care` folder.

## The Problem: A Page That Can't Change

KSR Care shows eight doctors, and nothing on it responds to the user. The last lesson ended with this line in `App.jsx`:

```{ .jsx .no-run title="src/App.jsx" }
const speciality = "All";
```

To see cardiologists, you edited the code. A patient needs to click a button instead. For that, two things must happen:

1. The app must **notice the click**. That's an **event handler**.
2. The app must **remember the new choice and re-draw the list**. That's **state**.

We'll learn both on a tiny example first, then build three real features.

## Responding to Events

You attach an event handler in JSX with a camelCase attribute such as `onClick`, and give it a **function**:

```{ .jsx .no-run }
function handleClick() {
  console.log("Button clicked");
}

<button type="button" onClick={handleClick}>Add patient</button>
```

Compare this with the JavaScript module, where you wrote `button.addEventListener("click", handleClick)`. Same idea; React does the `addEventListener` for you.

!!! warning "Pass the function. Don't call it."
    ```{ .jsx .no-run }
    <button onClick={handleClick}>     // ✓ passes the function; React calls it on click
    <button onClick={handleClick()}>   // ✗ calls it immediately, while rendering
    ```

    With `()`, the function runs as soon as the component renders, and the click does nothing. To pass an argument, wrap the call in an arrow function: `onClick={() => selectSlot("10:30")}`.

| Convention | Example |
|------------|---------|
| Event attributes: `on` + event name | `onClick`, `onChange`, `onSubmit` |
| Handler functions: `handle` + what happened | `handleClick`, `handleSubmit` |
| Short handlers can be written inline | `onClick={() => setIsSaved(true)}` |

## Why a Normal Variable Doesn't Work

For experiments, create a `playground` folder with a small counter for the clinic's waiting room. This first version uses a normal variable:

```{ .jsx .no-run title="src/playground/Counter.jsx" }
function Counter() {
  let count = 0;

  function handleClick() {
    count = count + 1;
    console.log("count is now", count);
  }

  return (
    <div className="playground">
      <p>Patients waiting: {count}</p>
      <button type="button" className="btn btn-outline" onClick={handleClick}>
        Add patient
      </button>
    </div>
  );
}

export default Counter;
```

Show it in `App.jsx`: add `import Counter from "./playground/Counter.jsx";` at the top, and `<Counter />` on the line after `<Hero ... />`.

Open the Console (++f12++) and click **Add patient** twice:

```{ .text .output }
count is now 1
count is now 2
```

The Console shows the variable changing. The page still says **Patients waiting: 0**.

Two things are missing:

1. **Nobody told React.** Changing a variable is invisible to React, so it doesn't run `Counter()` again, and the JSX on the page still contains the old value.
2. **Even if React did run it again**, the first line is `let count = 0;`. A function's local variables start fresh on every call. The count would be 0 again.

So we need a value that **survives between calls** of the component function, and a way to change it that **tells React to re-draw**. That is exactly what state is.

## `useState`: A Component's Memory

Replace the counter with this version:

```jsx title="src/playground/Counter.jsx"
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);
  console.log("Counter rendered, count =", count);

  return (
    <div className="playground">
      <p>Patients waiting: {count}</p>
      <button type="button" className="btn btn-outline" onClick={() => setCount(count + 1)}>
        Add patient
      </button>
    </div>
  );
}

export default Counter;
```

Click **Add patient** twice. The page now counts:

![The counter showing Patients waiting: 2 after two clicks](../../assets/frontend/react/05-counter.png){ .ksr-shot data-page="/" data-width="1100" data-clip=".playground" data-actions="click:.playground button | click:.playground button" }

One line does the work:

```{ .jsx .no-run }
const [count, setCount] = useState(0);
```

| Part | Meaning |
|------|---------|
| `useState(0)` | "React, remember a value for this component. Start it at `0`." |
| `count` | The **current** value. Read it like any variable |
| `setCount` | The **setter**: the only correct way to change the value |
| `[count, setCount]` | Array destructuring: `useState` returns a pair |

The naming convention is always `[something, setSomething]`.

`useState` is a **hook**: a special React function whose name starts with `use`. Hooks let a component use React features such as memory. You'll meet more hooks in later lessons.

!!! example "Real-life analogy: the token display at reception"
    The clinic has a token display on the wall, and only the receptionist can change it. A doctor doesn't walk over and repaint the number; the doctor tells reception "next", reception updates the number, and the display re-draws. `count` is the number on the display. `setCount` is telling reception. React is the display re-drawing itself.

### What happens when you click

Look at the Console after loading the page and clicking twice:

```{ .text .output }
Counter rendered, count = 0
Counter rendered, count = 0
Counter rendered, count = 1
Counter rendered, count = 1
Counter rendered, count = 2
Counter rendered, count = 2
```

The component function ran again after each click, each time with a new value of `count`. That's the cycle at the heart of React:

```mermaid
flowchart LR
  A["1. User clicks"] --> B["2. Handler calls setCount(1)"]
  B --> C["3. React calls Counter() again"]
  C --> D["4. useState returns 1"]
  D --> E["5. React updates the page"]
  E --> A
```

When a component function runs, we say the component **renders**. Running again because state changed is a **re-render**.

!!! note "Why is every line printed twice?"
    In development, `<StrictMode>` (in `main.jsx`) renders each component **twice** on purpose, to help you find mistakes. Chrome shows the second line dimmed. It doesn't happen in the built app. Don't remove `StrictMode` to "fix" it.

Remove the `console.log` line when you've seen this.

## State Is a Snapshot

One behaviour surprises everyone once. A family of three arrives, so the handler adds one patient three times:

```{ .jsx .no-run title="src/playground/Counter.jsx" }
function handleAddFamily() {
  setCount(count + 1);
  setCount(count + 1);
  setCount(count + 1);
  console.log("count inside the handler:", count);
}

// in the JSX:
<button type="button" className="btn btn-outline" onClick={handleAddFamily}>
  Add a family of 3
</button>
```

Click once, starting from 0:

```{ .text .output }
count inside the handler: 0
```

The page shows **Patients waiting: 1**, not 3. And the log says 0, even though it comes *after* three calls to `setCount`.

The reason: within one render, `count` is a **fixed value**, like a photograph. During this render `count` is `0`, so the handler really says:

```{ .js .no-run }
setCount(0 + 1);
setCount(0 + 1);
setCount(0 + 1);
```

"Set it to 1", three times. `setCount` doesn't change the `count` variable you're holding. It asks React to render **again** with a new value. The new value only exists in the **next** render.

### The updater function

When the new state depends on the previous state, pass a **function** to the setter. React gives it the latest value:

```{ .jsx .no-run }
function handleAddFamily() {
  setCount((current) => current + 1);
  setCount((current) => current + 1);
  setCount((current) => current + 1);
}
```

Click once: **Patients waiting: 3**. React runs the three functions in order: 0 → 1 → 2 → 3.

| Form | Meaning | Use when |
|------|---------|----------|
| `setCount(5)` | "Set it to 5" | The new value doesn't depend on the old one |
| `setCount(count + 1)` | "Set it to this render's count, plus 1" | Fine for one update per click |
| `setCount((current) => current + 1)` | "Add 1 to whatever it is now" | Several updates in a row, or when in doubt |

The playground has done its job. Remove `<Counter />` and its import from `App.jsx`. You can keep or delete the file.

## Feature 1: The Save Button

Patients want to mark doctors they like. Each card gets a button that switches between "♡ Save" and "♥ Saved". A value with two possibilities is a **boolean** state.

In `DoctorCard.jsx`, import `useState`, add the state at the top of the component, and add a second button:

```{ .jsx .no-run title="src/components/DoctorCard.jsx" }
import { useState } from "react";
// ...the other imports stay

function DoctorCard({ doctor }) {
  const { name, speciality, qualification, experience, fee, rating, availableToday } = doctor;
  const [isSaved, setIsSaved] = useState(false);

  return (
    <article className="doctor-card">
      {/* ...the top of the card stays the same... */}
      <div className="doctor-actions">
        <button type="button" className="btn btn-primary">
          Book appointment
        </button>
        <button
          type="button"
          className={isSaved ? "btn btn-outline is-active" : "btn btn-outline"}
          aria-pressed={isSaved}
          onClick={() => setIsSaved(!isSaved)}
        >
          {isSaved ? "♥ Saved" : "♡ Save"}
        </button>
      </div>
    </article>
  );
}
```

`setIsSaved(!isSaved)` flips the boolean. Three things in the JSX depend on `isSaved`: the class, the `aria-pressed` attribute (for screen readers) and the text. You wrote no code to update them. They're **calculated from state** on every render.

Click Save on the first and third cards:

![The first and third doctor cards show a filled heart and the word Saved](../../assets/frontend/react/05-save.png){ .ksr-shot data-page="/" data-width="1100" data-height="620" data-actions="click:.doctor-card:nth-child(1) .btn-outline | click:.doctor-card:nth-child(3) .btn-outline" }

### Each card has its own state

Only the cards you clicked changed. There's one `DoctorCard` function, but eight cards on screen, and **each one has its own separate `isSaved`**. React stores state per component **instance** (per position in the tree, identified by its key), not per function.

Open React Developer Tools, select a `DoctorCard`, and you'll see its state under **hooks**. Click Save and watch it flip between `false` and `true`.

## Feature 2: The Speciality Filter

Now the feature this lesson started with. The patient clicks a speciality, and the list shows matching doctors.

### Where should the state live?

Before writing code, ask: **which components need this value?**

- The **filter buttons** need it, to highlight the selected one.
- The **doctor list** needs it, to show the right doctors.
- The **section note** ("2 of 8 doctors") needs it too.

All three are inside `App`. State goes in the **closest component that contains everyone who needs it**, so `speciality` lives in `App`. `App` then passes it down as props.

### A child that changes its parent's state

There's a puzzle. The buttons are in a child component, `SpecialityFilter`, but the state is in `App`. Props only flow down, and a child can't change its props. So how does a click in the child change state in the parent?

The parent passes down a **function**. The child calls it. Functions are values, so they travel through props like any other value.

```mermaid
flowchart TD
  App["App<br/>state: speciality"]
  App -- "selected = speciality (data goes down)" --> F["SpecialityFilter"]
  F -. "onSelect('Cardiologist') (the child calls the function)" .-> App
  App -- "doctors = visibleDoctors" --> L["DoctorList"]
```

Create the filter component:

```jsx title="src/components/SpecialityFilter.jsx"
function SpecialityFilter({ specialities, selected, onSelect }) {
  return (
    <div className="chips" role="group" aria-label="Filter by speciality">
      {specialities.map((speciality) => (
        <button
          key={speciality}
          type="button"
          className={speciality === selected ? "chip is-active" : "chip"}
          aria-pressed={speciality === selected}
          onClick={() => onSelect(speciality)}
        >
          {speciality}
        </button>
      ))}
    </div>
  );
}

export default SpecialityFilter;
```

| Prop | Type | Purpose |
|------|------|---------|
| `specialities` | Array of strings | Which buttons to show |
| `selected` | String | Which one is active now |
| `onSelect` | **Function** | What to call when a button is clicked |

This component has **no state of its own**. It shows what it's told (`selected`) and reports clicks (`onSelect`). It doesn't know or care what the parent does with them. By convention, props that receive a function start with `on`.

Notice `onClick={() => onSelect(speciality)}`: an arrow function is needed because we're passing an argument.

### Wire it up in App

Turn the constant into state. Three changes: the `useState` import, the `specialities` array, and the `useState` line. Then render the filter above the list.

```jsx title="src/App.jsx" hl_lines="1 5 10 13 24 25 26 27 28"
import { useState } from "react";
import Header from "./components/Header.jsx";
import Hero from "./components/Hero.jsx";
import Section from "./components/Section.jsx";
import SpecialityFilter from "./components/SpecialityFilter.jsx";
import DoctorList from "./components/DoctorList.jsx";
import Footer from "./components/Footer.jsx";
import doctors from "./data/doctors.js";

const specialities = ["All", ...new Set(doctors.map((doctor) => doctor.speciality))];

function App() {
  const [speciality, setSpeciality] = useState("All");

  const visibleDoctors =
    speciality === "All" ? doctors : doctors.filter((doctor) => doctor.speciality === speciality);

  return (
    <>
      <Header />
      <main className="container">
        <Hero city="Hyderabad" doctorCount={doctors.length} />
        <Section title="Our doctors" note={`${visibleDoctors.length} of ${doctors.length} doctors`}>
          <SpecialityFilter
            specialities={specialities}
            selected={speciality}
            onSelect={setSpeciality}
          />
          <DoctorList doctors={visibleDoctors} />
        </Section>
      </main>
      <Footer />
    </>
  );
}

export default App;
```

- `specialities` is built from the data: every speciality once (a `Set` removes duplicates), with `"All"` in front. It sits **above** the component because it never changes.
- `onSelect={setSpeciality}` passes the setter itself. When a chip calls `onSelect("Dermatologist")`, it's calling `setSpeciality("Dermatologist")`.
- `visibleDoctors` didn't change at all from lesson 4. It was already calculated from `speciality`; now `speciality` can change.

Click **Dermatologist**:

![The Dermatologist chip is highlighted and two dermatologists are listed](../../assets/frontend/react/05-filter.png){ .ksr-shot data-page="/" data-width="1100" data-height="560" data-actions="click:text=Dermatologist" }

Follow one click through the app:

1. The chip's `onClick` calls `onSelect("Dermatologist")`, which is `setSpeciality("Dermatologist")`.
2. React renders `App` again. `useState` now returns `"Dermatologist"`.
3. `visibleDoctors` is recalculated: two doctors.
4. `App` passes new props to `Section`, `SpecialityFilter` and `DoctorList`, so they render again too.
5. React compares the result with the page and updates only what differs.

One call to a setter. The chip highlight, the count and the list all follow, because all three are calculated from the same state.

## Feature 3: The Time Slot Picker

Last feature: clicking **Book appointment** opens a slot picker inside the card. The patient picks a free time and confirms.

Each doctor in `doctors.js` already has `slots` (all times) and `bookedSlots` (times already taken).

This component needs to remember two things, so it has **two state variables**:

| State | Type | Starts as | Meaning |
|-------|------|-----------|---------|
| `selectedSlot` | String or `null` | `null` | The time the patient clicked; `null` means none yet |
| `isConfirmed` | Boolean | `false` | Whether the patient pressed Confirm |

```jsx title="src/components/SlotPicker.jsx"
import { useState } from "react";

function SlotPicker({ doctorName, slots, bookedSlots }) {
  const [selectedSlot, setSelectedSlot] = useState(null);
  const [isConfirmed, setIsConfirmed] = useState(false);

  if (isConfirmed) {
    return (
      <div className="slot-picker">
        <p className="notice" role="status">
          Request sent: {doctorName} at {selectedSlot}
        </p>
      </div>
    );
  }

  return (
    <div className="slot-picker">
      <h4>Pick a time slot</h4>
      <div className="slots">
        {slots.map((slot) => (
          <button
            key={slot}
            type="button"
            className={slot === selectedSlot ? "slot is-selected" : "slot"}
            aria-pressed={slot === selectedSlot}
            disabled={bookedSlots.includes(slot)}
            onClick={() => setSelectedSlot(slot)}
          >
            {slot}
          </button>
        ))}
      </div>
      <button
        type="button"
        className="btn btn-primary"
        disabled={selectedSlot === null}
        onClick={() => setIsConfirmed(true)}
      >
        {selectedSlot ? `Confirm ${selectedSlot}` : "Select a time"}
      </button>
    </div>
  );
}

export default SlotPicker;
```

Everything here is something you already know, combined:

- A **list** with keys (lesson 4): one button per slot.
- **Conditional rendering** (lesson 4): an early return after confirming; a ternary for the class and the button text.
- A **calculated** `disabled`: booked slots can't be clicked, and Confirm is disabled until a slot is selected. Neither is stored in state; both are worked out from data that already exists.

### Open and close the picker from the card

The card needs one more boolean state, `isBooking`, to show or hide the picker. Here is the finished card:

```jsx title="src/components/DoctorCard.jsx" hl_lines="4 9 10 30 31 32 42 43 44"
import { useState } from "react";
import Avatar from "./Avatar.jsx";
import Badge from "./Badge.jsx";
import SlotPicker from "./SlotPicker.jsx";
import { formatRupees } from "../utils/format.js";

function DoctorCard({ doctor }) {
  const { name, speciality, qualification, experience, fee, rating, availableToday } = doctor;
  const [isSaved, setIsSaved] = useState(false);
  const [isBooking, setIsBooking] = useState(false);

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
          <p className="doctor-meta">{rating ? `★ ${rating} rating` : "New on KSR Care"}</p>
        </div>
      </div>
      <div className="doctor-row">
        <span className="doctor-fee">{formatRupees(fee)} consultation</span>
        {availableToday && <Badge tone="success">Available today</Badge>}
      </div>
      <div className="doctor-actions">
        <button type="button" className="btn btn-primary" onClick={() => setIsBooking(!isBooking)}>
          {isBooking ? "Close" : "Book appointment"}
        </button>
        <button
          type="button"
          className={isSaved ? "btn btn-outline is-active" : "btn btn-outline"}
          aria-pressed={isSaved}
          onClick={() => setIsSaved(!isSaved)}
        >
          {isSaved ? "♥ Saved" : "♡ Save"}
        </button>
      </div>
      {isBooking && (
        <SlotPicker doctorName={name} slots={doctor.slots} bookedSlots={doctor.bookedSlots} />
      )}
    </article>
  );
}

export default DoctorCard;
```

Click **Cardiologist**, then **Book appointment** on Dr. Asha Rao, then **10:30**:

![Dr. Asha Rao's card with the slot picker open, 10:30 selected, and two booked slots struck through](../../assets/frontend/react/05-slots.png){ .ksr-shot data-page="/" data-width="1100" data-height="830" data-actions="click:text=Cardiologist | click:.doctor-card:nth-child(1) .btn-primary | click:.doctor-card:nth-child(1) .slot:nth-child(3)" }

10:00 and 17:00 are struck through and can't be clicked, because they're in Dr. Rao's `bookedSlots`. Press **Confirm 10:30**:

![The slot picker replaced by a green message: Request sent: Dr. Asha Rao at 10:30](../../assets/frontend/react/05-confirmed.png){ .ksr-shot data-page="/" data-width="1100" data-height="760" data-actions="click:text=Cardiologist | click:.doctor-card:nth-child(1) .btn-primary | click:.doctor-card:nth-child(1) .slot:nth-child(3) | click:.slot-picker .btn-primary" }

Nothing is sent anywhere yet. Real bookings need a form and an API, which come in the next lessons.

!!! warning "Try this: state disappears"
    Save Dr. Asha Rao, then click **Dermatologist**, then **All**. Her card is back to "♡ Save".

    When you filtered, her card was **removed** from the page, and React threw its state away. When she came back, React created a **new** card, starting from `useState(false)`. State lives only as long as its component is on screen.

    For "saved doctors" this is a real bug, and the header should show a saved count too. The fix is to move that state **up** into a component that stays on screen, as you did with `speciality`. That's the subject of lesson 7, [Thinking in React](07-thinking-in-react.md).

## State vs Props

| | Props | State |
|---|-------|-------|
| Where does it come from? | The **parent** passes it in | The component **creates** it with `useState` |
| Who can change it? | Only the parent | Only the component itself, through the setter |
| What happens on change? | The component re-renders | The component re-renders |
| Example | `doctor`, `selected`, `onSelect` | `isSaved`, `speciality`, `selectedSlot` |

One component's state often becomes another component's props: `speciality` is **state** in `App` and arrives as the **prop** `selected` in `SpecialityFilter`.

### What should be state?

Use state only for values that **change over time** and **can't be calculated** from something else.

| Value | State? | Why |
|-------|--------|-----|
| `speciality` | Yes | Changes when the user clicks; nothing else tells you what it is |
| `visibleDoctors` | **No** | Calculated from `doctors` and `speciality` |
| `visibleDoctors.length` | **No** | Calculated from `visibleDoctors` |
| The list of `doctors` | No (for now) | It never changes while the app runs |
| "Is the Confirm button disabled?" | **No** | Calculated from `selectedSlot` |

Storing a calculated value in state means two things must be updated together, and one day they won't be.

## Rules of Hooks

Hooks have two rules. The linter in your project (`npm run lint`) checks them.

1. **Call hooks at the top level of a component.** Not inside `if`, loops or nested functions. React identifies each state by the order of the `useState` calls, so the order must be the same on every render.
2. **Call hooks only from components** (or from other hooks), never from ordinary functions.

```{ .jsx .no-run }
function SlotPicker({ slots }) {
  if (slots.length === 0) {
    return null;
  }
  const [selectedSlot, setSelectedSlot] = useState(null);   // ✗ after an early return
}
```

That's why every `useState` in this lesson sits at the very top of its component, **before** any early return.

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| `onClick={handleClick()}` | Runs during render; clicking does nothing | `onClick={handleClick}` |
| `onClick={setIsSaved(true)}` | `Too many re-renders` error | `onClick={() => setIsSaved(true)}` |
| Changing state directly: `count = count + 1` or `isSaved = true` | The screen doesn't change | Always use the setter |
| Reading state right after setting it | The old value | It changes in the **next** render; use a local variable for the new value |
| `setCount(count + 1)` several times in a row | Only one update is applied | `setCount((current) => current + 1)` |
| `useState` inside an `if` or after an early return | `Rendered more hooks than during the previous render` | Move hooks to the top of the component |
| Forgetting to import `useState` | `useState is not defined` | `import { useState } from "react";` |
| Storing a calculated value in state | Two values that drift apart | Calculate it during render |
| Round brackets: `const (count, setCount) = useState(0)` | Syntax error | Square brackets: `[count, setCount]` |

## Practice Exercises

**Easy**

1. In the playground counter, add a "Reset" button that sets the count back to 0.
2. Add a "Remove patient" button to the counter. The count must never go below 0.
3. In `DoctorCard`, show a `<Badge tone="brand">Saved</Badge>` next to the fee when the doctor is saved.

**Medium**

4. Add an "Available today only" toggle button above the list in `App`. It needs one boolean state, and the filter must combine it with the speciality.
5. After a booking is confirmed, show a "Change time" button in the slot picker that returns to the slot list with the same slot still selected.
6. In `SlotPicker`, show "4 of 6 slots free" above the slot buttons. Should this be state? Explain your answer in one sentence, then write it.

**Challenge**

7. Add sorting. Above the list, show three chips: "Recommended", "Fee: low to high" and "Experience: high to low". Keep the choice in state in `App`, and sort `visibleDoctors` without changing the original array. Reuse `SpecialityFilter` for the chips if you can (what would you rename it to?).

??? success "Solutions (click to expand)"

    **1 and 2.**

    ```{ .jsx .no-run }
    <button type="button" className="btn btn-outline" onClick={() => setCount(0)}>
      Reset
    </button>
    <button
      type="button"
      className="btn btn-outline"
      onClick={() => setCount((current) => Math.max(0, current - 1))}
    >
      Remove patient
    </button>
    ```

    **3.**

    ```{ .jsx .no-run }
    {isSaved && <Badge tone="brand">Saved</Badge>}
    ```

    **4.**

    ```{ .jsx .no-run }
    const [onlyAvailable, setOnlyAvailable] = useState(false);

    const visibleDoctors = doctors
      .filter((doctor) => speciality === "All" || doctor.speciality === speciality)
      .filter((doctor) => !onlyAvailable || doctor.availableToday);

    // in the JSX, above <DoctorList />:
    <button
      type="button"
      className={onlyAvailable ? "chip is-active" : "chip"}
      aria-pressed={onlyAvailable}
      onClick={() => setOnlyAvailable(!onlyAvailable)}
    >
      Available today only
    </button>
    ```

    **5.** Inside the `if (isConfirmed)` block, after the notice:

    ```{ .jsx .no-run }
    <button type="button" className="btn btn-outline" onClick={() => setIsConfirmed(false)}>
      Change time
    </button>
    ```

    `selectedSlot` is untouched, so the same slot is still highlighted.

    **6.** No: it's calculated from the `slots` and `bookedSlots` props.

    ```{ .jsx .no-run }
    const freeCount = slots.length - bookedSlots.length;
    // in the JSX:
    <p className="doctor-meta">{freeCount} of {slots.length} slots free</p>
    ```

    **7.**

    ```{ .jsx .no-run }
    const sortOptions = ["Recommended", "Fee: low to high", "Experience: high to low"];
    const [sortBy, setSortBy] = useState("Recommended");

    const sortedDoctors =
      sortBy === "Fee: low to high"
        ? visibleDoctors.toSorted((a, b) => a.fee - b.fee)
        : sortBy === "Experience: high to low"
          ? visibleDoctors.toSorted((a, b) => b.experience - a.experience)
          : visibleDoctors;

    <SpecialityFilter specialities={sortOptions} selected={sortBy} onSelect={setSortBy} />
    <DoctorList doctors={sortedDoctors} />
    ```

    The component isn't really about specialities any more. A better name is `ChipGroup`, with props `options`, `selected` and `onSelect`.

!!! note "Mini Assignment"
    In your `my-clinic` project, add three pieces of state: a "like" toggle on each service card, a category filter above the list (state in `App`, a stateless filter component that receives `selected` and `onSelect`), and a "Show details" button that expands a description inside the card. Write down, for each one, why the state lives where it does.

## Interview Questions

!!! interview "1. What is state in React?"
    Data that a component remembers between renders and that can change over time, usually because of user actions. When state changes through its setter, React renders the component again so the UI matches the new value.

!!! interview "2. What is the difference between props and state?"
    Props are passed in by the parent and are read-only for the child. State is created and owned by the component itself and changed with its setter. Both trigger a re-render when they change. One component's state is often passed to its children as props.

!!! interview "3. Why can't you update state by assigning to the variable?"
    Assignment changes a local variable React knows nothing about, so no re-render happens, and the value is lost the next time the function runs. The setter stores the new value inside React and schedules a re-render.

!!! interview "4. Is `setState` synchronous? What does this log: `setCount(count + 1); console.log(count);`?"
    It logs the **old** value. The state variable is a snapshot for the current render; the setter schedules a new render with the new value. React also batches several updates from one event into a single re-render.

!!! interview "5. When do you use the updater function form, `setCount(c => c + 1)`?"
    When the new state depends on the previous state, especially with several updates in one event or in asynchronous code. React passes the latest pending value to the function, so updates aren't lost.

!!! interview "6. What are the rules of hooks?"
    Call hooks only at the top level of a component or custom hook, never inside conditions, loops or nested functions; and call them only from React components or custom hooks. React relies on hooks being called in the same order on every render.

!!! interview "Scenario: a child component has a button, and clicking it must change a value owned by the parent. How do you do it?"
    Keep the state in the parent and pass two props down: the current value, and a function that updates it (for example `selected` and `onSelect`). The child calls the function in its click handler. Data flows down as props; events flow up through function calls.

## Summary

| Task | Code |
|------|------|
| Handle a click | `<button onClick={handleClick}>` or `onClick={() => doSomething(value)}` |
| Create state | `const [isSaved, setIsSaved] = useState(false);` |
| Change state | `setIsSaved(true)`; never assign to the variable |
| Toggle a boolean | `setIsSaved(!isSaved)` |
| Update from the old value | `setCount((current) => current + 1)` |
| The cycle | Event → setter → React re-renders → page updates |
| Where state lives | The closest component containing everyone who needs it |
| Child changes parent's state | Parent passes a function: `onSelect={setSpeciality}` |
| What is state | Only what changes **and** can't be calculated |
| Rules of hooks | Top level only; components only |

Stuck? Download the [finished project for this lesson](../../assets/frontend/react/ksr-care-lesson-05.zip).

**Next lesson:** [Forms & Validation](06-forms-validation.md), where the patient fills in their details to book the slot they picked.
