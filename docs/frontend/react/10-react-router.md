---
lesson: true
category: React
short: Router
description: React Router - client-side routing in a single-page app, BrowserRouter, Routes and Route, Link and NavLink instead of anchor tags, a shared layout with Outlet, dynamic segments with useParams, navigating in code with useNavigate, a 404 page, keeping search filters in the URL with useSearchParams, and turning KSR Care into a multi-page app with home, doctor, saved and appointments pages.
---

# React Router

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Explain **client-side routing** and why a single-page app needs it
    - Define pages with **`Routes`** and **`Route`**, and move between them with **`Link`** and **`NavLink`**
    - Share a header and footer across pages with a **layout route** and **`Outlet`**
    - Read a **URL parameter** with **`useParams`**, and navigate in code with **`useNavigate`**
    - Keep filters in the **query string** with **`useSearchParams`**, and add a **404** page

**Prerequisites:** [Custom Hooks](09-custom-hooks.md)

!!! tip "Joining here?"
    Download the [project as lesson 9 left it](../../assets/frontend/react/ksr-care-lesson-09.zip), unzip it, and run `npm install`. Then start **two** terminals in the `ksr-care` folder: `npm run api` in one and `npm run dev` in the other.

## The Problem: One Page, One Address

Everything in KSR Care happens at one address, `http://localhost:5173/`. That causes problems any user would notice:

| Problem | Try it |
|---------|--------|
| No link to a doctor | You can't send a friend the address of Dr. Asha Rao's booking screen. There isn't one |
| The Back button leaves the app | Open a slot picker and press Back. You leave KSR Care |
| Reload loses your place | Search for "sh", pick Dermatologist, reload. The filters are gone |
| The header links do nothing | "My appointments" is an `<a href="/">` that reloads the same page |
| One crowded screen | Appointments, search, filters and booking forms are all on the same page |

Users expect a website to have **pages with addresses**. But lesson 1 explained that a React app is a **single-page application**: the server sends one `index.html`. How does one HTML page become many?

## Client-Side Routing

In a traditional website, every link asks the **server** for a new HTML page. The browser throws the old page away and loads the new one.

In a single-page app, a **router** running in the browser does three things instead:

1. It **intercepts** clicks on links, so the browser doesn't request a new page.
2. It **changes the address bar** with the browser's History API, without a reload.
3. It **renders the component** that matches the new address.

```mermaid
flowchart LR
  A["Click: My appointments"] --> B["Router changes the URL<br/>to /appointments<br/>(no request to the server)"]
  B --> C["Router finds the matching route"]
  C --> D["React renders AppointmentsPage"]
```

The page never reloads, so state survives, and moving between pages is instant. To the user it looks and behaves like a normal multi-page site: addresses, Back and Forward, bookmarks.

!!! example "Real-life analogy: the hospital's directory board"
    A hospital is one building (one HTML page). The directory board at the entrance says: Cardiology, room 101; Pharmacy, ground floor. You don't leave the building to visit another department; you read the board and walk to the right room. The router is the directory board: it maps an address (`/appointments`) to a room (`AppointmentsPage`).

React doesn't include a router. The standard choice is **React Router**. Stop the dev server, install it, and start the server again:

```bash
npm install react-router
```

!!! note "`react-router` or `react-router-dom`?"
    Since version 7, everything is imported from **`react-router`**. Older tutorials and projects import from `react-router-dom`; the components and hooks have the same names.

## The Pages We'll Build

| Address | Page | Shows |
|---------|------|-------|
| `/` | `HomePage` | The hero, search, filters and the list of doctors |
| `/doctors/1` | `DoctorPage` | One doctor's details, the slot picker and the booking form |
| `/saved` | `SavedPage` | The doctors the patient saved |
| `/appointments` | `AppointmentsPage` | The patient's appointments |
| anything else | `NotFoundPage` | A friendly "page not found" |

Pages are ordinary components. To keep them apart from reusable components, they go in a new folder, **`src/pages`**.

## Step 1: Turn the Router On

Wrap the app in **`BrowserRouter`**. It watches the address bar and makes the current location available to every component inside it.

```jsx title="src/main.jsx" hl_lines="3 9 11"
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router";
import "./index.css";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>
);
```

Nothing looks different yet. Without this wrapper, every router component and hook in this lesson throws an error.

## Step 2: Routes

A **route** pairs a URL pattern with the element to show for it. Start with the smallest possible example, to see the mechanism:

```{ .jsx .no-run }
import { Route, Routes } from "react-router";

function App() {
  return (
    <Routes>
      <Route path="/" element={<h1>Home</h1>} />
      <Route path="/appointments" element={<h1>My appointments</h1>} />
    </Routes>
  );
}
```

