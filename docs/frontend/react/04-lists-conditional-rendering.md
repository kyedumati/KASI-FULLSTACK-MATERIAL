---
lesson: true
category: React
short: Lists
description: Rendering lists and conditions in React - keeping data in its own module, turning an array into components with map, why every list item needs a stable key and why the array index is a poor one, passing a whole object as a prop, showing or hiding JSX with &&, the ternary operator and early returns, filtering before rendering, values calculated from data, and an empty state for the KSR Care doctor list.
---

# Lists & Conditional Rendering

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Keep data in its own module and render it with **`map`**
    - Give every list item a correct **`key`**, and explain why React needs it
    - Pass a whole **object** as a prop
    - Show or hide JSX with **`&&`**, a **ternary** and an **early return**
    - **Filter** a list before rendering it, and show an **empty state** when nothing matches

**Prerequisites:** [Props](03-props.md), and `map` and `filter` from [Arrays & Array Methods](../javascript/04-arrays.md).

!!! tip "Joining here?"
    Download the [project as lesson 3 left it](../../assets/frontend/react/ksr-care-lesson-03.zip), unzip it, and run `npm install` and then `npm run dev` inside the `ksr-care` folder.

## The Problem: Cards Typed by Hand

`App.jsx` has one `<DoctorCard ... />` block per doctor, each with six props typed by hand:

```{ .jsx .no-run title="src/App.jsx" }
<DoctorCard name="Dr. Asha Rao" speciality="Cardiologist" ... />
<DoctorCard name="Dr. Imran Khan" speciality="Dermatologist" ... />
<DoctorCard name="Dr. Meera Nair" speciality="Paediatrician" ... />
```

Three problems:

1. A new doctor means editing JSX. With 50 doctors, `App.jsx` is 400 lines of nearly identical tags.
2. The hero says `doctorCount={3}` and the section says `note="3 doctors"`. Add a doctor and you must remember to change both numbers.
3. In a real app, the doctors come from an API. You can't type JSX for data you haven't received yet.

The fix: keep the doctors as **data** (an array of objects), and let React produce one card per item.

## Step 1: Move the Data into Its Own File

Create a `data` folder and this file. Each doctor is an object; the array is the default export. (In a later lesson, this array will come from an API instead.)

```js title="src/data/doctors.js"
const doctors = [
  {
    id: 1,
    name: "Dr. Asha Rao",
    speciality: "Cardiologist",
    qualification: "MBBS, MD",
    experience: 14,
    fee: 600,
    rating: 4.8,
    availableToday: true,
    slots: ["09:30", "10:00", "10:30", "11:00", "17:00", "17:30"],
    bookedSlots: ["10:00", "17:00"],
  },
  {
    id: 2,
    name: "Dr. Imran Khan",
    speciality: "Dermatologist",
    qualification: "MBBS, DDVL",
    experience: 9,
    fee: 500,
    rating: 4.6,
    availableToday: true,
    slots: ["10:00", "10:30", "11:00", "11:30", "18:00", "18:30"],
    bookedSlots: ["10:30"],
  },
  {
    id: 3,
    name: "Dr. Meera Nair",
    speciality: "Paediatrician",
    qualification: "MBBS, DCH",
    experience: 21,
    fee: 450,
    rating: 4.9,
    availableToday: false,
    slots: ["09:00", "09:30", "10:00", "16:00", "16:30", "17:00"],
    bookedSlots: [],
  },
  {
    id: 4,
    name: "Dr. Vikram Reddy",
    speciality: "Orthopaedic",
    qualification: "MBBS, MS",
    experience: 17,
    fee: 700,
    rating: 4.7,
    availableToday: true,
    slots: ["11:00", "11:30", "12:00", "12:30", "19:00", "19:30"],
    bookedSlots: ["11:00", "11:30", "12:00"],
  },
  {
    id: 5,
    name: "Dr. Sneha Kulkarni",
    speciality: "Cardiologist",
    qualification: "MBBS, DM",
    experience: 6,
    fee: 800,
    rating: null,
    availableToday: false,
    slots: ["09:30", "10:00", "10:30", "15:00", "15:30", "16:00"],
    bookedSlots: [],
  },
  {
    id: 6,
    name: "Dr. Arjun Menon",
    speciality: "General Physician",
    qualification: "MBBS",
    experience: 4,
    fee: 300,
    rating: 4.3,
    availableToday: true,
    slots: ["08:30", "09:00", "09:30", "10:00", "18:00", "18:30"],
    bookedSlots: ["09:00"],
  },
  {
    id: 7,
    name: "Dr. Fatima Sheikh",
    speciality: "Dermatologist",
    qualification: "MBBS, MD",
    experience: 12,
    fee: 650,
    rating: 4.5,
    availableToday: false,
    slots: ["10:00", "10:30", "11:00", "17:00", "17:30", "18:00"],
    bookedSlots: [],
  },
  {
    id: 8,
    name: "Dr. Rohan Gupta",
    speciality: "General Physician",
    qualification: "MBBS, MD",
    experience: 11,
    fee: 400,
    rating: 4.4,
    availableToday: true,
    slots: ["09:00", "09:30", "10:00", "10:30", "16:00", "16:30"],
    bookedSlots: ["09:30", "16:00"],
  },
];

export default doctors;
```

