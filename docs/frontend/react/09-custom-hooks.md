---
lesson: true
category: React
short: Custom Hooks
description: Custom hooks in React - extracting stateful logic into reusable functions whose names start with use, the rules they follow, why each call gets its own state, lazy initial state, and four hooks for KSR Care - useDocumentTitle, useLocalStorage for saved doctors that survive a reload, useDebounce so search sends one request instead of one per letter, and useDoctors for data fetching.
---

# Custom Hooks

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Explain what a **custom hook** is and when to write one
    - **Extract** state and effects from a component into a hook
    - Explain why two components using the same hook **don't share state**
    - Write `useLocalStorage`, `useDebounce` and a **data-fetching** hook
    - Choose what a hook should **return**: a value, an array or an object

**Prerequisites:** [Effects & Data Fetching](08-effects-data-fetching.md)

!!! tip "Joining here?"
    Download the [project as lesson 8 left it](../../assets/frontend/react/ksr-care-lesson-08.zip), unzip it, and run `npm install`. Then start **two** terminals in the `ksr-care` folder: `npm run api` in one and `npm run dev` in the other.

## The Problem: App Knows Too Much

Open `App.jsx`. It has grown to about 140 lines, and most of them aren't about what the screen looks like:

- Four `useState` lines and a 20-line effect exist only to **load doctors**.
- If a second screen needs doctors (and it will, in the next lesson), all of that must be copied.
- Typing "asha" sends **four** requests, one per letter.
- Saved doctors are lost on **reload**.

You already know how to reuse **markup**: make a component. You know how to reuse **plain logic**: make a function, as you did with `formatRupees` and `validateBooking`. What's missing is a way to reuse logic that **uses hooks**: state plus effects. A plain function can't call `useState`. A **custom hook** can.

## What Is a Custom Hook?

A custom hook is a JavaScript function that:

1. has a name starting with **`use`**, and
2. **calls other hooks** (`useState`, `useEffect`, or other custom hooks).

That's the whole definition. There's no special API. You're moving code you already wrote into a function.

| | Component | Custom hook | Plain function |
|---|-----------|-------------|----------------|
| Name | `DoctorCard` | `useDoctors` | `formatRupees` |
| Can call hooks | Yes | Yes | **No** |
| Returns | JSX | Any value (or nothing) | Any value |
| Reuses | Markup | Stateful logic | Calculations |

!!! example "Real-life analogy: the clinic's standard procedures"
    A clinic has a written procedure for "register a new patient": collect the ID, create the file, issue the card. Every receptionist follows the same procedure, and **each registration has its own file**. The procedure is shared; the paperwork isn't. A custom hook is the procedure. Each component that calls it gets its own state.

The rules of hooks from lesson 5 apply unchanged: call hooks at the top level, and only from components or other hooks. The `use` prefix is how React's linter knows to check a function against those rules, so it isn't optional.

Create a folder `src/hooks`. Each hook gets its own file, named after the hook.

## Hook 1: `useDocumentTitle`

Start with the smallest extraction. `App` has this effect:

```{ .jsx .no-run title="src/App.jsx (before)" }
useEffect(() => {
  document.title = appointments.length > 0 ? `(${appointments.length}) KSR Care` : "KSR Care";
}, [appointments.length]);
```

Two things are mixed: **how** to set a tab title (an effect), and **what** this app's title should be. Move the "how" into a hook that takes the title as a parameter:

```js title="src/hooks/useDocumentTitle.js"
import { useEffect } from "react";

function useDocumentTitle(title) {
  useEffect(() => {
    document.title = title;
  }, [title]);
}

export default useDocumentTitle;
```

`App` now says only **what** it wants:

```{ .jsx .no-run title="src/App.jsx (after)" }
useDocumentTitle(appointments.length > 0 ? `(${appointments.length}) KSR Care` : "KSR Care");
```

Notice:

- The file is `.js`, not `.jsx`: there's no JSX in it.
- The hook returns nothing. A hook can return anything or nothing.
- The dependency is the parameter `title`. Parameters of a hook are like props of a component: they can change between renders, so effects that use them must list them.

Any component can now set the tab title in one line.

## Hook 2: `useLocalStorage`