| Part | Meaning |
|------|---------|
| `<Routes>` | Looks at the current URL and renders the **one** route that matches best |
| `<Route path="..." element={...} />` | "For this address, show this element" |

Type `http://localhost:5173/appointments` in the address bar and press ++enter++: the second heading appears. That's all routing is. The rest of the lesson builds real pages on this.

## Step 3: `Link` and `NavLink`

An ordinary `<a href="/appointments">` works, but it makes the browser **load the page from the server again**. The whole app restarts, and every piece of state is lost.

**`Link`** renders an `<a>` too, but the router handles the click:

```{ .jsx .no-run }
import { Link } from "react-router";

<a href="/appointments">My appointments</a>      // ✗ full page reload; state is lost
<Link to="/appointments">My appointments</Link>  // ✓ instant; state survives
```

**`NavLink`** is a `Link` that knows whether it points at the current page. When it does, it adds the class `active`, which the stylesheet highlights. It's made for navigation menus.

Update the header:

```jsx title="src/components/Header.jsx"
import { Link, NavLink } from "react-router";

function Header({ savedCount, appointmentCount }) {
  return (
    <header className="site-header">
      <div className="container header-inner">
        <Link className="brand" to="/">
          KSR <span>Care</span>
        </Link>
        <nav className="site-nav" aria-label="Main">
          <NavLink to="/" end>
            Find doctors
          </NavLink>
          <NavLink to="/saved">
            Saved
            {savedCount > 0 && <span className="nav-count">{savedCount}</span>}
          </NavLink>
          <NavLink to="/appointments">
            My appointments
            {appointmentCount > 0 && <span className="nav-count">{appointmentCount}</span>}
          </NavLink>
        </nav>
      </div>
    </header>
  );
}

export default Header;
```

The **`end`** prop on the first `NavLink` matters. Every address starts with `/`, so without `end`, "Find doctors" would be highlighted on every page. `end` means "active only on exactly this address".

| Use | When |
|-----|------|
| `<Link to="...">` | Any link inside the app |
| `<NavLink to="...">` | Menu links that should show which page is current |
| `<a href="...">` | Links to **other websites** |

## Step 4: A Shared Layout

Every page needs the header and the footer. Repeating them in each page component would work, but there's a better way: a **layout route**.

```jsx title="src/components/Layout.jsx"
import { Outlet } from "react-router";
import Header from "./Header.jsx";
import Footer from "./Footer.jsx";

function Layout({ savedCount, appointmentCount }) {
  return (
    <>
      <Header savedCount={savedCount} appointmentCount={appointmentCount} />
      <main className="container">
        <Outlet />
      </main>
      <Footer />
    </>
  );
}

export default Layout;
```

**`Outlet`** is a placeholder: "the matched page goes here". It's the router's version of `children`.

Routes can be **nested**. A parent `<Route>` with an `element` but no `path` wraps its children in that element:

```{ .jsx .no-run }
<Routes>
  <Route element={<Layout ... />}>
    <Route index element={<HomePage ... />} />
    <Route path="appointments" element={<AppointmentsPage ... />} />
  </Route>
</Routes>
```

- **`index`** marks the child shown at the parent's own address, here `/`.
- Child paths are **relative**: `appointments`, not `/appointments`.

```mermaid
flowchart TD
  L["Layout: Header + Outlet + Footer"]
  L -- "/" --> H["HomePage"]
  L -- "/doctors/:doctorId" --> D["DoctorPage"]
  L -- "/saved" --> S["SavedPage"]
  L -- "/appointments" --> A["AppointmentsPage"]
  L -- "anything else" --> N["NotFoundPage"]
```

When the user moves between pages, the header and footer **stay**. Only what's in the `Outlet` changes.

## Step 5: The First Two Pages

**The appointments page** is a heading around the `AppointmentList` you already have:

```jsx title="src/pages/AppointmentsPage.jsx"
import { Link } from "react-router";
import AppointmentList from "../components/AppointmentList.jsx";

function AppointmentsPage({ appointments, onCancel }) {
  return (
    <>
      <h1 className="page-title">My appointments</h1>
      <AppointmentList appointments={appointments} onCancel={onCancel} />
      <p className="section">
        <Link to="/">Find another doctor</Link>
      </p>
    </>
  );
}

export default AppointmentsPage;
```

In `AppointmentList.jsx`, change the empty-state text to "Find a doctor and book a time slot.", since the doctors are no longer "below".

**The home page** is the doctors section moved out of `App`. For now it keeps `query` and `speciality` in state, exactly as `App` did; step 9 will improve on that.