Three details to notice now, because the lesson uses them:

- Every doctor has a unique **`id`**.
- Dr. Sneha Kulkarni's `rating` is **`null`**: she's new and has no ratings yet.
- `slots` and `bookedSlots` are for the next lesson. Ignore them today.

## Rendering a List with `map`

### Example 1: An array of strings

Lesson 2 said that when you put an **array** in braces, React shows each item one after another. So if you can turn an array of data into an array of JSX, you have a list. `map` does exactly that: it returns a new array with each item transformed.

```{ .jsx .no-run }
const specialities = ["Cardiologist", "Dermatologist", "Paediatrician"];

<ul>
  {specialities.map((speciality) => (
    <li key={speciality}>{speciality}</li>
  ))}
</ul>
```

Read it step by step:

| Part | Meaning |
|------|---------|
| `{ ... }` | Switch to JavaScript |
| `specialities.map(...)` | Go through the array and build a new one |
| `(speciality) => ( <li>...</li> )` | For each item, return one `<li>` |
| `key={speciality}` | A unique label for each item (explained below) |

The arrow function uses **round brackets** `( )` after `=>`, which return the JSX directly. If you use curly braces `{ }`, you must write `return` yourself. Forgetting it is a very common reason for a list that shows nothing.

!!! example "Real-life analogy: token slips at reception"
    Reception has a register of today's patients (the array). For each line in the register, the printer produces one token slip (the JSX). Nobody writes slips by hand; the register decides how many slips there are. Add a line to the register, and one more slip is printed.

### Example 2: One card per doctor

The same pattern with components. First, a decision: `DoctorCard` currently takes six separate props. Passing them one by one from an object would look like this:

```{ .jsx .no-run }
<DoctorCard name={doctor.name} speciality={doctor.speciality} fee={doctor.fee} ... />
```

It's simpler to pass the **whole object as one prop** and let the card pick what it needs:

```{ .jsx .no-run }
<DoctorCard doctor={doctor} />
```

Update `DoctorCard.jsx` to receive `doctor` and destructure it on the first line. Only the two highlighted lines change; the JSX stays the same for now:

```{ .jsx .no-run title="src/components/DoctorCard.jsx" hl_lines="1 2" }
function DoctorCard({ doctor }) {
  const { name, speciality, qualification, experience, fee, rating, availableToday } = doctor;

  return (
    <article className="doctor-card">
      {/* same JSX as before */}
```

Now create a component whose only job is to render the list:

```{ .jsx .no-run title="src/components/DoctorList.jsx" }
import DoctorCard from "./DoctorCard.jsx";

function DoctorList({ doctors }) {
  return (
    <div className="doctor-grid">
      {doctors.map((doctor) => (
        <DoctorCard key={doctor.id} doctor={doctor} />
      ))}
    </div>
  );
}

export default DoctorList;
```

