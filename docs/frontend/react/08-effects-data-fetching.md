---
lesson: true
category: React
short: Effects
description: Effects and data fetching in React - what a side effect is, the useEffect hook and its dependency array, running a mock REST API beside the React app, an API client module, loading, error and empty states, fetching again when search or filters change, cleanup functions and race conditions, why Strict Mode runs effects twice, and sending POST and DELETE requests from event handlers for KSR Care appointments.
---

# Effects & Data Fetching

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Explain what a **side effect** is, and run one with **`useEffect`**
    - Control when an effect runs with its **dependency array**
    - **Fetch** data when a component appears, with **loading**, **error** and **empty** states
    - Fetch again when inputs change, and avoid **race conditions** with a **cleanup function**
    - Send **POST** and **DELETE** requests from **event handlers**, with a submitting state and server errors

**Prerequisites:** [Thinking in React](07-thinking-in-react.md), plus [Asynchronous JavaScript](../javascript/09-async-javascript.md) and [Fetch & APIs](../javascript/10-fetch-apis.md) (`async`/`await`, `fetch`, status codes, JSON).

!!! tip "Joining here?"
    Download the [project as lesson 7 left it](../../assets/frontend/react/ksr-care-lesson-07.zip), unzip it, and run `npm install` and then `npm run dev` inside the `ksr-care` folder.

## The Problem: The Data Is in the Wrong Place

KSR Care works, but its data isn't real:

- The doctors come from a file inside the frontend. In a real clinic they're in a **database**, behind an **API**.
- Reload the page and every appointment disappears, because they live only in the browser's memory.
- Two patients on two computers can book the same slot. Nothing checks.

A real frontend asks a **server** for data and sends changes back to it:

```mermaid
sequenceDiagram
  participant R as React app (localhost:5173)
  participant A as KSR Care API (localhost:3000)
  R->>A: GET /api/doctors?speciality=Cardiologist
  A-->>R: 200 OK  [{"id":1,"name":"Dr. Asha Rao",...}, ...]
  R->>R: setDoctors(data) → the list renders
  R->>A: POST /api/appointments  {"doctorId":1,"slot":"10:30",...}
  A-->>R: 201 Created  {"id":"023c...","doctorName":"Dr. Asha Rao",...}
```

This raises a new question. Rendering must be quick and must only calculate JSX. **Where in a component do you put code that talks to the outside world?**

## Step 1: Run the KSR Care API

So that this lesson works for everyone (Python track or Java track), the project gets a small mock API written in Node.js with no extra packages. You don't need to understand every line; servers are what the backend modules teach.

**1.** Create a folder `api` at the top of the project (next to `src`, not inside it).

**2.** Move `src/data/doctors.js` to `api/doctors-data.js`, and delete the now empty `src/data` folder. The data belongs to the server from now on.

**3.** Create `api/server.js`:

??? note "api/server.js (click to expand, then copy)"

    ```js title="api/server.js"
    // KSR Care mock API. Run it with:  npm run api
    // It keeps appointments in memory, so they reset when you restart it.
    import http from "node:http";
    import doctors from "./doctors-data.js";

    const PORT = process.env.PORT ?? 3000;
    const ALLOWED_ORIGIN = process.env.ALLOWED_ORIGIN ?? "http://localhost:5173"; // the Vite dev server
    const DELAY_MS = 400; // pretend the network is slow, so loading states are visible

    const appointments = [];

    function send(res, status, data) {
      res.writeHead(status, {
        "Content-Type": "application/json",
        "Access-Control-Allow-Origin": ALLOWED_ORIGIN,
        "Access-Control-Allow-Methods": "GET, POST, DELETE, OPTIONS",
        "Access-Control-Allow-Headers": "Content-Type",
      });
      res.end(status === 204 ? "" : JSON.stringify(data));
    }

    async function readJson(req) {
      let body = "";
      for await (const chunk of req) {
        body += chunk;
      }
      return JSON.parse(body || "{}");
    }

    const server = http.createServer(async (req, res) => {
      const url = new URL(req.url, `http://${req.headers.host}`);
      console.log(req.method, url.pathname + url.search);

      if (req.method === "OPTIONS") {
        return send(res, 204); // CORS preflight
      }

      await new Promise((resolve) => setTimeout(resolve, DELAY_MS));

      // GET /api/summary -> numbers and lists the home page needs
      if (req.method === "GET" && url.pathname === "/api/summary") {
        return send(res, 200, {
          doctorCount: doctors.length,
          specialities: [...new Set(doctors.map((doctor) => doctor.speciality))],
        });
      }

      // GET /api/doctors?q=asha&speciality=Cardiologist
      if (req.method === "GET" && url.pathname === "/api/doctors") {
        const q = (url.searchParams.get("q") ?? "").trim().toLowerCase();
        const speciality = url.searchParams.get("speciality");
        const results = doctors.filter(
          (doctor) =>
            doctor.name.toLowerCase().includes(q) && (!speciality || doctor.speciality === speciality)
        );
        return send(res, 200, results);
      }

      // GET /api/doctors/3
      const doctorMatch = url.pathname.match(/^\/api\/doctors\/(\d+)$/);
      if (req.method === "GET" && doctorMatch) {
        const doctor = doctors.find((item) => item.id === Number(doctorMatch[1]));
        return doctor ? send(res, 200, doctor) : send(res, 404, { detail: "Doctor not found" });
      }

      // GET /api/appointments
      if (req.method === "GET" && url.pathname === "/api/appointments") {
        return send(res, 200, appointments);
      }

      // POST /api/appointments
      if (req.method === "POST" && url.pathname === "/api/appointments") {
        let body;
        try {
          body = await readJson(req);
        } catch {
          return send(res, 400, { detail: "Body must be valid JSON" });
        }

        const doctor = doctors.find((item) => item.id === body.doctorId);
        if (!doctor) {
          return send(res, 400, { detail: "Unknown doctor" });
        }
        if (!doctor.slots.includes(body.slot)) {
          return send(res, 400, { detail: "Unknown time slot" });
        }
        if (!body.patientName || !/^[6-9]\d{9}$/.test(body.phone ?? "")) {
          return send(res, 400, { detail: "patientName and a 10-digit phone are required" });
        }

        const isTaken =
          doctor.bookedSlots.includes(body.slot) ||
          appointments.some((item) => item.doctorId === doctor.id && item.slot === body.slot);
        if (isTaken) {
          return send(res, 409, { detail: "That slot was just booked. Please pick another time." });
        }

        const created = {
          id: crypto.randomUUID(),
          doctorId: doctor.id,
          doctorName: doctor.name,
          slot: body.slot,
          patientName: body.patientName,
          phone: body.phone,
          age: body.age,
          visitType: body.visitType ?? "first",
          reason: body.reason ?? "",
        };
        appointments.push(created);
        return send(res, 201, created);
      }

      // DELETE /api/appointments/<id>
      const appointmentMatch = url.pathname.match(/^\/api\/appointments\/([\w-]+)$/);
      if (req.method === "DELETE" && appointmentMatch) {
        const index = appointments.findIndex((item) => item.id === appointmentMatch[1]);
        if (index === -1) {
          return send(res, 404, { detail: "Appointment not found" });
        }
        appointments.splice(index, 1);
        return send(res, 204);
      }

      send(res, 404, { detail: "Not found" });
    });

    server.listen(PORT, () => console.log(`KSR Care API running at http://localhost:${PORT}`));
    ```

**4.** Add an `api` script to `package.json`:

```{ .json .no-run title="package.json" hl_lines="3" }
  "scripts": {
    "dev": "vite",
    "api": "node api/server.js",
    "build": "vite build",
    "lint": "oxlint",
    "preview": "vite preview"
  },