```{ .jsx .no-run title="src/pages/HomePage.jsx (first version)" }
function HomePage({ summary, savedIds, onToggleSave }) {
  const [query, setQuery] = useState("");
  const [speciality, setSpeciality] = useState("All");

  const debouncedQuery = useDebounce(query, 400);
  const { doctors, status, errorMessage, reload } = useDoctors({
    query: debouncedQuery,
    speciality,
  });

  return (
    <>
      <Hero city="Hyderabad" doctorCount={summary.doctorCount} />
      <Section title="Our doctors" note={status === "ready" ? `${doctors.length} found` : ""}>
        {/* SearchBar, SpecialityFilter, Loading, ErrorState, DoctorList: as they were in App */}
      </Section>
    </>
  );
}
```

This is where the custom hooks from lesson 9 pay off: the page gets debounced, race-safe data loading in two statements, with nothing to copy.

## Step 6: A Page per Doctor with `useParams`

There are eight doctors today and there may be eight hundred tomorrow. You can't write a route for each. A **dynamic segment** is a part of the path that starts with a colon and matches anything:

```{ .jsx .no-run }
<Route path="doctors/:doctorId" element={<DoctorPage ... />} />
```

`/doctors/1`, `/doctors/7` and `/doctors/abc` all match. The page reads the actual value with the **`useParams`** hook:

```{ .jsx .no-run }
import { useParams } from "react-router";

const { doctorId } = useParams();     // at /doctors/7, doctorId is "7"
```

!!! warning "URL parameters are always strings"
    `doctorId` is `"7"`, not `7`. `doctorId === doctor.id` would be `false`. Convert with `Number(doctorId)` before comparing with numeric ids.

### Loading one doctor

The page needs that doctor's data. The home page's list isn't available here: a patient may open `/doctors/7` directly from a link, without ever visiting the home page. So the page **fetches its own data**, using the id from the URL.

That's a new hook, built like `useDoctors`:

```js title="src/hooks/useDoctor.js"
import { useEffect, useState } from "react";
import { getDoctor } from "../api/client.js";

function useDoctor(doctorId) {
  const [doctor, setDoctor] = useState(null);
  const [status, setStatus] = useState("loading"); // "loading" | "ready" | "error"
  const [errorMessage, setErrorMessage] = useState("");

  useEffect(() => {
    let ignore = false;

    async function loadDoctor() {
      setStatus("loading");
      try {
        const data = await getDoctor(doctorId);
        if (!ignore) {
          setDoctor(data);
          setStatus("ready");
        }
      } catch (error) {
        if (!ignore) {
          setErrorMessage(error.message);
          setStatus("error");
        }
      }
    }

    loadDoctor();
    return () => {
      ignore = true;
    };
  }, [doctorId]);

  return { doctor, status, errorMessage };
}

export default useDoctor;
```

`doctorId` is the dependency: if the user moves from `/doctors/1` to `/doctors/2`, the effect runs again and loads the other doctor.

### The doctor page

Booking moves here from the card. The page reuses `SlotPicker` and, inside it, `BookingForm`, without changing either:

```jsx title="src/pages/DoctorPage.jsx"
import { Link, useNavigate, useParams } from "react-router";
import Avatar from "../components/Avatar.jsx";
import Badge from "../components/Badge.jsx";
import SlotPicker from "../components/SlotPicker.jsx";
import Loading from "../components/Loading.jsx";
import EmptyState from "../components/EmptyState.jsx";
import useDoctor from "../hooks/useDoctor.js";
import { formatRupees } from "../utils/format.js";

function DoctorPage({ appointments, onBook }) {
  const { doctorId } = useParams();
  const navigate = useNavigate();
  const { doctor, status, errorMessage } = useDoctor(doctorId);

  if (status === "loading") {
    return <Loading>Loading doctor...</Loading>;
  }

  if (status === "error") {
    return (
      <EmptyState title={errorMessage}>
        <Link to="/">Back to all doctors</Link>
      </EmptyState>
    );
  }

  const appointmentSlots = appointments
    .filter((appointment) => appointment.doctorId === doctor.id)
    .map((appointment) => appointment.slot);

  async function handleBook(slot, patient) {
    await onBook(doctor, slot, patient);
    navigate("/appointments");
  }

  return (
    <>
      <Link className="back-link" to="/">
        ← All doctors
      </Link>
      <div className="doctor-detail">
        <article className="doctor-card">
          <div className="doctor-top">
            <Avatar name={doctor.name} />
            <div>
              <h1 className="page-title">{doctor.name}</h1>
              <p className="doctor-speciality">{doctor.speciality}</p>
              <p className="doctor-meta">
                {doctor.qualification} · {doctor.experience} years experience
              </p>
              <p className="doctor-meta">
                {doctor.rating ? `★ ${doctor.rating} rating` : "New on KSR Care"}
              </p>
            </div>
          </div>
          <div className="doctor-row">
            <span className="doctor-fee">{formatRupees(doctor.fee)} consultation</span>
            {doctor.availableToday && <Badge tone="success">Available today</Badge>}
          </div>
        </article>
        <article className="doctor-card">
          <SlotPicker
            doctorName={doctor.name}
            slots={doctor.slots}
            takenSlots={[...doctor.bookedSlots, ...appointmentSlots]}
            onBook={handleBook}
          />
        </article>
      </div>
    </>
  );
}

export default DoctorPage;
```