Saved doctors should survive a reload. In the JavaScript module you used `localStorage` for the cart: `setItem` with `JSON.stringify` to save, `getItem` with `JSON.parse` to read.

What we want is **`useState` that also remembers**: same usage, but the value is read from storage at the start and written back on every change.

```js title="src/hooks/useLocalStorage.js"
import { useEffect, useState } from "react";

// Works like useState, but the value is also saved in localStorage under `key`.
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const stored = localStorage.getItem(key);
      return stored === null ? initialValue : JSON.parse(stored);
    } catch {
      return initialValue; // corrupted data: start fresh
    }
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

export default useLocalStorage;
```

Two parts, both things you know, plus one new detail.

**The effect** writes to storage whenever the value changes. Storage is outside React, so it's a side effect.

**The initial value** is read from storage. The new detail is that `useState` receives a **function**:

```{ .jsx .no-run }
useState(readFromStorage());        // ✗ reads storage on EVERY render, and ignores the result after the first
useState(() => readFromStorage());  // ✓ React calls the function ONCE, for the first render
```

This is called **lazy initial state**. Use it whenever the initial value takes work to produce: reading storage, parsing, a heavy calculation.

The `try` / `catch` protects against corrupted data in storage, which would otherwise crash the app on `JSON.parse`. You handled the same problem for the KSR Store cart.

The hook **returns the same pair as `useState`**, so switching is a one-line change in `App`:

```{ .jsx .no-run title="src/App.jsx" }
// before
const [savedIds, setSavedIds] = useState([]);

// after
const [savedIds, setSavedIds] = useLocalStorage("ksr-care-saved", []);
```

`handleToggleSave` doesn't change at all. Save two doctors, then open **Application → Local Storage** in the developer tools:

```{ .text .output }
ksr-care-saved    [1,3]
```

Reload the page. The header still says **Saved 2**, and both cards still show "♥ Saved".

!!! warning "What not to keep in localStorage"
    `localStorage` is for preferences and convenience data: saved items, a theme, a draft. Don't store passwords or personal medical details there; any script on the page can read it. And it belongs to **one browser**: saved doctors won't follow the patient to their phone. Data that matters lives on the server.

## Hook 3: `useDebounce`

Typing "asha" sends four requests:

```{ .text .output }
GET /api/doctors?q=a
GET /api/doctors?q=as
GET /api/doctors?q=ash
GET /api/doctors?q=asha
```

Three of them are wasted: the user never wanted results for "a". **Debouncing** means waiting until the user **pauses** before acting.

!!! example "Real-life analogy: the lift door"
    A lift doesn't close its doors the instant one person steps in. It waits a few seconds. If another person arrives, the wait starts again. The doors close only when nobody has arrived for a while. Debouncing treats keystrokes like people entering the lift.

The hook takes a value that changes quickly, and returns a copy that changes only after things have been quiet for `delay` milliseconds:

```js title="src/hooks/useDebounce.js"
import { useEffect, useState } from "react";

// Returns `value`, but only after it has stopped changing for `delay` milliseconds.
function useDebounce(value, delay = 400) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timerId = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timerId);
  }, [value, delay]);

  return debouncedValue;
}

export default useDebounce;
```

This is the cleanup function from lesson 8 doing real work. Follow "as" being typed quickly:

| Moment | What happens |
|--------|--------------|
| User types "a" | The effect starts a 400 ms timer to set the debounced value to "a" |
| 100 ms later, user types "s" | `value` changed, so React runs the **cleanup**: the "a" timer is cancelled. The effect starts a new 400 ms timer for "as" |
| 400 ms of silence | The timer fires: `debouncedValue` becomes "as" |

Only the last timer survives.

In `App`, keep `query` for the input (it must update on every keystroke, or typing would feel broken), and give the **debounced** copy to the fetch:

```{ .jsx .no-run title="src/App.jsx" }
const [query, setQuery] = useState("");
const debouncedQuery = useDebounce(query, 400);
// SearchBar uses query; the doctors request uses debouncedQuery
```

Type "asha" again and watch the API terminal:

```{ .text .output }
GET /api/doctors?q=asha
```

One request instead of four.