`DoctorList` doesn't import the data. It receives `doctors` as a prop and renders whatever it's given. That keeps it reusable: the same component can show all doctors, cardiologists only, or search results.

And `App.jsx` shrinks:

```{ .jsx .no-run title="src/App.jsx" }
import Header from "./components/Header.jsx";
import Hero from "./components/Hero.jsx";
import Section from "./components/Section.jsx";
import DoctorList from "./components/DoctorList.jsx";
import Footer from "./components/Footer.jsx";
import doctors from "./data/doctors.js";

function App() {
  return (
    <>
      <Header />
      <main className="container">
        <Hero city="Hyderabad" doctorCount={doctors.length} />
        <Section title="Our doctors" note={`${doctors.length} doctors`}>
          <DoctorList doctors={doctors} />
        </Section>
      </main>
      <Footer />
    </>
  );
}

export default App;
```

Save. Eight cards appear, from one `<DoctorCard />` line. The two numbers are no longer typed by hand either: `doctors.length` is **calculated from the data**, so they can never disagree with the list.

## Keys

Remove `key={doctor.id}` from `DoctorList.jsx` and save. The page still works, but the Console shows:

```{ .text .output }
Each child in a list should have a unique "key" prop.

Check the render method of `DoctorList`. See https://react.dev/link/warning-keys for more information.
```

Put the key back. Here's why React asks for it.

A **key** is a label that tells React which item is which. When the list changes (a doctor is removed, the list is sorted or filtered), React compares the old list with the new one. With keys, React can see "the card with key 3 is still here, it just moved". Without keys, React can only compare by position, and gets it wrong when items move.

!!! example "Real-life analogy: patient ID, not queue position"
    A hospital identifies patients by their **patient ID**, not by where they stand in the queue. If the patient at position 2 leaves, everyone behind moves up one place. A nurse who gives medicine "to the patient at position 3" now gives it to the wrong person. The ID stays with the patient wherever they stand.

### The rules for keys

| Rule | Why |
|------|-----|
| Unique **among siblings** in the same list | Two items with the same key confuse React |
| **Stable**: the same item has the same key on every render | So React recognises it next time |
| Comes from **your data** (`doctor.id`) | Database records already have an id |
| Goes on the **outermost element inside `map`** | Here that's `<DoctorCard>`, not the `<article>` inside it |

### What not to use as a key

```{ .jsx .no-run }
{doctors.map((doctor, index) => (
  <DoctorCard key={index} doctor={doctor} />        // ✗ position, not identity
))}

<DoctorCard key={Math.random()} doctor={doctor} />  // ✗ a new key on every render
```

- **The array index** is the queue position. It works only if the list never changes order, never gets filtered and never loses items. In lesson 5, each card will remember whether it's "saved"; with index keys, filtering the list would make the wrong card look saved.
- **A random value** changes on every render, so React throws every card away and rebuilds it each time.

`key` is an instruction for React, not a prop. The component can't read `key` from its props. If the card needs the id, it reads `doctor.id`.

## Conditional Rendering

Not every card should show the same things. A doctor who isn't available today shouldn't have an "Available today" badge, and a new doctor has no rating to show. Showing different JSX depending on the data is called **conditional rendering**. There are three tools. Pick by the shape of the decision.

| Decision | Tool |
|----------|------|
| Show something, **or nothing** | `&&` |
| Show **this or that** | Ternary `? :` |
| The **whole component** shows something different | `if` with an early `return` |

### Tool 1: `&&` for "show it or show nothing"

```{ .jsx .no-run }
{availableToday && <Badge tone="success">Available today</Badge>}
```

Read it as: *if `availableToday` is true, show the badge*. When the left side is `false`, the whole expression is `false`, and React shows nothing for `false`.