```

**5.** Open a **second terminal** in the project folder and start the API. Leave it running:

```bash
npm run api
```

```{ .text .output }
KSR Care API running at http://localhost:3000
```

You now have two servers: Vite on port 5173 serving the React app, and the API on port 3000 serving data.

| Endpoint | Purpose |
|----------|---------|
| `GET /api/summary` | The doctor count and the list of specialities |
| `GET /api/doctors?q=&speciality=` | Doctors, optionally filtered by name and speciality |
| `GET /api/doctors/3` | One doctor |
| `GET /api/appointments` | All appointments |
| `POST /api/appointments` | Create an appointment |
| `DELETE /api/appointments/<id>` | Cancel an appointment |

Try three of them (or open the URLs in the browser):

```bash
curl -s http://localhost:3000/api/summary
echo
curl -s "http://localhost:3000/api/doctors?speciality=Paediatrician"
echo
curl -s -w "\nHTTP %{http_code}\n" http://localhost:3000/api/doctors/99
```

```{ .text .output }
{"doctorCount":8,"specialities":["Cardiologist","Dermatologist","Paediatrician","Orthopaedic","General Physician"]}
[{"id":3,"name":"Dr. Meera Nair","speciality":"Paediatrician","qualification":"MBBS, DCH","experience":21,"fee":450,"rating":4.9,"availableToday":false,"slots":["09:00","09:30","10:00","16:00","16:30","17:00"],"bookedSlots":[]}]
{"detail":"Doctor not found"}
HTTP 404
```

Three details matter for the frontend:

- Every response waits **400 ms**, so that you can see loading states.
- The server **validates** what it receives, and answers **409 Conflict** when a slot is already taken.
- Appointments are kept in memory. They survive a browser reload, and reset when you restart the API.

The app is broken for now: `App.jsx` still imports the file you moved. We'll fix it as we go.

## Side Effects and `useEffect`

A component function has one job: take props and state, **return JSX**. It should be a pure calculation, because React may call it at any time, and more than once.

Anything else a component does is a **side effect**: it reaches outside the component and changes or reads something there.

| Side effect | Reaches into |
|-------------|--------------|
| Fetching data | The network |
| Changing `document.title` | The browser tab |
| Reading or writing `localStorage` | Browser storage |
| Starting a timer (`setTimeout`, `setInterval`) | The browser's clock |
| Subscribing to a WebSocket or a window event | An external system |

You already know one place for side effects: **event handlers**. A click handler may do anything it likes. But some effects aren't caused by a click. They should happen because the component **appeared on screen**, or because some value **changed**. For those, React has the **`useEffect`** hook.

```{ .jsx .no-run }
useEffect(() => {
  // the effect: runs AFTER React has updated the screen
}, [dependencies]);
```

!!! example "Real-life analogy: after the consultation"
    During a consultation, the doctor examines and writes the prescription (rendering: just thinking and writing). The follow-up work happens **afterwards**: the nurse sends the lab request, and reception updates the token board. Those tasks are triggered by the consultation, but they don't happen in the middle of it. `useEffect` is the "afterwards" list.

### Example 1: The tab title

The simplest useful effect. The browser tab should show the number of appointments, like an inbox count. `document.title` is outside React, so it's a side effect.

```{ .jsx .no-run title="src/App.jsx" }
import { useEffect, useState } from "react";

// inside App, after the state:
useEffect(() => {
  document.title = appointments.length > 0 ? `(${appointments.length}) KSR Care` : "KSR Care";
}, [appointments.length]);
```

Read it as: *after rendering, if `appointments.length` is different from last time, set the title*.

### The dependency array

The second argument decides **when** the effect runs again.

| You write | The effect runs |
|-----------|-----------------|
| `useEffect(fn, [a, b])` | After the first render, and after any render where `a` or `b` changed |
| `useEffect(fn, [])` | After the first render only |
| `useEffect(fn)` (no array) | After **every** render. Almost always a mistake |

**The rule:** every value from the component that the effect uses (props, state, variables calculated from them) goes in the array. You don't choose the dependencies; the code inside the effect decides them. The linter warns you when one is missing.

## Step 2: An API Client Module

Keep every network call in one module, as you did in the JavaScript module. Components then deal with **data** or a readable **error message**, never with URLs and status codes.

```js title="src/api/client.js"
const API_BASE = "http://localhost:3000/api";

async function request(path, options = {}) {
  let response;
  try {
    response = await fetch(`${API_BASE}${path}`, options);
  } catch {
    throw new Error("Can't reach the KSR Care server. Is it running?"); // network failure
  }

  const data = await response.json().catch(() => null); // the body may be empty (204)
  if (!response.ok) {
    throw new Error(data?.detail ?? `Request failed with status ${response.status}`);
  }
  return data;
}

export function getSummary() {
  return request("/summary");
}

export function getDoctors({ query = "", speciality = "All" } = {}) {
  const params = new URLSearchParams();
  if (query.trim()) {
    params.set("q", query.trim());
  }
  if (speciality !== "All") {
    params.set("speciality", speciality);
  }
  return request(`/doctors?${params}`);
}

export function getDoctor(id) {
  return request(`/doctors/${id}`);
}

export function getAppointments() {
  return request("/appointments");
}

export function createAppointment(appointment) {
  return request("/appointments", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(appointment),
  });
}