!!! tip "A hook built from hooks"
    `useDebounce` contains a `useState` and a `useEffect`. Hooks compose: the next hook will be used together with this one, and neither knows about the other.

## Hook 4: `useDoctors`

Now the big one. Everything in `App` that exists to load doctors moves into one hook: the three pieces of state, the effect with its cleanup, and the retry.

```js title="src/hooks/useDoctors.js"
import { useEffect, useState } from "react";
import { getDoctors } from "../api/client.js";

function useDoctors({ query, speciality }) {
  const [doctors, setDoctors] = useState([]);
  const [status, setStatus] = useState("loading"); // "loading" | "ready" | "error"
  const [errorMessage, setErrorMessage] = useState("");
  const [reloadCount, setReloadCount] = useState(0);

  useEffect(() => {
    let ignore = false;

    async function loadDoctors() {
      setStatus("loading");
      try {
        const data = await getDoctors({ query, speciality });
        if (!ignore) {
          setDoctors(data);
          setStatus("ready");
        }
      } catch (error) {
        if (!ignore) {
          setErrorMessage(error.message);
          setStatus("error");
        }
      }
    }

    loadDoctors();
    return () => {
      ignore = true;
    };
  }, [query, speciality, reloadCount]);

  function reload() {
    setReloadCount((count) => count + 1);
  }

  return { doctors, status, errorMessage, reload };
}

export default useDoctors;
```

The effect is **exactly** the code from lesson 8. Three things changed around it:

- **Inputs are parameters.** `query` and `speciality` arrive as an object, the way props arrive in a component.
- **Outputs are returned.** The hook returns an object with what the screen needs: the data, the status, the error message, and a `reload` function.
- **Details are hidden.** `reloadCount` was an implementation detail that leaked into `App`. Now `App` just calls `reload()`.

Using it takes one statement:

```{ .jsx .no-run title="src/App.jsx" }
const { doctors, status, errorMessage, reload } = useDoctors({
  query: debouncedQuery,
  speciality,
});
```

Read that line aloud: *give me the doctors for this search and this speciality*. The component no longer knows whether there's an effect, a flag or a counter behind it. If you later swap the hand-written effect for a data library, only this one file changes.

### What should a hook return?

| Return | When | Example |
|--------|------|---------|
| Nothing | The hook only performs an effect | `useDocumentTitle(title)` |
| One value | There's one result | `const debounced = useDebounce(value)` |
| An **array** | A value and its setter, like `useState`; the caller names them | `const [savedIds, setSavedIds] = useLocalStorage(...)` |
| An **object** | Several named results; the caller takes what it needs | `const { doctors, status } = useDoctors(...)` |

## The Finished App