The two early returns handle the loading and error states from lesson 8. The code below them can rely on `doctor` existing.

### The card becomes a link

The card no longer opens a slot picker. Its main button is a `Link` to the doctor's page, built from the id with a template literal. Its `isBooking` state and the `SlotPicker` import are removed:

```jsx title="src/components/DoctorCard.jsx" hl_lines="1 27 28 29"
import { Link } from "react-router";
import Avatar from "./Avatar.jsx";
import Badge from "./Badge.jsx";
import { formatRupees } from "../utils/format.js";

function DoctorCard({ doctor, isSaved, onToggleSave }) {
  const { id, name, speciality, qualification, experience, fee, rating, availableToday } = doctor;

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
        <Link className="btn btn-primary" to={`/doctors/${id}`}>
          View & book
        </Link>
        <button
          type="button"
          className={isSaved ? "btn btn-outline is-active" : "btn btn-outline"}
          aria-pressed={isSaved}
          onClick={() => onToggleSave(id)}
        >
          {isSaved ? "♥ Saved" : "♡ Save"}
        </button>
      </div>
    </article>
  );
}

export default DoctorCard;
```

`DoctorList` gets simpler too: it no longer needs `appointments` or `onBook`.

```jsx title="src/components/DoctorList.jsx"
import DoctorCard from "./DoctorCard.jsx";
import EmptyState from "./EmptyState.jsx";

function DoctorList({ doctors, savedIds, onToggleSave }) {
  if (doctors.length === 0) {
    return <EmptyState title="No doctors found">Try another name or speciality.</EmptyState>;
  }

  return (
    <div className="doctor-grid">
      {doctors.map((doctor) => (
        <DoctorCard
          key={doctor.id}
          doctor={doctor}
          isSaved={savedIds.includes(doctor.id)}
          onToggleSave={onToggleSave}
        />
      ))}
    </div>
  );
}

export default DoctorList;
```

Click **View & book** on Dr. Asha Rao. The address becomes `/doctors/1`:

![Dr. Asha Rao's page with her details on the left and the slot picker on the right](../../assets/frontend/react/10-doctor.png){ .ksr-shot data-page="/doctors/1" data-width="1100" data-height="520" }

Press the browser's **Back** button: you're on the list again, inside the app. Copy the address `http://localhost:5173/doctors/1` into a new tab: the doctor's page opens directly. Both problems from the start of the lesson are solved by the URL.

## Step 7: Navigate in Code with `useNavigate`

After a successful booking, the patient should land on **My appointments**. Nobody clicks a link at that moment; the app must change the page itself. That's what **`useNavigate`** is for.

It's already in `DoctorPage` above:

```{ .jsx .no-run }
const navigate = useNavigate();

async function handleBook(slot, patient) {
  await onBook(doctor, slot, patient);     // wait for the server to accept the booking
  navigate("/appointments");               // then change the page
}
```

`navigate` runs only if `onBook` succeeds. If the server answers 409, `onBook` throws, the line after it never runs, and the form shows the error as in lesson 8.

Book 10:30 on Dr. Rao's page. After "Booking...", the address changes to `/appointments`:

![The My appointments page listing Dr. Asha Rao at 10:30, with the menu item highlighted and a badge showing 1](../../assets/frontend/react/10-appointments.png){ .ksr-shot data-page="/appointments" data-width="1100" data-height="420" }

| To change the page | Use |
|--------------------|-----|
| When the user clicks something | `<Link>` (it's a real link: right-click, open in new tab and keyboard all work) |
| After code finishes: a submit, a login, a delete | `navigate("/path")` |
| To go back one step | `navigate(-1)` |

## Step 8: Pages That Don't Exist

Two different things can be "not found".

**An address that matches no route**, such as `/pharmacy`. The path `*` matches anything, and `Routes` picks it only when nothing more specific matches:

```jsx title="src/pages/NotFoundPage.jsx"
import { Link } from "react-router";
import EmptyState from "../components/EmptyState.jsx";

function NotFoundPage() {
  return (
    <EmptyState title="Page not found">
      That address doesn't exist. <Link to="/">Go to the home page</Link>
    </EmptyState>
  );
}

export default NotFoundPage;
```

![The page not found message with a link to the home page, inside the normal header and footer](../../assets/frontend/react/10-not-found.png){ .ksr-shot data-page="/pharmacy" data-width="1100" data-height="360" }

**An address that matches a route, but whose data doesn't exist**, such as `/doctors/99`. The route matches (`:doctorId` accepts anything), `useDoctor` asks the API, the API answers 404 with "Doctor not found", and the page's error branch shows it:

![Doctor not found, with a link back to all doctors](../../assets/frontend/react/10-doctor-missing.png){ .ksr-shot data-page="/doctors/99" data-width="1100" data-height="360" }

Handle both. The second kind is easy to forget, and it's what users hit when a doctor is removed and an old link is still around.

## Step 9: Filters in the URL with `useSearchParams`

One problem from the start remains: search for "sh", choose Dermatologist, reload, and the filters are gone. They're in `useState`, which lives in memory.

Shopping sites solve this by putting filters in the **query string**: `/?q=sh&speciality=Dermatologist`. The URL becomes the place where that state is stored. That gives you three things at once: reload keeps the filters, the link can be shared, and Back works.

**`useSearchParams`** is like `useState` for the query string:

```{ .jsx .no-run }
const [searchParams, setSearchParams] = useSearchParams();

const query = searchParams.get("q") ?? "";                    // read; null when missing
setSearchParams({ q: "sh", speciality: "Dermatologist" });    // write: the URL changes, the page re-renders
```

In `HomePage`, the two `useState` lines are replaced by values **read from the URL**:

```jsx title="src/pages/HomePage.jsx"
import { useSearchParams } from "react-router";
import Hero from "../components/Hero.jsx";
import Section from "../components/Section.jsx";
import SearchBar from "../components/SearchBar.jsx";
import SpecialityFilter from "../components/SpecialityFilter.jsx";
import DoctorList from "../components/DoctorList.jsx";
import Loading from "../components/Loading.jsx";
import ErrorState from "../components/ErrorState.jsx";
import useDebounce from "../hooks/useDebounce.js";
import useDoctors from "../hooks/useDoctors.js";

function HomePage({ summary, savedIds, onToggleSave }) {
  const [searchParams, setSearchParams] = useSearchParams();
  const query = searchParams.get("q") ?? "";
  const speciality = searchParams.get("speciality") ?? "All";

  const debouncedQuery = useDebounce(query, 400);
  const { doctors, status, errorMessage, reload } = useDoctors({
    query: debouncedQuery,
    speciality,
  });

  // Keep the other filter, change one, and drop empty values from the URL
  function updateFilters(changes) {
    const next = { q: query, speciality, ...changes };
    const params = {};
    if (next.q) {
      params.q = next.q;
    }
    if (next.speciality !== "All") {
      params.speciality = next.speciality;
    }
    setSearchParams(params, { replace: true });
  }

  return (
    <>
      <Hero city="Hyderabad" doctorCount={summary.doctorCount} />
      <Section title="Our doctors" note={status === "ready" ? `${doctors.length} found` : ""}>
        <SearchBar value={query} onChange={(value) => updateFilters({ q: value })} />
        <SpecialityFilter
          specialities={["All", ...summary.specialities]}
          selected={speciality}
          onSelect={(value) => updateFilters({ speciality: value })}
        />
        {status === "loading" && <Loading>Loading doctors...</Loading>}
        {status === "error" && <ErrorState message={errorMessage} onRetry={reload} />}
        {status === "ready" && (
          <DoctorList doctors={doctors} savedIds={savedIds} onToggleSave={onToggleSave} />
        )}
      </Section>
    </>
  );
}

export default HomePage;
```

- `query` and `speciality` are no longer state. They're **derived from the URL** on every render. This is lesson 7's rule again: one source of truth.
- `updateFilters` builds the new query string. Empty values are left out, so the address stays clean: `/` rather than `/?q=&speciality=All`.
- `{ replace: true }` replaces the current history entry instead of adding one. Without it, typing "asha" would add four entries, and the user would press Back four times to leave the page.
- `SearchBar` and `SpecialityFilter` didn't change. They still receive a value and a function, and don't know that the value now lives in the URL.

Open `http://localhost:5173/?q=sh&speciality=Dermatologist` directly:

![The home page opened from a link, with sh in the search box, Dermatologist selected and one doctor listed](../../assets/frontend/react/10-url-filters.png){ .ksr-shot data-page="/?q=sh&speciality=Dermatologist" data-width="1100" data-height="620" }

The search box, the chip and the list all come from the address. Click **Paediatrician** and watch the address bar:

```{ .text .output }
http://localhost:5173/?q=sh&speciality=Paediatrician
```

| Keep it in | When |
|------------|------|
| **The URL** | It describes *what the user is looking at*: the page, an id, filters, a search, a tab, a page number |
| **State** | It's temporary or private to the screen: an open menu, text being typed into a form, a loading flag |

A good test: *if the user sends this link to someone, should they see the same thing?*

## Step 10: The Saved Page and the Finished App

The saved page reuses `useDoctors` and `DoctorList`, and filters by the saved ids:

```jsx title="src/pages/SavedPage.jsx"
import DoctorList from "../components/DoctorList.jsx";
import EmptyState from "../components/EmptyState.jsx";
import Loading from "../components/Loading.jsx";
import ErrorState from "../components/ErrorState.jsx";
import useDoctors from "../hooks/useDoctors.js";

function SavedPage({ savedIds, onToggleSave }) {
  const { doctors, status, errorMessage, reload } = useDoctors({ query: "", speciality: "All" });
  const savedDoctors = doctors.filter((doctor) => savedIds.includes(doctor.id));

  return (
    <>
      <h1 className="page-title">Saved doctors</h1>
      {status === "loading" && <Loading>Loading doctors...</Loading>}
      {status === "error" && <ErrorState message={errorMessage} onRetry={reload} />}
      {status === "ready" && savedDoctors.length === 0 && (
        <EmptyState title="No saved doctors">Press ♡ Save on a doctor to keep them here.</EmptyState>
      )}
      {status === "ready" && savedDoctors.length > 0 && (
        <DoctorList doctors={savedDoctors} savedIds={savedIds} onToggleSave={onToggleSave} />
      )}
    </>
  );
}

export default SavedPage;
```

And `App` becomes the place where the shared state and the route table live:

```jsx title="src/App.jsx"
import { useEffect, useState } from "react";
import { Route, Routes } from "react-router";
import Layout from "./components/Layout.jsx";
import HomePage from "./pages/HomePage.jsx";
import DoctorPage from "./pages/DoctorPage.jsx";
import SavedPage from "./pages/SavedPage.jsx";
import AppointmentsPage from "./pages/AppointmentsPage.jsx";
import NotFoundPage from "./pages/NotFoundPage.jsx";
import useDocumentTitle from "./hooks/useDocumentTitle.js";
import useLocalStorage from "./hooks/useLocalStorage.js";
import {
  cancelAppointment,
  createAppointment,
  getAppointments,
  getSummary,
} from "./api/client.js";

function App() {
  const [savedIds, setSavedIds] = useLocalStorage("ksr-care-saved", []);
  const [summary, setSummary] = useState({ doctorCount: 0, specialities: [] });
  const [appointments, setAppointments] = useState([]);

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
        // The pages show their own error message when the server can't be reached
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
    <Routes>
      <Route
        element={<Layout savedCount={savedIds.length} appointmentCount={appointments.length} />}
      >
        <Route
          index
          element={
            <HomePage summary={summary} savedIds={savedIds} onToggleSave={handleToggleSave} />
          }
        />
        <Route
          path="doctors/:doctorId"
          element={<DoctorPage appointments={appointments} onBook={handleBook} />}
        />
        <Route
          path="saved"
          element={<SavedPage savedIds={savedIds} onToggleSave={handleToggleSave} />}
        />
        <Route
          path="appointments"
          element={<AppointmentsPage appointments={appointments} onCancel={handleCancel} />}
        />
        <Route path="*" element={<NotFoundPage />} />
      </Route>
    </Routes>
  );
}

export default App;
```

`App` no longer renders any markup of its own. It owns what **several pages share** (saved doctors, appointments, the summary) and passes it to each page as props. State kept in `App` survives when the user moves between pages, because `App` is above the router's pages and is never unmounted.

![The home page with View and book buttons on each card and Find doctors highlighted in the menu](../../assets/frontend/react/10-home.png){ .ksr-shot data-page="/" data-width="1100" data-height="700" }

The project now looks like this:

```text
src/
├── api/client.js
├── components/     ← reusable pieces: DoctorCard, SlotPicker, Layout, ...
├── hooks/          ← useDoctors, useDoctor, useDebounce, useLocalStorage, ...
├── pages/          ← one component per address
│   ├── HomePage.jsx
│   ├── DoctorPage.jsx
│   ├── SavedPage.jsx
│   ├── AppointmentsPage.jsx
│   └── NotFoundPage.jsx
├── utils/
├── App.jsx         ← shared state + the route table
└── main.jsx        ← BrowserRouter
```

!!! warning "Props are being passed a long way"
    Look at the route table: `savedIds` and `handleToggleSave` go to two pages, then through `DoctorList` to every `DoctorCard`. `appointments` goes to the layout, to two pages and into `SlotPicker`. This is the prop drilling from lesson 7, and it grows with every page. When login arrives, **every** page will need the current user. The next lesson introduces **Context** to make such data available without threading it through every level.

## How It Works Behind the Scenes

- **`Link`** renders a real `<a href>`. On click, it calls `event.preventDefault()` and then `history.pushState()`, a browser API that changes the address without a request.
- **`BrowserRouter`** listens for address changes (including Back and Forward) and keeps the current location in state. A change re-renders `Routes`, which picks the matching route.
- **Reloading `/doctors/1`** does ask the server for `/doctors/1`. Vite's dev server answers every unknown path with `index.html`, then React Router reads the address and shows the right page. A production server must be configured to do the same, or deep links give a 404. The deployment lesson covers it.

!!! realworld "In Real Projects"
    - React Router also has a "data" mode (`createBrowserRouter`) where each route declares a `loader` that fetches its data before the page renders. Larger apps use it, or a framework such as Next.js that includes routing. The ideas are the same: routes, params, links, layouts.
    - Pages are often **lazy-loaded** (`React.lazy`) so that the browser downloads a page's code only when the user visits it.
    - Routes that need a login are wrapped in a guard component that redirects to `/login`. You'll build one in the authentication lesson.

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| No `<BrowserRouter>` around the app | `useNavigate() may be used only in the context of a <Router> component` | Wrap `<App />` in `main.jsx` |
| `<a href="/saved">` for internal links | A full reload; state is lost; the page flashes | `<Link to="/saved">` |
| `href` on a `Link` | The link goes nowhere | The prop is `to` |
| `NavLink to="/"` without `end` | "Find doctors" is always highlighted | Add `end` |
| Forgetting `<Outlet />` in the layout | The header and footer show, with nothing between | Render `<Outlet />` |
| Comparing `useParams()` values with numbers | The item is never found | `Number(doctorId)` |
| Calling `navigate()` during render | Warning; unpredictable navigation | Call it in a handler or an effect |
| A page that relies on data loaded by another page | It works when clicked through, breaks on reload or a shared link | Each page loads what it needs from the URL |
| No `*` route | A blank area for unknown addresses | Add a not-found route |
| `element={HomePage}` | Nothing renders | `element={<HomePage />}` |
| A leading slash in a nested path | The route doesn't match as expected | Relative: `path="appointments"` |
| Importing from `react-router-dom` in a v7 project that didn't install it | `Failed to resolve import` | Import from `react-router` |

## Practice Exercises

**Easy**

1. Add an `/about` page with the clinic's address and opening hours, and a link to it in the footer.
2. On `NotFoundPage`, add a second link to `/appointments`.
3. In `AppointmentList`, make each doctor's name a `Link` to that doctor's page.

**Medium**

4. Add a "Back" button to `DoctorPage` that uses `navigate(-1)`. How does it differ from the "← All doctors" link when the patient arrived from the Saved page?
5. Add an "Available today only" chip to the home page and keep it in the URL as `?available=1`. (Filter the loaded doctors in the page; the API has no such parameter.)
6. Show the doctor's name in the browser tab on `DoctorPage` with `useDocumentTitle`. Remember that hooks can't be called after an early return: what title do you pass while the doctor is loading?

**Challenge**

7. Add nested routes under a doctor: `/doctors/1` shows the details and slot picker, and `/doctors/1/reviews` shows a (static) list of reviews, with two `NavLink` tabs to switch between them. Make `DoctorPage` render the doctor's header and an `<Outlet />`.

??? success "Solutions (click to expand)"

    **1.** Create `src/pages/AboutPage.jsx`, add `<Route path="about" element={<AboutPage />} />` inside the layout route, and in `Footer.jsx`: `<Link to="/about">About</Link>`.

    **3.**

    ```{ .jsx .no-run }
    <h3>
      <Link to={`/doctors/${appointment.doctorId}`}>{appointment.doctorName}</Link>
    </h3>
    ```

    **4.**

    ```{ .jsx .no-run }
    <button type="button" className="btn btn-outline" onClick={() => navigate(-1)}>
      Back
    </button>
    ```

    `navigate(-1)` returns to wherever the patient came from (the Saved page, with its scroll position). The link always goes to `/`. If the patient opened the doctor's page directly from a shared link, `navigate(-1)` leaves the app, so many sites prefer the explicit link.

    **5.**

    ```{ .jsx .no-run }
    const onlyAvailable = searchParams.get("available") === "1";
    const shownDoctors = onlyAvailable ? doctors.filter((doctor) => doctor.availableToday) : doctors;

    // in updateFilters:
    const next = { q: query, speciality, available: onlyAvailable, ...changes };
    if (next.available) {
      params.available = "1";
    }
    ```

    **6.** Call the hook before the early returns, with a title that works in every state:

    ```{ .jsx .no-run }
    useDocumentTitle(doctor ? `${doctor.name} · KSR Care` : "KSR Care");
    ```

    (Remove or adjust the title hook in `App` so that the two don't compete.)

    **7.**

    ```{ .jsx .no-run }
    <Route path="doctors/:doctorId" element={<DoctorPage ... />}>
      <Route index element={<DoctorBooking />} />
      <Route path="reviews" element={<DoctorReviews />} />
    </Route>
    ```

    In `DoctorPage`, after the header card: `<NavLink to="." end>Book</NavLink>`, `<NavLink to="reviews">Reviews</NavLink>` and `<Outlet context={{ doctor, takenSlots, handleBook }} />`. The child routes read it with `useOutletContext()`.

!!! note "Mini Assignment"
    Turn your `my-clinic` project into a multi-page app: a home page listing the services with search kept in the URL, a `/services/:serviceId` page that loads one service and holds the enquiry form, a `/enquiries` page, a shared layout with `NavLink`s, a 404 page, and a redirect to `/enquiries` after a successful enquiry. Test every page by reloading it and by opening its address in a new tab.

## Interview Questions

!!! interview "1. What is client-side routing?"
    Changing what the app shows based on the URL without requesting a new page from the server. The router intercepts link clicks, updates the address with the History API and renders the matching component. Navigation is instant and state is preserved.

!!! interview "2. What is the difference between `Link` and an `<a>` tag?"
    An `<a href>` makes the browser load a new document, which restarts the app. `Link` renders an anchor but handles the click itself, updating the URL and rendering the new route with no reload. Use `<a>` only for external sites.

!!! interview "3. What is the difference between `Link` and `NavLink`?"
    `NavLink` knows whether its target matches the current URL and applies an `active` class (or a class or style you compute from `isActive`). It's intended for navigation menus. `Link` has no such awareness.

!!! interview "4. How do you read a URL parameter such as the id in `/doctors/7`?"
    Declare a dynamic segment in the route, `path="doctors/:doctorId"`, and call `useParams()` in the page: `const { doctorId } = useParams();`. The value is a string and must be converted if a number is needed.

!!! interview "5. What is `Outlet` used for?"
    It marks where a parent route renders its matched child route. It enables layout routes: shared UI such as a header, sidebar and footer stays mounted while the content in the outlet changes.

!!! interview "6. When do you use `useNavigate` instead of `Link`?"
    When navigation is the result of code rather than a click on a link: after a form submits successfully, after login or logout, after deleting the item being viewed, or to go back with `navigate(-1)`.

!!! interview "7. What is the difference between route params and search params?"
    Route params are part of the path and identify a resource (`/doctors/7`). Search params are the query string and describe optional, combinable settings such as filters, sorting and paging (`?q=sh&page=2`). Read them with `useParams` and `useSearchParams`.

!!! interview "Scenario: a React app works when you click through it, but reloading `/doctors/7` in production shows the server's 404 page. Why?"
    On reload, the browser asks the server for `/doctors/7`, and no such file exists. The server must be configured to return `index.html` for every unknown path so that the router can handle it. Dev servers do this automatically; production hosting needs a rewrite rule.

## Summary

| Task | Code |
|------|------|
| Install | `npm install react-router` |
| Turn on | `<BrowserRouter><App /></BrowserRouter>` |
| Define pages | `<Routes><Route path="saved" element={<SavedPage />} /></Routes>` |
| Internal link | `<Link to="/saved">Saved</Link>` |
| Menu link | `<NavLink to="/" end>Find doctors</NavLink>` |
| Shared layout | A parent route with `element={<Layout />}`, and `<Outlet />` inside it |
| Home of a parent | `<Route index element={<HomePage />} />` |
| Dynamic segment | `path="doctors/:doctorId"` and `const { doctorId } = useParams();` |
| Navigate in code | `const navigate = useNavigate(); navigate("/appointments");` |
| 404 | `<Route path="*" element={<NotFoundPage />} />` |
| Filters in the URL | `const [searchParams, setSearchParams] = useSearchParams();` |
| Rule | Each page loads its own data from what's in the URL |

Stuck? Download the [finished project for this lesson](../../assets/frontend/react/ksr-care-lesson-10.zip).

**Coming next:** Context & `useReducer`, where saved doctors and appointments become available to every page without passing props through each level. This lesson is being added.