!!! warning "The `0` trap"
    `&&` returns the left side when it's falsy, and React **does** show the number `0`.

    ```{ .jsx .no-run }
    {doctors.length && <p>Doctors found</p>}       // ✗ shows "0" when the list is empty
    {doctors.length > 0 && <p>Doctors found</p>}   // ✓ a real true / false
    ```

    Make the left side a real boolean: a comparison such as `> 0`, or a boolean variable.

### Tool 2: The ternary for "this or that"

```{ .jsx .no-run }
<p className="doctor-meta">{rating ? `★ ${rating} rating` : "New on KSR Care"}</p>
```

Read it as: *if there's a rating, show it; otherwise show "New on KSR Care"*. Dr. Sneha Kulkarni's `rating` is `null`, which is falsy, so her card takes the second branch.

A ternary also works for attributes, as in lesson 3: `tone={availableToday ? "success" : "muted"}`.

### Tool 3: An early return for "something else entirely"

When the condition changes the **whole output**, use a normal `if` before the main `return`. This is ordinary JavaScript; no braces needed, because you're outside the JSX.

```{ .jsx .no-run }
function DoctorList({ doctors }) {
  if (doctors.length === 0) {
    return <p>No doctors found.</p>;
  }

  return ( /* the grid of cards */ );
}
```

A component can also `return null;` to render nothing at all.

### Apply all three

**The card** gets a rating line (ternary) and a badge only when available (`&&`):

```jsx title="src/components/DoctorCard.jsx"
import Avatar from "./Avatar.jsx";
import Badge from "./Badge.jsx";
import { formatRupees } from "../utils/format.js";

function DoctorCard({ doctor }) {
  const { name, speciality, qualification, experience, fee, rating, availableToday } = doctor;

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
        <button type="button" className="btn btn-primary">
          Book appointment
        </button>
      </div>
    </article>
  );
}

export default DoctorCard;
```

**An empty-state component**, a friendly message for when there's nothing to show:

```jsx title="src/components/EmptyState.jsx"
function EmptyState({ title, children }) {
  return (
    <div className="empty-state">
      <h3>{title}</h3>
      <p>{children}</p>
    </div>
  );
}

export default EmptyState;
```

**The list** returns the empty state early when it receives no doctors:

```jsx title="src/components/DoctorList.jsx"
import DoctorCard from "./DoctorCard.jsx";
import EmptyState from "./EmptyState.jsx";

function DoctorList({ doctors }) {
  if (doctors.length === 0) {
    return <EmptyState title="No doctors found">Try another speciality.</EmptyState>;
  }

  return (
    <div className="doctor-grid">
      {doctors.map((doctor) => (
        <DoctorCard key={doctor.id} doctor={doctor} />
      ))}
    </div>
  );
}

export default DoctorList;
```

![Eight doctor cards rendered from the data, with badges only for doctors available today](../../assets/frontend/react/04-list.png){ .ksr-shot data-page="/" data-full="true" data-width="1100" }

Compare the cards with the data: five doctors have the green badge, three don't, and Dr. Sneha Kulkarni shows "New on KSR Care" instead of a rating.

## Filtering Before Rendering

Patients want to see only cardiologists, or only dermatologists. To show part of a list, **`filter` first, then `map`**.

Add a `speciality` constant and a filtered list to `App.jsx`:

```jsx title="src/App.jsx" hl_lines="9 11 12 19 20"
import Header from "./components/Header.jsx";
import Hero from "./components/Hero.jsx";
import Section from "./components/Section.jsx";
import DoctorList from "./components/DoctorList.jsx";
import Footer from "./components/Footer.jsx";
import doctors from "./data/doctors.js";

function App() {
  const speciality = "All";

  const visibleDoctors =
    speciality === "All" ? doctors : doctors.filter((doctor) => doctor.speciality === speciality);

  return (
    <>
      <Header />
      <main className="container">
        <Hero city="Hyderabad" doctorCount={doctors.length} />
        <Section title="Our doctors" note={`${visibleDoctors.length} of ${doctors.length} doctors`}>
          <DoctorList doctors={visibleDoctors} />
        </Section>
      </main>
      <Footer />
    </>
  );
}

export default App;
```