```jsx title="src/App.jsx"
import { useEffect, useState } from "react";
import Header from "./components/Header.jsx";
import Hero from "./components/Hero.jsx";
import Section from "./components/Section.jsx";
import SearchBar from "./components/SearchBar.jsx";
import SpecialityFilter from "./components/SpecialityFilter.jsx";
import DoctorList from "./components/DoctorList.jsx";
import AppointmentList from "./components/AppointmentList.jsx";
import Loading from "./components/Loading.jsx";
import ErrorState from "./components/ErrorState.jsx";
import Footer from "./components/Footer.jsx";
import useDebounce from "./hooks/useDebounce.js";
import useDoctors from "./hooks/useDoctors.js";
import useDocumentTitle from "./hooks/useDocumentTitle.js";
import useLocalStorage from "./hooks/useLocalStorage.js";
import {
  cancelAppointment,
  createAppointment,
  getAppointments,
  getSummary,
} from "./api/client.js";

function App() {
  const [query, setQuery] = useState("");
  const [speciality, setSpeciality] = useState("All");
  const [savedIds, setSavedIds] = useLocalStorage("ksr-care-saved", []);
  const [summary, setSummary] = useState({ doctorCount: 0, specialities: [] });
  const [appointments, setAppointments] = useState([]);

  const debouncedQuery = useDebounce(query, 400);
  const { doctors, status, errorMessage, reload } = useDoctors({
    query: debouncedQuery,
    speciality,
  });

  useDocumentTitle(appointments.length > 0 ? `(${appointments.length}) KSR Care` : "KSR Care");

  // Load the summary and the appointments once, when the app starts
  useEffect(() => {
    let ignore = false;

    async function loadStartupData() {
      try {
        const [summaryData, appointmentData] = await Promise.all([getSummary(), getAppointments()]);
        if (!ignore) {
          setSummary(summaryData);
          setAppointments(appointmentData);
        }
      } catch {
        // useDoctors fails for the same reason and shows the error message
      }
    }

    loadStartupData();
    return () => {
      ignore = true;
    };
  }, []);

  function handleToggleSave(doctorId) {
    if (savedIds.includes(doctorId)) {
      setSavedIds(savedIds.filter((id) => id !== doctorId));
    } else {
      setSavedIds([...savedIds, doctorId]);
    }
  }

  async function handleBook(doctor, slot, patient) {
    const created = await createAppointment({ doctorId: doctor.id, slot, ...patient });
    setAppointments((current) => [...current, created]);
  }

  async function handleCancel(appointmentId) {
    await cancelAppointment(appointmentId);
    setAppointments((current) => current.filter((appointment) => appointment.id !== appointmentId));
  }

  return (
    <>
      <Header savedCount={savedIds.length} appointmentCount={appointments.length} />
      <main className="container">
        <Hero city="Hyderabad" doctorCount={summary.doctorCount} />
        <Section title="My appointments" note={`${appointments.length} booked`}>
          <AppointmentList appointments={appointments} onCancel={handleCancel} />
        </Section>
        <Section title="Our doctors" note={status === "ready" ? `${doctors.length} found` : ""}>
          <SearchBar value={query} onChange={setQuery} />
          <SpecialityFilter
            specialities={["All", ...summary.specialities]}
            selected={speciality}
            onSelect={setSpeciality}
          />
          {status === "loading" && <Loading>Loading doctors...</Loading>}
          {status === "error" && (
            <ErrorState message={errorMessage} onRetry={reload} />
          )}
          {status === "ready" && (
            <DoctorList
              doctors={doctors}
              savedIds={savedIds}
              appointments={appointments}
              onToggleSave={handleToggleSave}
              onBook={handleBook}
            />
          )}
        </Section>
      </main>
      <Footer />
    </>
  );
}

export default App;
```

Compare it with lesson 8. The JSX is unchanged apart from `onRetry={reload}`. The top of the component went from nine state variables and three effects to a handful of lines that each say **what** is needed.

One effect is left in `App`: the start-up load of the summary and the appointments. It's used in one place, so it can stay. Extracting it is one of the exercises.

Your project now has four kinds of files:

```text
src/
├── api/          ← talking to the server (plain functions)
├── components/   ← what things look like (JSX)
├── hooks/        ← stateful logic (functions that call hooks)
└── utils/        ← calculations (plain functions)
```

## Each Call Has Its Own State

A custom hook shares **logic**, not **state**. This is the point people most often get wrong.

```{ .jsx .no-run }
function HomePage() {
  const { doctors } = useDoctors({ query: "", speciality: "Cardiologist" });
}

function SavedPage() {
  const { doctors } = useDoctors({ query: "", speciality: "All" });
}
```

These two components each get **their own** `doctors`, their own `status` and their own request. Calling a hook is like copying its code into the component: every `useState` inside belongs to the component that called it.

If two components must see the **same** data, a hook alone doesn't do it. The state has to live in a common parent (lesson 7) or in Context (a later lesson).

`useLocalStorage` may look like an exception, because two components using the same key read the same stored value at the start. But after that, each has its own state, and one changing won't update the other until the page reloads.

## When to Write a Custom Hook

| Write a hook when | Don't write one when |
|-------------------|----------------------|
| The same state + effect logic is needed in two or more components | The code has no hooks in it: write a plain function |
| A component's logic hides what it renders | It's three lines used once |
| You're wrapping an outside system: storage, timers, an API, the window size | It only wraps a single `useState` and adds nothing |

A good hook has a name that says what it gives you (`useDoctors`, `useDebounce`), not how it works (`useEffectWithFlag`).

