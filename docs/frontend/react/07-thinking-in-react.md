---
lesson: true
category: React
short: Sharing State
description: Thinking in React - deciding where state should live, lifting state up to the closest common parent, arrays in state and how to add, remove and update items without mutating, derived values instead of duplicate state, passing data down and events up through several levels, prop drilling, and moving KSR Care's saved doctors, search and appointments into App.
---

# Thinking in React

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Decide **where a piece of state should live**
    - **Lift state up** so that several components share it
    - Keep an **array in state** and add, remove and update items **without mutating** it
    - Tell **state** from **derived values**, and keep state as small as possible
    - Follow data **down** and events **up** through several levels, and recognise **prop drilling**

**Prerequisites:** [Forms & Validation](06-forms-validation.md)

!!! tip "Joining here?"
    Download the [project as lesson 6 left it](../../assets/frontend/react/ksr-care-lesson-06.zip), unzip it, and run `npm install` and then `npm run dev` inside the `ksr-care` folder.

## The Problem: State in the Wrong Place

KSR Care has three bugs, and they have the same cause.

| Bug | Try it |
|-----|--------|
| Saved doctors are forgotten | Save Dr. Asha Rao, click **Dermatologist**, then **All**. She's no longer saved |
| The header can't count | The header should show how many doctors are saved. It has no way to find out |
| Bookings vanish | Book 10:30 with Dr. Rao. Close and reopen her card: 10:30 is free again, and there's no list of your appointments |

In each case the state lives **inside one small component** (`isSaved` in a card, `isBooked` in a form), and other parts of the app need it too. A component's state is private: siblings and parents can't read it. And when the component leaves the screen, its state is destroyed.

The fix is the same each time: move the state **up** to a component that contains everyone who needs it. This lesson gives you a method for deciding where.

## Thinking in React: Five Steps

When you build any screen, work through these five steps. We'll apply them to the features below.

| Step | Question |
|------|----------|
| 1. Break the UI into components | What are the pieces, and which contains which? |
| 2. Build a static version | Can I render it from props alone, with no state? |
| 3. Find the minimal state | What changes over time and **can't be calculated**? |
| 4. Decide where the state lives | Which components need each piece? What is their closest common parent? |
| 5. Add the reverse data flow | How do children tell that parent about user actions? |

You did steps 1 and 2 in lessons 2 to 4. This lesson is about steps 3, 4 and 5.

Here is the component tree as it stands. Keep it in view; "closest common parent" is a question about this picture.

```mermaid
flowchart TD
  App --> Header
  App --> Hero
  App --> Section
  Section --> SpecialityFilter
  Section --> DoctorList
  DoctorList --> DoctorCard
  DoctorCard --> SlotPicker
  SlotPicker --> BookingForm
  App --> Footer
```

## Step 3: Find the Minimal State

List every value the new features involve, and test each with three questions. If any answer is "yes", it is **not** state.

1. Does it come from a parent as a prop?
2. Does it stay the same for the whole life of the app?
3. Can it be **calculated** from other state or props?

| Value | State? | Why |
|-------|--------|-----|
| Which doctors are saved | **Yes** | Changes on click; can't be calculated |
| How many doctors are saved | No | `savedIds.length` |
| Whether one card is saved | No | `savedIds.includes(doctor.id)` |
| The search text | **Yes** | Changes as the user types |
| The list of appointments | **Yes** | Grows and shrinks; can't be calculated |
| The number of appointments | No | `appointments.length` |
| Which slots are taken for a doctor | No | The doctor's `bookedSlots` plus that doctor's appointments |
| The doctors to show | No | `doctors` filtered by speciality and search |

Eight values, three pieces of state. Everything else is derived.

!!! example "Real-life analogy: one appointment register"
    A clinic keeps **one** appointment register at reception. The doctor's list for today, the count on the notice board and the "slot taken" marks in the booking screen are all **read from** that register. Nobody keeps a second copy. If each doctor kept a private diary, the diaries would soon disagree with reception. One register, many views: that's minimal state with derived values.

## Step 4: Decide Where the State Lives

For each piece of state, find every component that **reads** it, then find their **closest common parent**.