export function cancelAppointment(id) {
  return request(`/appointments/${id}`, { method: "DELETE" });
}
```

| Part | Why |
|------|-----|
| `try { fetch } catch` | `fetch` rejects only when the request can't be made at all (server down, no network) |
| `if (!response.ok)` | A 404, 409 or 500 is **not** an error for `fetch`; check it yourself |
| `data?.detail` | The API puts its message in `detail`, and the UI can show it as it is |
| `URLSearchParams` | Builds `?q=asha&speciality=Cardiologist` safely, with encoding |
| One `API_BASE` | Pointing the app at your FastAPI or Spring Boot server later is a one-line change |

## Step 3: Fetch When the Component Appears

### Example 2: Load the doctors

Fetched data must be **state**: it arrives later, and when it arrives the screen must update. Start with the smallest version:

```{ .jsx .no-run }
const [doctors, setDoctors] = useState([]);

useEffect(() => {
  async function loadDoctors() {
    const data = await getDoctors();
    setDoctors(data);
  }

  loadDoctors();
}, []);
```

Step by step:

1. First render: `doctors` is `[]`. React shows an empty list.
2. **After** that render, the effect runs and starts the request.
3. About 400 ms later the data arrives, and `setDoctors(data)` triggers a re-render.
4. Second render: `doctors` has eight items. The cards appear.
5. The array is `[]`, so the effect doesn't run again.

!!! warning "The effect function itself can't be `async`"
    `useEffect(async () => { ... })` doesn't work properly: an async function returns a promise, and React expects the effect to return either nothing or a cleanup function. Define an async function **inside** the effect and call it, as above.

!!! warning "Never fetch directly in the component body"
    ```{ .jsx .no-run }
    function App() {
      const [doctors, setDoctors] = useState([]);
      getDoctors().then(setDoctors);     // ✗ runs on EVERY render
    ```

    The fetch sets state, which causes a render, which fetches again: an endless loop of requests. The effect with a dependency array is what stops it.

### Loading, error and empty states

Between "request sent" and "data arrived", the user is looking at something. And requests fail. A list that loads data has **four** states, and each needs a screen:

| State | The user sees |
|-------|---------------|
| **Loading** | A spinner or message |
| **Error** | What went wrong, and a way to retry |
| **Empty** | "No doctors found" (the request worked; there's nothing to show) |
| **Ready** | The list |

Track the request with one `status` state. A string with three values is safer than separate `isLoading` and `isError` booleans, which can both be `true` by accident:

```{ .jsx .no-run }
const [status, setStatus] = useState("loading");   // "loading" | "ready" | "error"
const [errorMessage, setErrorMessage] = useState("");
```

Two small components for the new screens:

```jsx title="src/components/Loading.jsx"
function Loading({ children = "Loading..." }) {
  return (
    <p className="loading" role="status">
      {children}
    </p>
  );
}

export default Loading;
```

```jsx title="src/components/ErrorState.jsx"
function ErrorState({ message, onRetry }) {
  return (
    <div className="error-state" role="alert">
      <p>{message}</p>
      <button type="button" className="btn btn-outline" onClick={onRetry}>
        Try again
      </button>
    </div>
  );
}

export default ErrorState;
```

`role="status"` and `role="alert"` make screen readers announce the message when it appears.

## Step 4: Fetch Again When Something Changes

Until now, search and the speciality filter worked in the browser, on a list that was already there. With a real database of thousands of doctors, you can't download them all. The **server** filters, and the frontend asks again whenever the search text or the speciality changes.

That is exactly what the dependency array is for. The effect uses `query` and `speciality`, so they go in the array, and the effect re-runs when either changes:

```{ .jsx .no-run }
useEffect(() => {
  async function loadDoctors() {
    setStatus("loading");
    try {
      const data = await getDoctors({ query, speciality });
      setDoctors(data);
      setStatus("ready");
    } catch (error) {
      setErrorMessage(error.message);
      setStatus("error");
    }
  }

  loadDoctors();
}, [query, speciality]);
```

`visibleDoctors` is gone: the server returns only matching doctors, so the app shows `doctors` as they are.

This version has a bug that appears only on a slow or uneven network. The next section finds it and fixes it.

## Step 5: Cleanup and Race Conditions

Type "asha" in the search box. Each letter changes `query`, so each letter sends a request:

```{ .text .output }
GET /api/doctors?q=a
GET /api/doctors?q=as
GET /api/doctors?q=ash
GET /api/doctors?q=asha
```

Four requests are in flight. Nothing guarantees their responses arrive in the same order. Suppose the answer for "a" is slow and arrives **last**:

```mermaid
sequenceDiagram
  participant U as User
  participant R as React
  participant A as API
  U->>R: types "a"
  R->>A: GET ?q=a
  U->>R: types "asha"
  R->>A: GET ?q=asha
  A-->>R: results for "asha" (1 doctor)
  Note over R: the list shows 1 doctor ✓
  A-->>R: results for "a" (arrives late)
  Note over R: the list shows 7 doctors ✗ but the box says "asha"
```

The screen now shows results for a search the user is no longer making. This is a **race condition**: two requests race, and the wrong one finishes last.

### The cleanup function

An effect can **return a function**. React calls it before running the effect again, and when the component leaves the screen. It's called the **cleanup function**, and its job is to cancel or undo whatever the effect started.

For a fetch, cleanup means: *ignore this request's answer; a newer one has replaced it*.

```{ .jsx .no-run hl_lines="2 8 9 10 11 13 14 15 16 21 22 23" }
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
}, [query, speciality]);
```

Each run of the effect has **its own** `ignore` variable. When `query` changes from "a" to "as":

1. React runs the cleanup of the "a" effect: **its** `ignore` becomes `true`.
2. React runs the effect for "as", with a fresh `ignore = false`.
3. When the "a" response finally arrives, its `if (!ignore)` is false, and the stale data is thrown away.

Only the latest request can update the screen.

| Effect starts | Cleanup stops it |
|---------------|------------------|
| A fetch | Set an `ignore` flag (or abort with `AbortController`) |
| `setInterval(...)` | `clearInterval(id)` |
| `setTimeout(...)` | `clearTimeout(id)` |
| `window.addEventListener(...)` | `window.removeEventListener(...)` |

### Why does my effect run twice?

Open the API terminal and reload the page. In development, each request appears **twice**.

This is `<StrictMode>` again. In development it runs every effect, immediately runs its cleanup, then runs the effect again. It's a deliberate test: *if your effect is run, cleaned up and run again, does the app still behave?* With the `ignore` flag, yes: the first run's answer is ignored. Without cleanup, bugs show up right here on your machine instead of in production.

It doesn't happen in the built app. Don't remove `StrictMode` to hide it.

## Step 6: Changing Data on the Server

Loading data happens because the screen appeared: an **effect**. Creating an appointment happens because the user pressed a button: an **event handler**. This distinction matters:

| Why does the code run? | Where it goes |
|------------------------|---------------|
| The component is on screen, or a value changed | `useEffect` |
| The user did something (click, submit) | The event handler |

A POST request belongs in the handler. Putting it in an effect ("when `isBooked` becomes true, send the request") is a common mistake that leads to duplicate bookings, because effects can run twice.

### The handlers become async

In `App`, `handleBook` sends the appointment to the server and adds **the server's response** to state. The server created the id and looked up the doctor's name, so the app uses what the server says:

```{ .jsx .no-run title="src/App.jsx" }
async function handleBook(doctor, slot, patient) {
  const created = await createAppointment({ doctorId: doctor.id, slot, ...patient });
  setAppointments((current) => [...current, created]);
}