!!! realworld "In Real Projects"
    - You'll use far more hooks than you write. Routers, form libraries and data libraries are all consumed through hooks: `useParams`, `useForm`, `useQuery`.
    - A hand-written `useDoctors` is how you learn; production apps usually let **TanStack Query** do this, with caching, retries and background refresh. Its `useQuery` returns an object much like yours: `data`, `status`, `error`, `refetch`.
    - Small libraries collect common hooks (`useDebounce`, `useLocalStorage`, `useMediaQuery`). Read their source; most are as short as the ones in this lesson.

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| A hook name without `use` (`getDoctors` that calls `useState`) | The linter can't check the rules of hooks; confusing errors | Prefix with `use` |
| A `use` name on a function with no hooks | Misleading; lint complaints when called conditionally | Make it a plain function |
| Calling a hook inside `if`, a loop or a handler | `Rendered more hooks than during the previous render` | Call hooks at the top level |
| Expecting two components to share a hook's state | Each shows different data | Lift the state up, or use Context |
| `useState(JSON.parse(localStorage.getItem(key)))` | Storage is read and parsed on every render | `useState(() => ...)` |
| No `try` / `catch` around `JSON.parse` | The app crashes on corrupted storage | Fall back to the initial value |
| Debouncing the input's own value | Typing lags or loses letters | Bind the input to `query`; debounce a **copy** |
| No cleanup in `useDebounce` | Every keystroke still fires, only later | `return () => clearTimeout(timerId);` |
| Forgetting a hook parameter in the dependency array | The hook ignores changes to it | List every parameter the effect uses |
| Returning JSX from a hook | It's really a component | Make it a component |

## Practice Exercises

**Easy**

1. Use `useDocumentTitle` to add the search text to the title while searching, for example "asha · KSR Care".
2. Change the debounce delay to 1500 ms and type. Then to 0. Which feels right, and why is 300 to 500 ms a common choice?
3. Clear the saved doctors from the developer tools (**Application → Local Storage**, delete the key) and reload. What does the app show, and which line of `useLocalStorage` handles that?

**Medium**

4. Write `useToggle(initial)`: it returns `[value, toggle]`, where `toggle` flips the boolean. Use it for `isBooking` in `DoctorCard`.
5. Persist the selected speciality with `useLocalStorage`, so that the filter is remembered after a reload.
6. Write `useOnlineStatus()`: it returns `true` or `false`, using `navigator.onLine` and the window's `online` and `offline` events (with cleanup). Show a "You're offline" notice at the top of the page.

**Challenge**

7. Extract `useAppointments()` from `App`. It should load the appointments at start-up and return `{ appointments, book, cancel }`, where `book` and `cancel` call the API and update state. `App` should no longer import anything from `api/client.js` for appointments.

??? success "Solutions (click to expand)"

    **1.**

    ```{ .jsx .no-run }
    useDocumentTitle(query.trim() ? `${query.trim()} · KSR Care` : "KSR Care");
    ```

    **2.** 1500 ms feels broken (the list lags behind the typing); 0 sends a request per letter again. 300 to 500 ms is longer than the gap between keystrokes for most people, and short enough to feel immediate after a pause.

    **3.** No doctors are saved. `stored === null ? initialValue : JSON.parse(stored)` returns the initial value `[]` when the key doesn't exist.

    **4.**

    ```{ .js .no-run title="src/hooks/useToggle.js" }
    import { useState } from "react";

    function useToggle(initialValue = false) {
      const [value, setValue] = useState(initialValue);

      function toggle() {
        setValue((current) => !current);
      }

      return [value, toggle];
    }

    export default useToggle;
    ```

    `const [isBooking, toggleBooking] = useToggle();` and `onClick={toggleBooking}`.

    **5.**

    ```{ .jsx .no-run }
    const [speciality, setSpeciality] = useLocalStorage("ksr-care-speciality", "All");
    ```

    **6.**

    ```{ .js .no-run title="src/hooks/useOnlineStatus.js" }
    import { useEffect, useState } from "react";

    function useOnlineStatus() {
      const [isOnline, setIsOnline] = useState(() => navigator.onLine);

      useEffect(() => {
        const goOnline = () => setIsOnline(true);
        const goOffline = () => setIsOnline(false);
        window.addEventListener("online", goOnline);
        window.addEventListener("offline", goOffline);
        return () => {
          window.removeEventListener("online", goOnline);
          window.removeEventListener("offline", goOffline);
        };
      }, []);

      return isOnline;
    }

    export default useOnlineStatus;
    ```

    **7.**

    ```{ .js .no-run title="src/hooks/useAppointments.js" }
    import { useEffect, useState } from "react";
    import { cancelAppointment, createAppointment, getAppointments } from "../api/client.js";

    function useAppointments() {
      const [appointments, setAppointments] = useState([]);

      useEffect(() => {
        let ignore = false;

        getAppointments()
          .then((data) => {
            if (!ignore) {
              setAppointments(data);
            }
          })
          .catch(() => {});

        return () => {
          ignore = true;
        };
      }, []);

      async function book(doctor, slot, patient) {
        const created = await createAppointment({ doctorId: doctor.id, slot, ...patient });
        setAppointments((current) => [...current, created]);
      }

      async function cancel(appointmentId) {
        await cancelAppointment(appointmentId);
        setAppointments((current) => current.filter((item) => item.id !== appointmentId));
      }

      return { appointments, book, cancel };
    }

    export default useAppointments;
    ```