With `"All"`, nothing changes: 8 of 8 doctors. Now change the constant **in the code** and save:

```{ .jsx .no-run }
const speciality = "Cardiologist";
```

![Only the two cardiologists are shown, and the note says 2 of 8 doctors](../../assets/frontend/react/04-filtered.png){ .ksr-shot data-page="/" data-width="1100" data-height="520" }

Two cards, and the note says "2 of 8 doctors". Nobody updated that text. `visibleDoctors.length` is calculated from the list each time the component renders.

Try a speciality nobody has:

```{ .jsx .no-run }
const speciality = "Dentist";
```

![The empty state: No doctors found, try another speciality](../../assets/frontend/react/04-empty.png){ .ksr-shot data-page="/" data-width="1100" data-height="440" }

The filtered array is empty, so `DoctorList` takes its early return and shows the empty state.

Set it back to `"All"` before continuing.

!!! tip "Calculate, don't store"
    `visibleDoctors` and the two counts are **derived values**: calculated from other data, on every render. They are never typed by hand and never stored separately, so they can't go out of date. Keep this habit; it prevents a whole family of bugs.

!!! warning "Changing a constant in the code is not a feature"
    A patient can't open VS Code to pick a speciality. The page needs buttons that change `speciality` while the app is running, and it must re-draw the list when that happens. A plain variable can't do that. **State** can, and it's the next lesson.

## How It Works Behind the Scenes

`map` runs every time the component renders, producing a fresh array of card descriptions. That sounds wasteful, but those descriptions are small JavaScript objects, and creating them is cheap.

React then compares the new descriptions with the previous ones, matching items **by key**, and changes only the DOM elements that differ. When you switched to `"Cardiologist"`, React kept the cards with keys 1 and 5 and removed the other six. It didn't rebuild the page.

This compare-and-update step is called **reconciliation**. It's the reason keys must be stable and unique: they are how React matches old items to new ones.

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| No `key` in a list | Console warning: `Each child in a list should have a unique "key" prop` | `key={doctor.id}` |
| `key` on the wrong element (inside the component) | The warning stays | Put it on the element returned inside `map` |
| `key={index}` on a list that gets filtered or sorted | The wrong item keeps its state (lesson 5) | Use an id from the data |
| `map` with `{ }` and no `return` | An empty list, no error | Use `( )`, or write `return` |
| `forEach` instead of `map` | Nothing renders | `forEach` returns `undefined`; use `map` |
| `{list.length && <p>...</p>}` | A stray `0` on the page | `{list.length > 0 && ...}` |
| `if` inside JSX braces | Syntax error | Ternary or `&&` inside; `if` only outside the JSX |
| `doctors.sort(...)` before rendering | Changes the original array; odd bugs | `doctors.toSorted(...)` or `[...doctors].sort(...)` |
| Reading `props.key` in the component | `undefined` | Pass the id as its own prop, or read `doctor.id` |

## Practice Exercises

**Easy**

1. Add a ninth doctor to `doctors.js` (give it `id: 9`). Which numbers on the page change without you touching the JSX?
2. In `DoctorCard`, show a `<Badge tone="brand">Senior</Badge>` next to the fee row for doctors with 15 or more years of experience.
3. Change the `speciality` constant to `"Dermatologist"` and then `"General Physician"`. Note the count each time.

**Medium**

4. Show doctors who are **available today** only. Add a constant `onlyAvailable = true` in `App.jsx` and filter with it. Make sure the note still shows the right count.
5. Sort `visibleDoctors` by fee, lowest first, **without changing** the original array.
6. Above the list, show a line such as "Specialities: Cardiologist · Dermatologist · Paediatrician · Orthopaedic · General Physician", built from the data with no duplicates.

**Challenge**

7. Create a `SpecialityGroup` layout: for each speciality, show a `Section` with the speciality as its title, the number of doctors as its note, and a `DoctorList` of those doctors. Each `Section` needs a key.