async function handleCancel(appointmentId) {
  await cancelAppointment(appointmentId);
  setAppointments((current) => current.filter((appointment) => appointment.id !== appointmentId));
}
```

Both use the **updater function** from lesson 5. After an `await`, time has passed, and the `appointments` variable in this handler may be out of date. `(current) => ...` always works from the latest state.

If the request fails, `createAppointment` throws. `handleBook` doesn't catch the error, so it travels to whoever called it: the form.

### The form waits, and shows the server's answer

`BookingForm` needs two more pieces of state:

| State | Purpose |
|-------|---------|
| `isSubmitting` | Disable the buttons while the request is in flight, so a double click can't book twice |
| `submitError` | The server's message when the request fails |

```{ .jsx .no-run title="src/components/BookingForm.jsx" hl_lines="1 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26" }
  async function handleSubmit(event) {
    event.preventDefault();
    setWasSubmitted(true);

    const problems = validateBooking(values);
    if (Object.keys(problems).length > 0) {
      return;
    }

    setIsSubmitting(true);
    setSubmitError("");
    try {
      await onBook({
        patientName: values.fullName.trim(),
        phone: values.phone,
        age: Number(values.age),
        visitType: values.visitType,
        reason: values.reason.trim(),
      });
      setIsBooked(true);
    } catch (error) {
      setSubmitError(error.message);
    } finally {
      setIsSubmitting(false);
    }
  }
```

`try` / `catch` / `finally` reads as: try to book; if it fails, show why; either way, stop the "submitting" state.

Add the two `useState` lines at the top of the component, and show the error and the waiting state at the bottom of the form:

```{ .jsx .no-run title="src/components/BookingForm.jsx" }
const [isSubmitting, setIsSubmitting] = useState(false);
const [submitError, setSubmitError] = useState("");