!!! note "Mini Assignment"
    In your `my-clinic` project, create a `hooks` folder with three hooks: `useServices({ query, category })` for the fetching logic, `useDebounce` for the search box, and `useLocalStorage` for something worth remembering (a "recently viewed" list or a theme). `App.jsx` should end up with no `useEffect` for data loading.

## Interview Questions

!!! interview "1. What is a custom hook?"
    A JavaScript function whose name starts with `use` and that calls other hooks. It extracts stateful logic (state, effects, subscriptions) from components so that it can be reused and tested separately.

!!! interview "2. Why must a custom hook's name start with `use`?"
    It's the convention that tells React's lint rules (and readers) that the function contains hook calls, so the rules of hooks must be enforced on it and on its callers.

!!! interview "3. Do two components that use the same custom hook share state?"
    No. Each call to a hook gets its own independent state, exactly as if the hook's code were written inside the component. Hooks share logic, not data. To share data, lift state to a common parent or use Context or a store.

!!! interview "4. What is the difference between a custom hook and a component?"
    A component returns JSX and is rendered by React. A hook returns data or functions (or nothing) and is called by a component or another hook. Both can use hooks; only the component produces UI.

!!! interview "5. What is debouncing, and how would you implement it in React?"
    Delaying an action until input has stopped for a set time, so that rapid events such as keystrokes trigger it once. In React: keep a debounced copy of the value in state, set it from a `setTimeout` inside an effect that depends on the value, and clear the timer in the effect's cleanup.

!!! interview "6. What is lazy initial state?"
    Passing a function to `useState`, as in `useState(() => expensive())`. React calls it only for the first render, instead of evaluating the expression on every render. It's used for costly initial values such as reading `localStorage`.

!!! interview "Scenario: the same 30 lines of fetching code (state, effect, loading, error) appear in five components. What do you do?"
    Extract a custom hook such as `useDoctors(params)` that owns the state and the effect and returns `{ data, status, error, reload }`. Each component calls it in one line. In a production codebase I'd consider a data-fetching library, which provides the same shape plus caching.

## Summary

| Idea | Remember |
|------|----------|
| Custom hook | A function named `use...` that calls other hooks |
| Purpose | Reuse **stateful logic**; let components say *what*, not *how* |
| Rules | The same rules of hooks: top level only, from components or hooks |
| State | Each call gets its own; hooks don't share data |
| Parameters | Like props: list them as effect dependencies |
| Return | Nothing, a value, an array (`[value, setValue]`) or an object |
| Lazy initial state | `useState(() => readFromStorage())` |
| `useLocalStorage` | `useState` + an effect that writes |
| `useDebounce` | A timer in an effect, cleared in the cleanup |
| `useDoctors` | Fetch state + effect, returning `{ doctors, status, errorMessage, reload }` |

Stuck? Download the [finished project for this lesson](../../assets/frontend/react/ksr-care-lesson-09.zip).

**Next lesson:** [React Router](10-react-router.md), where KSR Care becomes several pages, each with its own address.