??? success "Solutions (click to expand)"

    **1.** The hero ("9 doctors, 54 appointment slots every day") and the note ("9 of 9 doctors"), plus a ninth card.

    **2.**

    ```{ .jsx .no-run }
    {experience >= 15 && <Badge tone="brand">Senior</Badge>}
    ```

    **4.**

    ```{ .jsx .no-run }
    const onlyAvailable = true;

    const visibleDoctors = doctors
      .filter((doctor) => speciality === "All" || doctor.speciality === speciality)
      .filter((doctor) => !onlyAvailable || doctor.availableToday);
    ```

    **5.**

    ```{ .jsx .no-run }
    const sortedDoctors = visibleDoctors.toSorted((a, b) => a.fee - b.fee);
    // then: <DoctorList doctors={sortedDoctors} />
    ```

    **6.**

    ```{ .jsx .no-run }
    const specialities = [...new Set(doctors.map((doctor) => doctor.speciality))];

    <p className="doctor-meta">Specialities: {specialities.join(" · ")}</p>
    ```

    **7.**

    ```{ .jsx .no-run }
    {specialities.map((speciality) => {
      const group = doctors.filter((doctor) => doctor.speciality === speciality);
      return (
        <Section key={speciality} title={speciality} note={`${group.length} doctors`}>
          <DoctorList doctors={group} />
        </Section>
      );
    })}
    ```

    This arrow function uses `{ }` because it has two statements, so it needs an explicit `return`.

!!! note "Mini Assignment"
    In your `my-clinic` project, move the services into `src/data/services.js` as an array of at least six objects with ids. Render them with `map` and correct keys, show a badge only on popular services, show "Price on request" when a service has no price, filter by a `category` constant, and show an empty state when no service matches.

## Interview Questions

!!! interview "1. How do you render a list in React?"
    Call `map` on the array inside JSX braces and return one element or component per item, each with a unique `key`. React renders the resulting array of elements in order.

!!! interview "2. What is the `key` prop and why is it needed?"
    A unique, stable identifier for each item in a list. During reconciliation React uses keys to match items in the previous render with items in the new one, so it can keep, move, add or remove exactly the right elements and keep each component's state with the right item.

!!! interview "3. Why is using the array index as a key a problem?"
    The index describes position, not identity. If items are inserted, removed, sorted or filtered, the same index now points to a different item, so React reuses the wrong component and its state. An index is acceptable only for a static list that never changes.

!!! interview "4. What are the ways to render conditionally?"
    `condition && <X />` to show something or nothing, a ternary `condition ? <A /> : <B />` to choose between two, and an `if` with an early `return` (or a variable assigned before the `return`) when the whole output differs. Returning `null` renders nothing.

!!! interview "5. What does `{count && <p>Items</p>}` render when `count` is `0`?"
    It renders `0`. `&&` returns its left operand when that operand is falsy, and React renders numbers, including zero. Use `count > 0 &&` to get a boolean.

!!! interview "Scenario: after sorting a list, the checkboxes users ticked appear on the wrong rows. What is the likely cause?"
    The rows use the array index as their key. After sorting, each index belongs to a different row, so React keeps each checkbox's state at the same position instead of moving it with its row. Use a stable id from the data as the key.

## Summary

| Task | Code |
|------|------|
| Render a list | `{doctors.map((doctor) => <DoctorCard key={doctor.id} doctor={doctor} />)}` |
| Key | Unique among siblings, stable, from the data; not the index |
| Pass an object | `<DoctorCard doctor={doctor} />` then `const { name, fee } = doctor;` |
| Show or nothing | `{availableToday && <Badge>Available today</Badge>}` |
| This or that | `{rating ? "★ " + rating : "New"}` |
| Different output | `if (doctors.length === 0) { return <EmptyState /> ; }` |
| Part of a list | `doctors.filter(...)` first, then `map` |
| Counts and totals | Calculate from the data (`visibleDoctors.length`); don't type them |

Stuck? Download the [finished project for this lesson](../../assets/frontend/react/ksr-care-lesson-04.zip).

**Next lesson:** [State & Events](05-state-events.md), where the speciality filter becomes buttons the patient can click.