// ...at the end of the form:
      {submitError && (
        <p className="notice notice-error" role="alert">
          {submitError}
        </p>
      )}

      <div className="form-actions">
        <button type="submit" className="btn btn-primary" disabled={isSubmitting}>
          {isSubmitting ? "Booking..." : `Book ${slot}`}
        </button>
        <button type="button" className="btn btn-outline" onClick={onCancel} disabled={isSubmitting}>
          Back
        </button>
      </div>
```

The form now has two kinds of error, as lesson 6 promised: the browser's own checks (under each field), and the **server's** verdict (above the buttons). If another patient takes 10:30 a second before you, the form shows the API's 409 message, "That slot was just booked. Please pick another time.", and stays open with your details intact.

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
import {
  cancelAppointment,
  createAppointment,
  getAppointments,
  getDoctors,
  getSummary,
} from "./api/client.js";

function App() {
  const [query, setQuery] = useState("");
  const [speciality, setSpeciality] = useState("All");
  const [savedIds, setSavedIds] = useState([]);

  const [summary, setSummary] = useState({ doctorCount: 0, specialities: [] });
  const [appointments, setAppointments] = useState([]);
  const [doctors, setDoctors] = useState([]);
  const [status, setStatus] = useState("loading"); // "loading" | "ready" | "error"
  const [errorMessage, setErrorMessage] = useState("");
  const [reloadCount, setReloadCount] = useState(0);

  // Effect 1: keep the browser tab title in step with the appointments
  useEffect(() => {
    document.title =
      appointments.length > 0 ? `(${appointments.length}) KSR Care` : "KSR Care";
  }, [appointments.length]);

  // Effect 2: load the summary and the appointments once, when the app starts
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
        // Effect 3 fails for the same reason and shows the error message
      }
    }

    loadStartupData();
    return () => {
      ignore = true;
    };
  }, [reloadCount]);

  // Effect 3: load the doctors again whenever the search or the speciality changes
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
            <ErrorState message={errorMessage} onRetry={() => setReloadCount(reloadCount + 1)} />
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

What changed from lesson 7:

- The import of `doctors.js` is gone. `doctors`, `summary` and `appointments` are state filled by effects.
- Three effects, each with one job and its own dependency array.
- `reloadCount` exists only to re-run the effects: the **Try again** button increases it, and because it's a dependency, the effects run again.
- `status` decides which of three things the doctors section shows.
- The speciality chips come from the API's summary, with `"All"` added in front.
- `savedIds` is still browser-only state. The next lesson makes it survive a reload.

With both servers running, load the page. For a moment you see the loading state:

![The doctors section showing a spinner and the words Loading doctors](../../assets/frontend/react/08-loading.png){ .ksr-shot data-page="/" data-width="1100" data-height="700" }

Then the list, looking as it did before. Book 10:30 with Dr. Asha Rao. The button says "Booking..." for a moment, then:

![One appointment in the list, and the header badge shows 1](../../assets/frontend/react/08-booked.png){ .ksr-shot data-page="/" data-width="1100" data-height="620" }

The API terminal shows what was sent:

```{ .text .output }
GET /api/doctors?speciality=Cardiologist
OPTIONS /api/appointments
POST /api/appointments
```

The `OPTIONS` line is the browser's **CORS preflight**: before a cross-origin request with a JSON body, it asks the server for permission. Your backend lessons explain how the server answers.

Look at the browser tab: it says **(1) KSR Care**. Now **reload the page**: the appointment is still there, because it lives on the server.

Finally, stop the API with ++ctrl+c++ and reload:

![A red box saying: Can't reach the KSR Care server. Is it running? with a Try again button](../../assets/frontend/react/08-error.png){ .ksr-shot data-page="/" data-width="1100" data-height="700" }

Start the API again, press **Try again**, and the list returns.

!!! realworld "In Real Projects"
    - Most teams don't write fetching effects by hand. Libraries such as **TanStack Query** give you loading and error states, caching, retries and race-condition handling in one hook: `useQuery({ queryKey: ["doctors", query], queryFn: ... })`. Frameworks such as Next.js load data on the server. You need to understand `useEffect` to use those tools well, and interviews ask about it.
    - **`AbortController`** is the stronger form of cleanup: it cancels the request itself instead of ignoring the answer.
    - Typing shouldn't send a request for every letter. The fix is **debouncing**, and it's the first custom hook you'll write in the next lesson.
    - The API address belongs in an **environment variable**, so that development and production can differ. That comes with deployment.

## You Might Not Need an Effect

Beginners overuse `useEffect`. Before writing one, check this table:

| You want to | Use an effect? | Do this instead |
|-------------|----------------|-----------------|
| Calculate a value from state or props | **No** | Calculate it during render: `const count = items.length;` |
| Respond to a click or a submit | **No** | Put the code in the event handler |
| Reset one state when another changes | Usually no | Calculate it, or set both in the same handler |
| Fetch data for the current screen | Yes | (or a data library) |
| Sync with something outside React: title, timer, storage, subscription | Yes | |

```{ .jsx .no-run }
// ✗ An effect to keep a calculated value "in sync"
const [count, setCount] = useState(0);
useEffect(() => {
  setCount(doctors.length);
}, [doctors]);