| State | Who needs it | Closest common parent |
|-------|--------------|-----------------------|
| `savedIds` | `Header` (the count), every `DoctorCard` (the button) | `App` |
| `query` | The search box, the doctor list | `App` |
| `appointments` | `Header` (the count), the appointment list, every `SlotPicker` (taken slots) | `App` |

All three go to `App`. Moving state from a child to a common parent is called **lifting state up**.

This also fixes the "forgotten" bug. `App` never leaves the screen, so its state is never destroyed. A card can be filtered out and come back; when it returns, it asks `App` whether it's saved.

## Arrays in State

`savedIds` and `appointments` are arrays. The rule from lesson 6 applies to arrays too: **never change the array in state; replace it with a new one**.

Methods such as `push` change the existing array. React then sees the same array as before and doesn't re-render.

| Task | ✗ Mutates (don't use on state) | ✓ Returns a new array |
|------|-------------------------------|------------------------|
| Add an item | `push`, `unshift` | `[...items, newItem]` |
| Remove an item | `splice`, `pop` | `items.filter((item) => item.id !== id)` |
| Change one item | `items[i].x = ...` | `items.map((item) => item.id === id ? { ...item, x: 1 } : item)` |
| Sort | `sort`, `reverse` | `items.toSorted(...)`, `items.toReversed()` |

Three patterns cover nearly everything: **spread to add, `filter` to remove, `map` to change**.

```{ .jsx .no-run }
const [savedIds, setSavedIds] = useState([1, 3]);

savedIds.push(5);                                    // ✗ mutation
setSavedIds([...savedIds, 5]);                       // ✓ add      -> [1, 3, 5]
setSavedIds(savedIds.filter((id) => id !== 3));      // ✓ remove   -> [1]
```

## Feature 1: Saved Doctors That Stay Saved

### State and handler in App

Store the **ids** of saved doctors, not copies of the doctor objects. An id is enough to find the doctor, and it can't go out of date.

```{ .jsx .no-run title="src/App.jsx" }
const [savedIds, setSavedIds] = useState([]);

function handleToggleSave(doctorId) {
  if (savedIds.includes(doctorId)) {
    setSavedIds(savedIds.filter((id) => id !== doctorId));    // remove
  } else {
    setSavedIds([...savedIds, doctorId]);                     // add
  }
}
```

### Step 5: Data down, events up

The Save button is three levels below `App`. The data must travel down to it, and the click must travel back up.

```mermaid
flowchart TD
  App["App<br/>state: savedIds<br/>handleToggleSave"]
  App -- "savedIds, onToggleSave" --> DL["DoctorList"]
  DL -- "isSaved, onToggleSave" --> DC["DoctorCard"]
  DC -. "click: onToggleSave(doctor.id)" .-> App
  App -- "savedCount" --> H["Header"]
```

**`DoctorCard`** loses its own `isSaved` state. It receives `isSaved` and `onToggleSave` as props instead:

```{ .jsx .no-run title="src/components/DoctorCard.jsx" }
function DoctorCard({ doctor, isSaved, onToggleSave }) {
  const { id, name, speciality, qualification, experience, fee, rating, availableToday } = doctor;
  const [isBooking, setIsBooking] = useState(false);
  // ...
        <button
          type="button"
          className={isSaved ? "btn btn-outline is-active" : "btn btn-outline"}
          aria-pressed={isSaved}
          onClick={() => onToggleSave(id)}
        >
          {isSaved ? "♥ Saved" : "♡ Save"}
        </button>
```

The JSX is almost unchanged. Only the **source** of `isSaved` changed (a prop instead of state), and the click now reports the doctor's id upwards instead of flipping a local boolean.

`isBooking` stays in the card. Whether a card's slot picker is open matters to that card only. **Not all state should be lifted**: lift it only when someone else needs it.

**`DoctorList`** sits in the middle. It works out `isSaved` for each card and passes the function through:

```{ .jsx .no-run title="src/components/DoctorList.jsx" }
<DoctorCard
  key={doctor.id}
  doctor={doctor}
  isSaved={savedIds.includes(doctor.id)}
  onToggleSave={onToggleSave}
/>
```

**`Header`** receives a number and shows it when it's above zero:

```jsx title="src/components/Header.jsx"
function Header({ savedCount, appointmentCount }) {
  return (
    <header className="site-header">
      <div className="container header-inner">
        <a className="brand" href="/">
          KSR <span>Care</span>
        </a>
        <nav className="site-nav" aria-label="Main">
          <a href="/">Find doctors</a>
          <a href="/">
            Saved
            {savedCount > 0 && <span className="nav-count">{savedCount}</span>}
          </a>
          <a href="/">
            My appointments
            {appointmentCount > 0 && <span className="nav-count">{appointmentCount}</span>}
          </a>
        </nav>
      </div>
    </header>
  );
}

export default Header;
```

`App` passes `savedCount={savedIds.length}`. Note `savedCount > 0 &&`, not `savedCount &&`: the `0` trap from lesson 4.

Save two doctors, click **Dermatologist**, then **All**:

![Two doctors still saved after filtering, and the header shows Saved 2](../../assets/frontend/react/07-saved.png){ .ksr-shot data-page="/" data-width="1100" data-height="760" data-actions="click:.doctor-card:nth-child(1) .btn-outline | click:.doctor-card:nth-child(2) .btn-outline | click:text=Dermatologist | click:.chip >> text=All" }

Both bugs are gone with one change: the cards remember, and the header counts. The header and the cards can never disagree, because both read the same array.

## Feature 2: Search

Search follows the same recipe, so it's quick.

A controlled input (lesson 6) whose value lives in `App`:

```jsx title="src/components/SearchBar.jsx"
function SearchBar({ value, onChange }) {
  return (
    <div className="search-bar">
      <label htmlFor="doctor-search">Search by doctor name</label>
      <input
        id="doctor-search"
        type="search"
        placeholder="e.g. Asha"
        value={value}
        onChange={(event) => onChange(event.target.value)}
      />
    </div>
  );
}

export default SearchBar;
```

`SearchBar` calls `onChange` with the **text**, not the event. The parent doesn't need to know there's an `<input>` inside.

In `App`, add the state and chain a second `filter`:

```{ .jsx .no-run title="src/App.jsx" }
const [query, setQuery] = useState("");

const visibleDoctors = doctors
  .filter((doctor) => speciality === "All" || doctor.speciality === speciality)
  .filter((doctor) => doctor.name.toLowerCase().includes(query.trim().toLowerCase()));
```

Type "sh":

![Typing sh in the search box leaves the two doctors whose names contain those letters](../../assets/frontend/react/07-search.png){ .ksr-shot data-page="/" data-width="1100" data-height="700" data-actions="type:#doctor-search=sh" }

Two doctors match: Dr. A**sh**a Rao and Dr. Fatima **Sh**eikh. The two filters combine: choose **Dermatologist** as well, and only Dr. Fatima Sheikh remains.

Two independent pieces of state (`query`, `speciality`), one derived list. You never write code for "what happens to the search when the speciality changes". Each render recalculates the list from both.

## Feature 3: Appointments

This is the biggest change, and it uses everything in the lesson.

### What an appointment looks like

```{ .js .no-run }
{
  id: "0b0f4e2c-...",          // unique, for the key and for cancelling
  doctorId: 1,
  doctorName: "Dr. Asha Rao",
  slot: "10:30",
  patientName: "Asha Reddy",
  phone: "9876500001",
  age: 34,
  visitType: "first",
  reason: "",
}
```

### State and handlers in App

```{ .jsx .no-run title="src/App.jsx" }
const [appointments, setAppointments] = useState([]);

function handleBook(doctor, slot, patient) {
  const appointment = {
    id: crypto.randomUUID(),
    doctorId: doctor.id,
    doctorName: doctor.name,
    slot,
    ...patient,
  };
  setAppointments([...appointments, appointment]);            // add
}

function handleCancel(appointmentId) {
  setAppointments(appointments.filter((appointment) => appointment.id !== appointmentId));   // remove
}
```

`crypto.randomUUID()` is built into browsers and returns a unique id. In the next lesson, the server will create the id instead.

### The event travels up four levels

The form is deep in the tree. Each level adds the piece of information **it** knows, then calls the function it was given:

```mermaid
flowchart BT
  BF["BookingForm<br/>knows: the patient details"] -- "onBook(patient)" --> SP["SlotPicker<br/>knows: the selected slot"]
  SP -- "onBook(slot, patient)" --> DC["DoctorCard<br/>knows: the doctor"]
  DC -- "onBook(doctor, slot, patient)" --> DL["DoctorList<br/>passes it through"]
  DL -- "onBook(doctor, slot, patient)" --> App["App<br/>adds it to appointments"]
```

**`BookingForm`** takes an `onBook` prop and calls it with clean patient data after validation passes:

```{ .jsx .no-run title="src/components/BookingForm.jsx" hl_lines="1 12 13 14 15 16 17 18" }
function BookingForm({ doctorName, slot, onBook, onCancel }) {
  // ...
  function handleSubmit(event) {
    event.preventDefault();
    setWasSubmitted(true);

    const problems = validateBooking(values);
    if (Object.keys(problems).length > 0) {
      return;
    }

    onBook({
      patientName: values.fullName.trim(),
      phone: values.phone,
      age: Number(values.age),
      visitType: values.visitType,
      reason: values.reason.trim(),
    });
    setIsBooked(true);
  }
```

The form converts as it hands over: the name is trimmed and the age becomes a number. The `consent` flag isn't passed; it was only needed to allow the submit.

**`SlotPicker`** adds the slot, and uses a `takenSlots` prop to disable buttons:

```jsx title="src/components/SlotPicker.jsx" hl_lines="4 13 29"
import { useState } from "react";
import BookingForm from "./BookingForm.jsx";

function SlotPicker({ doctorName, slots, takenSlots, onBook }) {
  const [selectedSlot, setSelectedSlot] = useState(null);
  const [isFormOpen, setIsFormOpen] = useState(false);

  if (isFormOpen) {
    return (
      <BookingForm
        doctorName={doctorName}
        slot={selectedSlot}
        onBook={(patient) => onBook(selectedSlot, patient)}
        onCancel={() => setIsFormOpen(false)}
      />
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
            disabled={takenSlots.includes(slot)}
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
        onClick={() => setIsFormOpen(true)}
      >
        {selectedSlot ? `Continue with ${selectedSlot}` : "Select a time"}
      </button>
    </div>
  );
}

export default SlotPicker;
```

**`DoctorCard`** adds the doctor. Here is the whole card after both features:

```jsx title="src/components/DoctorCard.jsx"
import { useState } from "react";
import Avatar from "./Avatar.jsx";
import Badge from "./Badge.jsx";
import SlotPicker from "./SlotPicker.jsx";
import { formatRupees } from "../utils/format.js";

function DoctorCard({ doctor, isSaved, takenSlots, onToggleSave, onBook }) {
  const { id, name, speciality, qualification, experience, fee, rating, availableToday } = doctor;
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
          onClick={() => onToggleSave(id)}
        >
          {isSaved ? "♥ Saved" : "♡ Save"}
        </button>
      </div>
      {isBooking && (
        <SlotPicker
          doctorName={name}
          slots={doctor.slots}
          takenSlots={takenSlots}
          onBook={(slot, patient) => onBook(doctor, slot, patient)}
        />
      )}
    </article>
  );
}

export default DoctorCard;
```

**`DoctorList`** works out each doctor's taken slots. This is the derived value from step 3: the slots that were booked before, plus the slots in this session's appointments for this doctor.

```jsx title="src/components/DoctorList.jsx"
import DoctorCard from "./DoctorCard.jsx";
import EmptyState from "./EmptyState.jsx";

function DoctorList({ doctors, savedIds, appointments, onToggleSave, onBook }) {
  if (doctors.length === 0) {
    return <EmptyState title="No doctors found">Try another name or speciality.</EmptyState>;
  }

  return (
    <div className="doctor-grid">
      {doctors.map((doctor) => {
        const appointmentSlots = appointments
          .filter((appointment) => appointment.doctorId === doctor.id)
          .map((appointment) => appointment.slot);

        return (
          <DoctorCard
            key={doctor.id}
            doctor={doctor}
            isSaved={savedIds.includes(doctor.id)}
            takenSlots={[...doctor.bookedSlots, ...appointmentSlots]}
            onToggleSave={onToggleSave}
            onBook={onBook}
          />
        );
      })}
    </div>
  );
}

export default DoctorList;
```

The arrow function inside `map` now has a statement before the JSX, so it uses `{ }` and an explicit `return`.

### The appointment list

A new component shows the bookings, each with a Cancel button:

```jsx title="src/components/AppointmentList.jsx"
import EmptyState from "./EmptyState.jsx";

function AppointmentList({ appointments, onCancel }) {
  if (appointments.length === 0) {
    return <EmptyState title="No appointments yet">Pick a doctor below and book a time slot.</EmptyState>;
  }

  return (
    <ul className="appointment-list">
      {appointments.map((appointment) => (
        <li key={appointment.id} className="appointment-item">
          <div>
            <h3>{appointment.doctorName}</h3>
            <p className="doctor-meta">
              <span className="appointment-time">{appointment.slot}</span> · {appointment.patientName} ·{" "}
              {appointment.visitType === "first" ? "First visit" : "Follow-up"}
            </p>
          </div>
          <button type="button" className="btn btn-danger" onClick={() => onCancel(appointment.id)}>
            Cancel
          </button>
        </li>
      ))}
    </ul>
  );
}

export default AppointmentList;
```

`{" "}` adds a space where JSX would otherwise remove it at a line break.

### The finished App

```jsx title="src/App.jsx"
import { useState } from "react";
import Header from "./components/Header.jsx";
import Hero from "./components/Hero.jsx";
import Section from "./components/Section.jsx";
import SearchBar from "./components/SearchBar.jsx";
import SpecialityFilter from "./components/SpecialityFilter.jsx";
import DoctorList from "./components/DoctorList.jsx";
import AppointmentList from "./components/AppointmentList.jsx";
import Footer from "./components/Footer.jsx";
import doctors from "./data/doctors.js";

const specialities = ["All", ...new Set(doctors.map((doctor) => doctor.speciality))];

function App() {
  const [query, setQuery] = useState("");
  const [speciality, setSpeciality] = useState("All");
  const [savedIds, setSavedIds] = useState([]);
  const [appointments, setAppointments] = useState([]);

  const visibleDoctors = doctors
    .filter((doctor) => speciality === "All" || doctor.speciality === speciality)
    .filter((doctor) => doctor.name.toLowerCase().includes(query.trim().toLowerCase()));

  function handleToggleSave(doctorId) {
    if (savedIds.includes(doctorId)) {
      setSavedIds(savedIds.filter((id) => id !== doctorId));
    } else {
      setSavedIds([...savedIds, doctorId]);
    }
  }

  function handleBook(doctor, slot, patient) {
    const appointment = {
      id: crypto.randomUUID(),
      doctorId: doctor.id,
      doctorName: doctor.name,
      slot,
      ...patient,
    };
    setAppointments([...appointments, appointment]);
  }

  function handleCancel(appointmentId) {
    setAppointments(appointments.filter((appointment) => appointment.id !== appointmentId));
  }

  return (
    <>
      <Header savedCount={savedIds.length} appointmentCount={appointments.length} />
      <main className="container">
        <Hero city="Hyderabad" doctorCount={doctors.length} />
        <Section title="My appointments" note={`${appointments.length} booked`}>
          <AppointmentList appointments={appointments} onCancel={handleCancel} />
        </Section>
        <Section title="Our doctors" note={`${visibleDoctors.length} of ${doctors.length} doctors`}>
          <SearchBar value={query} onChange={setQuery} />
          <SpecialityFilter
            specialities={specialities}
            selected={speciality}
            onSelect={setSpeciality}
          />
          <DoctorList
            doctors={visibleDoctors}
            savedIds={savedIds}
            appointments={appointments}
            onToggleSave={handleToggleSave}
            onBook={handleBook}
          />
        </Section>
      </main>
      <Footer />
    </>
  );
}

export default App;
```

`App` now reads like a summary of the application: four pieces of state, one derived list, three handlers, and a layout.

Book 10:30 with Dr. Asha Rao:

![The My appointments section lists Dr. Asha Rao at 10:30 with a Cancel button, and the header shows My appointments 1](../../assets/frontend/react/07-appointment.png){ .ksr-shot data-page="/" data-width="1100" data-height="620" }

One call to `setAppointments` changed three places: the list, its "1 booked" note and the header badge. Close and reopen Dr. Rao's card:

![Dr. Asha Rao's slot picker with 10:00, 10:30 and 17:00 struck through](../../assets/frontend/react/07-slot-taken.png){ .ksr-shot data-page="/" data-width="1100" data-clip=".doctor-card:nth-child(1)" }

10:30 is now struck through with the two slots that were already booked. Press **Cancel** in the appointment list and 10:30 becomes free again. Nobody wrote code to "free the slot": `takenSlots` is recalculated from `appointments` on every render.

## Prop Drilling

Look at `DoctorList`. It receives `onBook` and `onToggleSave`, and does nothing with them except hand them to `DoctorCard`. `DoctorCard` hands `onBook` to `SlotPicker`, which hands it to `BookingForm`.

Passing props through components that don't use them is called **prop drilling**.

| | |
|---|---|
| **Good** | The data flow is explicit. You can follow any value by reading the props |
| **Bad** | Adding one value means editing every component on the path |

Two or three levels of drilling are normal and fine. When the same data is needed by many components at many depths (the logged-in user, for example), React has a tool for it called **Context**, which a later lesson covers. Don't reach for it early: plain props are easier to follow.

## How It Works Behind the Scenes

When `setAppointments` runs, React re-renders `App` and, by default, **every component below it**: the header, all eight cards, everything. That sounds expensive, but rendering only means calling functions and comparing the results. React then touches the real DOM only where the output differs: one new `<li>`, two changed numbers, one disabled button.

This is why lifting state up is safe in ordinary apps. If a screen ever becomes slow, React has tools to skip unnecessary renders (`memo`, `useMemo`), covered in a later lesson. Measure before you optimise.

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| `savedIds.push(id)` then `setSavedIds(savedIds)` | The screen doesn't update | `setSavedIds([...savedIds, id])` |
| Keeping the same state in two components | The two copies disagree | One owner; pass it down as props |
| Copying a prop into state: `useState(props.isSaved)` | The child ignores later changes from the parent | Use the prop directly |
| Storing a count or a filtered list in state | It goes out of date | Calculate it during render |
| Storing whole objects when ids are enough | Stale copies of the data | Store ids; look the object up |
| Lifting every piece of state to `App` | `App` becomes huge; everything re-renders | Lift only what's shared |
| `onClick={onToggleSave(id)}` | Runs during render: `Too many re-renders` | `onClick={() => onToggleSave(id)}` |
| Forgetting to pass a prop through a middle component | `onBook is not a function` | Check each level on the path |
| `appointments.sort(...)` in render | Mutates state; unpredictable order | `appointments.toSorted(...)` |

## Practice Exercises

**Easy**

1. Show the total consultation fees of all booked appointments in the "My appointments" note, for example "2 booked · ₹1,100". Is this state? (You'll need to add `fee` to the appointment object in `handleBook`.)
2. Add a "Clear search" button next to the search box that empties the query. Where does its handler come from?
3. Disable the "Book appointment" button on a card when every slot of that doctor is taken.

**Medium**

4. Add a "Saved only" chip. It needs one boolean state in `App` and one more `filter`.
5. Add a "Cancel all" button above the appointment list, shown only when there are two or more appointments.
6. Let the patient change an appointment's visit type from the list with a small `<select>`. Use the `map` pattern to update one item in the array.

**Challenge**

7. Prevent double booking: the same phone number can't have two appointments in the same slot, even with different doctors. Where should this rule live so that the form can show the message? (Hint: `handleBook` could return an error message, or `App` could pass the form what it needs to check.)

??? success "Solutions (click to expand)"

    **1.** Not state: it's calculated. Add `fee: doctor.fee` in `handleBook`, then:

    ```{ .jsx .no-run }
    const totalFees = appointments.reduce((sum, appointment) => sum + appointment.fee, 0);
    // note={`${appointments.length} booked · ${formatRupees(totalFees)}`}
    ```

    **2.** `SearchBar` already receives `onChange`, which is `setQuery`:

    ```{ .jsx .no-run }
    {value !== "" && (
      <button type="button" className="btn btn-outline" onClick={() => onChange("")}>
        Clear search
      </button>
    )}
    ```

    **3.** In `DoctorCard`:

    ```{ .jsx .no-run }
    const isFull = doctor.slots.every((slot) => takenSlots.includes(slot));
    // <button ... disabled={isFull}>{isFull ? "Fully booked" : isBooking ? "Close" : "Book appointment"}</button>
    ```

    **4.**

    ```{ .jsx .no-run }
    const [savedOnly, setSavedOnly] = useState(false);

    const visibleDoctors = doctors
      .filter((doctor) => speciality === "All" || doctor.speciality === speciality)
      .filter((doctor) => doctor.name.toLowerCase().includes(query.trim().toLowerCase()))
      .filter((doctor) => !savedOnly || savedIds.includes(doctor.id));
    ```

    **5.**

    ```{ .jsx .no-run }
    {appointments.length >= 2 && (
      <button type="button" className="btn btn-danger" onClick={() => setAppointments([])}>
        Cancel all
      </button>
    )}
    ```

    **6.**

    ```{ .jsx .no-run }
    function handleChangeVisitType(appointmentId, visitType) {
      setAppointments(
        appointments.map((appointment) =>
          appointment.id === appointmentId ? { ...appointment, visitType } : appointment
        )
      );
    }
    ```

    **7.** One approach: `handleBook` checks and returns a message, and the form shows it.

    ```{ .jsx .no-run }
    function handleBook(doctor, slot, patient) {
      const clash = appointments.some(
        (appointment) => appointment.phone === patient.phone && appointment.slot === slot
      );
      if (clash) {
        return "This mobile number already has an appointment at that time.";
      }
      setAppointments([...appointments, { id: crypto.randomUUID(), doctorId: doctor.id, doctorName: doctor.name, slot, ...patient }]);
      return null;
    }
    ```

    Each level passes the return value back (`return onBook(...)`), and `BookingForm` stores a non-null result in a `submitError` state instead of setting `isBooked`.

!!! note "Mini Assignment"
    In your `my-clinic` project, add a "My enquiries" list. Lift the enquiries array into `App`, show the count in the header, list them with a delete button, and add a search box that filters the services. Before coding, write the table from step 3 (value, state or not, why) and the table from step 4 (state, who needs it, common parent).

## Interview Questions

!!! interview "1. What does \"lifting state up\" mean?"
    Moving a piece of state from a child component to the closest common ancestor of all the components that need it. The ancestor owns the state, passes the value down as props, and passes down functions that children call to request changes.

!!! interview "2. How do you decide where a piece of state should live?"
    Find every component that renders something based on it, find their closest common parent, and put the state there (or higher). If only one component uses it, keep it in that component.

!!! interview "3. How do you add, remove and update an item in an array held in state?"
    Without mutating: add with spread (`[...items, item]`), remove with `filter`, update with `map` returning a new object for the matching item. `push`, `splice` and direct assignment mutate the existing array, which React won't detect.

!!! interview "4. What is derived state, and why avoid storing it?"
    A value that can be computed from existing state or props, such as a count or a filtered list. Storing it creates two sources of truth that must be kept in sync by hand. Compute it during render instead.

!!! interview "5. What is prop drilling?"
    Passing props through intermediate components that don't use them, only to reach a deeply nested component. A few levels are fine. For widely shared data, Context or a state library avoids threading the same prop through every level.

!!! interview "6. How does a child component communicate with its parent?"
    The parent passes a callback function as a prop, and the child calls it with any data the parent needs. Data flows down through props; events flow up through callbacks.

!!! interview "Scenario: two sibling components must show the same value, and one of them can change it. Where does the state go?"
    In their closest common parent. The parent passes the value to both siblings and passes a setter (or handler) to the sibling that changes it. Keeping a copy in each sibling would let them drift apart.

## Summary

| Idea | Remember |
|------|----------|
| Five steps | Components → static version → minimal state → where it lives → events up |
| Is it state? | Not if it's a prop, never changes, or can be calculated |
| Where it lives | The closest common parent of everyone who needs it |
| Lifting state up | Move it to that parent; pass value and handler down |
| Add to an array | `setItems([...items, item])` |
| Remove from an array | `setItems(items.filter((item) => item.id !== id))` |
| Update one item | `setItems(items.map((item) => item.id === id ? { ...item, x } : item))` |
| Store ids, not copies | `savedIds`, then `savedIds.includes(doctor.id)` |
| Prop drilling | Normal for a few levels; Context for widely shared data |

Stuck? Download the [finished project for this lesson](../../assets/frontend/react/ksr-care-lesson-07.zip).

**Next lesson:** [Effects & Data Fetching](08-effects-data-fetching.md), where the doctors and appointments come from an API instead of a file.