// ✓ Just calculate it
const count = doctors.length;
```

The first version renders twice for every change and can show a stale count in between.

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Fetching in the component body | Endless requests; the browser slows down | Fetch inside `useEffect` |
| No dependency array | The effect runs after every render; endless requests if it sets state | Add `[...]` |
| A missing dependency | The effect uses an old value; the list doesn't refresh | List every value the effect uses |
| `useEffect(async () => ...)` | Warning; cleanup doesn't work | Define an async function inside and call it |
| No cleanup for fetches | Old results overwrite new ones | The `ignore` flag or `AbortController` |
| Removing `StrictMode` because effects run twice | Hides real bugs | Write correct cleanup |
| An object or array created during render used as a dependency | The effect runs on every render | Depend on primitive values (`query`, `id`) |
| No loading or error state | A blank screen, or a crash on `undefined.map` | Track `status`; start lists as `[]` |
| POST inside an effect | Duplicate records | Send it from the event handler |
| No `isSubmitting` | A double click books twice | Disable the button while waiting |
| Forgetting to start the API | "Can't reach the KSR Care server" | `npm run api` in a second terminal |
| Not checking `response.ok` | Error bodies treated as data | Check it in the client module |

## Practice Exercises

**Easy**

1. Change `DELAY_MS` in `api/server.js` to `2000`, restart the API and watch the loading state. Change it back.
2. Change the tab title effect so that it shows "KSR Care · 3 doctors found" when a search is active. Which dependencies does it need now?
3. Add a `console.log("effect: load doctors", query, speciality)` at the top of the doctors effect. Type in the search box and click chips. When does it log, and when doesn't it?

**Medium**

4. Cancelling can fail (stop the API and press Cancel). Catch the error in `App` and show it in a `notice notice-error` above the appointment list.
5. Add a clock to the footer that shows the current time and updates every second. Use `setInterval` in an effect, with a cleanup that calls `clearInterval`.
6. Replace the `ignore` flag in the doctors effect with an `AbortController`: pass `signal` to `fetch` through the client, call `controller.abort()` in the cleanup, and don't treat an abort as an error.

**Challenge**

7. See the 409 for yourself. Open the app in **two browser tabs**. In both, open Dr. Asha Rao's slot picker and choose 11:00, and fill in the form in both. Submit in the first tab, then in the second. What does the second tab show? Why did the second tab still offer 11:00, and how could it find out sooner?

??? success "Solutions (click to expand)"

    **2.**

    ```{ .jsx .no-run }
    useEffect(() => {
      document.title =
        query.trim() !== "" && status === "ready"
          ? `KSR Care · ${doctors.length} doctors found`
          : "KSR Care";
    }, [query, status, doctors.length]);
    ```

    **3.** It logs after the first render, and after each render in which `query` or `speciality` changed (twice each time in development). Saving a doctor or opening a slot picker re-renders `App` but doesn't log, because neither dependency changed.

    **4.**

    ```{ .jsx .no-run }
    const [cancelError, setCancelError] = useState("");

    async function handleCancel(appointmentId) {
      setCancelError("");
      try {
        await cancelAppointment(appointmentId);
        setAppointments((current) => current.filter((appointment) => appointment.id !== appointmentId));
      } catch (error) {
        setCancelError(error.message);
      }
    }

    {cancelError && <p className="notice notice-error" role="alert">{cancelError}</p>}
    ```

    **5.**

    ```{ .jsx .no-run }
    function Clock() {
      const [now, setNow] = useState(() => new Date());

      useEffect(() => {
        const timerId = setInterval(() => setNow(new Date()), 1000);
        return () => clearInterval(timerId);
      }, []);

      return <span>{now.toLocaleTimeString("en-IN")}</span>;
    }
    ```

    **6.** In the client: `export function getDoctors({ query = "", speciality = "All", signal } = {})` and `return request(`/doctors?${params}`, { signal });`. In `request`, rethrow aborts before the "can't reach" message: `catch (error) { if (error.name === "AbortError") throw error; ... }`.

    ```{ .jsx .no-run }
    useEffect(() => {
      const controller = new AbortController();

      async function loadDoctors() {
        setStatus("loading");
        try {
          const data = await getDoctors({ query, speciality, signal: controller.signal });
          setDoctors(data);
          setStatus("ready");
        } catch (error) {
          if (error.name !== "AbortError") {
            setErrorMessage(error.message);
            setStatus("error");
          }
        }
      }

      loadDoctors();
      return () => controller.abort();
    }, [query, speciality]);
    ```

    **7.** The second tab shows "That slot was just booked. Please pick another time." above the buttons. It offered 11:00 because it loaded the appointments once, at start-up, and has no way of knowing about the other tab's booking. It could reload the appointments regularly (polling), or when the tab regains focus, or the server could push changes over a WebSocket. Whatever the frontend does, the server's check is what actually prevents the double booking.

!!! note "Mini Assignment"
    Give your `my-clinic` project a mock API. Copy `api/server.js`, change it to serve your services and accept enquiries (GET list, POST, DELETE), and write a `src/api/client.js`. Load the services in an effect with loading, error and empty states, filter them on the server with a query parameter, post enquiries from the form's submit handler with a submitting state, and show server error messages in the form.

## Interview Questions

!!! interview "1. What is `useEffect` used for?"
    Running side effects after render: synchronising a component with something outside React, such as the network, the document title, timers, storage or subscriptions. It keeps that code out of the render calculation.

!!! interview "2. Explain the dependency array."
    It lists the reactive values the effect uses. React re-runs the effect after a render only if one of them changed. An empty array runs the effect once after the first render; no array runs it after every render. Every prop, state or derived value used inside must be listed.

!!! interview "3. What is a cleanup function, and when does it run?"
    The function an effect returns. React calls it before re-running the effect with new dependencies, and when the component unmounts. It stops or undoes what the effect started: clearing timers, removing listeners, cancelling or ignoring requests.

!!! interview "4. Why does an effect run twice in development?"
    `StrictMode` mounts each component, runs its effects, runs their cleanups and runs the effects again, to reveal effects that lack proper cleanup. It happens only in development builds.

!!! interview "5. What is a race condition in data fetching, and how do you prevent it?"
    When several requests are in flight and an older one resolves after a newer one, overwriting fresh data with stale data. Prevent it in the cleanup: set an `ignore` flag that the stale request checks before setting state, or abort the request with `AbortController`.

!!! interview "6. Should a POST request go in `useEffect`?"
    No. It's caused by a user action, so it belongs in the event handler. Effects are for synchronising with what's on screen; they can re-run, which would duplicate the request.

!!! interview "7. Can you make the `useEffect` callback `async`?"
    Not directly: an async function returns a promise, but React expects nothing or a cleanup function. Declare an async function inside the effect and call it, or use `.then`.

!!! interview "Scenario: a page keeps sending the same request in an endless loop. What are the likely causes?"
    A fetch in the component body; an effect with no dependency array that sets state; or a dependency that is a new object, array or function on every render, so React thinks it changed each time. Move the fetch into an effect, add the array, and depend on primitive values.

## Summary

| Task | Code |
|------|------|
| Run after render | `useEffect(() => { ... }, [deps]);` |
| Run once | `useEffect(() => { ... }, []);` |
| Dependencies | Every value from the component that the effect uses |
| Fetch in an effect | An async function defined inside, then called |
| Request states | `status`: `"loading"`, `"ready"`, `"error"`, plus an empty state |
| Avoid stale answers | `let ignore = false;` and `return () => { ignore = true; };` |
| Cleanup | Runs before the next run of the effect, and on unmount |
| Twice in development | `StrictMode` testing your cleanup |
| Change data | POST or DELETE in the **event handler**, then update state |
| While submitting | `isSubmitting` disables the button; `submitError` shows the server's message |
| No effect needed | For calculated values and for responding to events |

Stuck? Download the [finished project for this lesson](../../assets/frontend/react/ksr-care-lesson-08.zip).

**Next lesson:** [Custom Hooks](09-custom-hooks.md), where the fetching logic moves out of `App` into reusable hooks, search stops sending a request per letter, and saved doctors survive a reload.
