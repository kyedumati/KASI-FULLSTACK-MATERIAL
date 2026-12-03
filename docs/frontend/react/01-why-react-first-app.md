---
lesson: true
category: React
short: First App
description: What React is and the problem it solves, the JavaScript you need before starting, creating a React project with Vite, a tour of every file in the project, how index.html, main.jsx and App.jsx put a component on the screen, the dev server and hot reload, and the first screen of the KSR Care doctor appointment app.
---

# Why React & Your First App

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Explain what **React** is and what problem it solves
    - Check that you know enough JavaScript to start
    - Create a React project with **Vite** and run it in the browser
    - Say what every file in the project is for
    - Trace how `index.html`, `main.jsx` and `App.jsx` put your first **component** on the screen

**Prerequisites:** the [JavaScript module](../javascript/01-introduction-variables-data-types.md), or the same knowledge from elsewhere. The [self-check](#do-you-know-enough-javascript) below tells you in two minutes whether you're ready.

## What You'll Build: KSR Care

Across this module you'll build **KSR Care**, a doctor appointment app: patients search for a doctor, pick a time slot and book it; doctors see their schedule for the day; an admin manages the list of doctors.

Each lesson adds one idea to the same project:

| Lesson | You learn | KSR Care gets |
|--------|-----------|---------------|
| 1 (this one) | Setting up a React project | A running app with one heading |
| 2 | JSX and components | A header, a hero banner, a doctor card, a footer |
| 3 | Props | Cards that show different doctors |
| 4 | Lists and conditions | The full list of doctors from data |
| 5 | State and events | A speciality filter, a save button and a slot picker |

Lessons 6 to 10 add a booking form, shared state, data from an API, custom hooks and pages with a router. Login and roles follow.

!!! tip "You can join at any lesson"
    Every lesson starts with a download of the project **exactly as the previous lesson left it**. If you skip a lesson, or your code stops working, download that lesson's starting project and continue from there.

## The Problem React Solves

In plain JavaScript, **you** update the page. Here is a "Save doctor" button that also shows how many doctors are saved:

```{ .js .no-run }
let savedCount = 0;
const button = document.querySelector("#save");
const counter = document.querySelector("#saved-count");

button.addEventListener("click", () => {
  savedCount = savedCount + 1;              // 1. change the data
  counter.textContent = savedCount;         // 2. remember to update the counter
  button.textContent = "♥ Saved";           // 3. remember to update the button
  button.classList.add("is-active");        // 4. remember to update the style
});
```

Step 1 is the real work. Steps 2 to 4 are you keeping the page in sync with the data by hand. On a small page that's fine. On a real app, one piece of data appears in ten places, and every place you forget is a bug: the header says 2 saved doctors, the list shows 3.

**React removes steps 2 to 4.** You describe what the page should look like for the current data. When the data changes, React works out what to change on the page and does it.

The same button in React (don't worry about the syntax yet; you'll write this yourself in lesson 5):

```{ .jsx .no-run }
function SaveButton() {
  const [isSaved, setIsSaved] = useState(false);

  return (
    <button className={isSaved ? "is-active" : ""} onClick={() => setIsSaved(true)}>
      {isSaved ? "♥ Saved" : "♡ Save"}
    </button>
  );
}
```

There is no `querySelector` and no `textContent`. The code says: *if it's saved, show "♥ Saved"; otherwise show "♡ Save"*. React keeps the screen matching that description.

!!! example "Real-life analogy: the clinic's display board"
    A clinic's token board shows "Now serving: 14". In the old way, a staff member walks to the board and changes the number by hand each time, and sometimes forgets. In the React way, the board is connected to the reception computer: reception changes the token number, and every board in the building shows it. Staff change **the data**; the boards update themselves.

### What React is

**React** is a JavaScript library for building user interfaces. Three ideas make it up, and this module teaches them in order:

| Idea | Meaning | Lesson |
|------|---------|--------|
| **Components** | The page is built from small reusable pieces, each a JavaScript function | 2, 3 |
| **Declarative rendering** | You describe the screen for the current data; React updates the page | 4 |
| **State** | Data that changes over time; when it changes, React re-draws the affected pieces | 5 |

React is made by Meta and is used by a very large number of companies, which is why it appears in so many job descriptions.

## Do You Know Enough JavaScript?

React is JavaScript. Read this snippet. If you can say what each line does, you're ready:

```{ .js .no-run }
const doctors = [
  { id: 1, name: "Dr. Asha Rao", fee: 600, availableToday: true },
  { id: 2, name: "Dr. Meera Nair", fee: 450, availableToday: false },
];

const names = doctors.map((doctor) => doctor.name);              // 1
const available = doctors.filter((doctor) => doctor.availableToday); // 2
const { name, fee } = doctors[0];                                // 3
const label = fee > 500 ? "Premium" : "Standard";                // 4
const updated = { ...doctors[0], fee: 650 };                     // 5
export default doctors;                                          // 6
```

If a line is unclear, revise that topic first:

| Line | Topic | Lesson |
|------|-------|--------|
| 1, 2 | Arrow functions, `map`, `filter` | [Arrays & Array Methods](../javascript/04-arrays.md) |
| 3 | Destructuring | [Objects, Destructuring & JSON](../javascript/05-objects-json.md) |
| 4 | The ternary operator | [Conditions & Loops](../javascript/02-conditions-loops.md) |
| 5 | The spread operator | [Objects, Destructuring & JSON](../javascript/05-objects-json.md) |
| 6 | `import` and `export` | [Modules, Classes, Errors & Capstone](../javascript/11-modules-classes-errors-capstone.md) |

You also need basic HTML and CSS. This module gives you the stylesheet ready-made, so you won't write CSS here.

## Tools You Need

| Tool | Why | Check |
|------|-----|-------|
| **Node.js** 20.19 or newer | Runs the tools that build a React app | `node -v` |
| **npm** | Installs packages; comes with Node.js | `npm -v` |
| **VS Code** | The editor | |
| **Chrome** | The browser, with developer tools (++f12++) | |

```bash
node -v
npm -v
```

```{ .text .output }
v20.20.2
10.8.2
```

If `node` is not found, install the **LTS** version from [nodejs.org](https://nodejs.org), then close and reopen the terminal.

!!! note "Node.js is not your backend here"
    Node.js runs on **your computer** to build and serve the project while you write it. Your React code still runs in the **browser**. Your backend can be FastAPI, Django or Spring Boot.

## Create the Project with Vite

A browser cannot run React code as you write it (you'll see why in lesson 2). A **build tool** converts your code into plain JavaScript the browser understands. The standard one today is **Vite** (pronounced "veet").

Open a terminal in the folder where you keep your projects, and run:

```bash
npm create vite@latest ksr-care -- --template react
```

```{ .text .output }
> npx
> cva ksr-care --template react

create-vite v9.4.0

│
◇  Scaffolding project in /Users/you/projects/ksr-care...
│
└  Done. Now run:

  cd ksr-care
  npm install
  npm run dev
```

| Part of the command | Meaning |
|---------------------|---------|
| `npm create vite@latest` | Download and run the latest Vite project creator |
| `ksr-care` | The name of the new folder |
| `--template react` | Start from the React template (JavaScript, not TypeScript) |

If npm asks "Ok to proceed?", type `y` and press ++enter++.

Now do what the output says:

```bash
cd ksr-care
npm install
npm run dev
```

```{ .text .output }
  VITE v8.4.1  ready in 98 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

- `npm install` reads `package.json` and downloads React and Vite into a `node_modules` folder. You run it **once** per project (and again whenever `package.json` changes).
- `npm run dev` starts the **development server**. Leave this terminal open while you work. ++ctrl+c++ stops it.

Open **http://localhost:5173/** in Chrome. You'll see Vite's starter page with a counter button. The project works. Next, we'll understand it and replace the starter page with our own.

Open the `ksr-care` folder in VS Code (**File → Open Folder**).

## A Tour of the Project

```text
ksr-care/
├── node_modules/        ← downloaded packages (never edit, never commit)
├── public/
│   └── favicon.svg      ← files copied to the site as they are
├── src/                 ← YOUR code lives here
│   ├── assets/          ← starter images (we'll delete these)
│   ├── App.css          ← starter styles (we'll delete this)
│   ├── App.jsx          ← the root component
│   ├── index.css        ← global styles
│   └── main.jsx         ← the entry point: starts React
├── .gitignore           ← tells Git to skip node_modules and dist
├── index.html           ← the one HTML page
├── package.json         ← project name, scripts and dependencies
├── package-lock.json    ← exact versions that were installed
└── vite.config.js       ← Vite settings
```

You'll spend almost all your time in `src/`.

### package.json

```json title="package.json"
{
  "name": "ksr-care",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "oxlint",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^19.3.1",
    "react-dom": "^19.3.1"
  },
  "devDependencies": {
    "@types/react": "^19.3.0",
    "@types/react-dom": "^19.3.0",
    "@vitejs/plugin-react": "^6.3.0",
    "oxlint": "^1.94.0",
    "vite": "^8.4.0"
  }
}
```

Your version numbers may be newer. That's fine.

| Section | Meaning |
|---------|---------|
| `scripts` | Short names for commands. `npm run dev` runs `vite` |
| `dependencies` | Packages your app needs **in the browser**: `react` and `react-dom` |
| `devDependencies` | Packages needed only **while developing**: Vite and a linter |

Coming from Python? `package.json` is like `requirements.txt`, and `node_modules` is like the `.venv` folder.

| Script | When you use it |
|--------|-----------------|
| `npm run dev` | Every day, while writing code |
| `npm run build` | To create the final files for deployment (a `dist` folder) |
| `npm run preview` | To try the built files locally |
| `npm run lint` | To check your code for common mistakes |

## How a React App Starts

Three files work together. Follow the numbers.

```mermaid
flowchart LR
  A["1. index.html<br/>an empty div#root"] --> B["2. src/main.jsx<br/>finds #root, starts React"]
  B --> C["3. src/App.jsx<br/>returns what to show"]
  C --> D["The page you see"]
```

**1. `index.html` is almost empty.** It has one `<div>` and one script:

```html title="index.html" hl_lines="10 11"
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>ksr-care</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

**2. `src/main.jsx` starts React** inside that `<div>`:

```{ .jsx .no-run title="src/main.jsx" }
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

Read the last statement from the inside out: find the element with id `root`, make it a React **root**, and **render** the `App` component into it.

**3. `src/App.jsx` is the `App` component**: a function that returns what should appear on the page.

This is a **single-page application (SPA)**: the server sends one nearly empty HTML page, and JavaScript builds everything the user sees.

| Term | Meaning |
|------|---------|
| **Component** | A JavaScript function that returns what to show on screen |
| **Root** | The DOM element React controls (`<div id="root">`) |
| **Render** | React calling your components and putting the result on the page |
| **`.jsx` file** | A JavaScript file that contains HTML-like tags (lesson 2) |
| **`StrictMode`** | A development helper that warns about mistakes. It shows nothing on screen |

## Your First Component

Now replace the starter page with KSR Care. Do these five steps in order.

**Step 1. Delete the starter files you don't need:**

- the `src/assets` folder
- `src/App.css`
- `public/icons.svg`

The browser will show an error for a moment, because `App.jsx` still imports those files. Step 2 fixes it.

**Step 2. Replace everything in `src/App.jsx`** with:

```jsx title="src/App.jsx"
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

| Line | Meaning |
|------|---------|
| `function App() {` | A component is a function. Its name **starts with a capital letter** |
| `return ( ... );` | It returns what to show |
| `<main className="container">` | Looks like HTML. It's called **JSX**. Note `className`, not `class` |
| `export default App;` | Makes the component available to `main.jsx` |

**Step 3. Replace everything in `src/main.jsx`** with the same code in this course's style (double quotes and semicolons, as in the JavaScript module):

```jsx title="src/main.jsx"
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

**Step 4. Replace the stylesheet.** Download [ksr-care.css](../../assets/frontend/react/ksr-care.css) and paste its whole content into `src/index.css`, replacing what's there. It styles every screen you'll build in this module, so you can concentrate on React.

**Step 5. Change the page title** in `index.html`:

```{ .html .no-run title="index.html" }
<title>KSR Care</title>
```

Save every file and look at the browser:

![The first KSR Care screen: a heading and one line of text](../../assets/frontend/react/01-first-app.png){ .ksr-shot data-page="/" data-width="900" data-height="260" }

You didn't press reload. That's the next section.

## The Dev Server and Hot Reload

Change the paragraph in `App.jsx` and save:

```{ .jsx .no-run title="src/App.jsx" }
<p>Book a doctor's appointment in under a minute.</p>
```

The browser updates in well under a second, without a reload. This is **Hot Module Replacement (HMR)**: Vite sends only the changed file to the browser.

Now make a mistake on purpose. Delete the closing `</p>` and save. Vite shows a red overlay in the browser with the file name, the line number and the problem. Put `</p>` back, save, and the overlay disappears.

!!! tip "Read the overlay first"
    The error overlay and the browser **Console** (++f12++) tell you the file and line. Read them before changing anything else.

Change the text back to "in minutes" before you continue.

## Install React Developer Tools

Install the **React Developer Tools** extension from the Chrome Web Store. It adds two tabs to the developer tools (++f12++):

- **Components** shows your components as a tree. Right now it shows one: `App`.
- **Profiler** measures rendering speed. You'll use it much later.

You'll use the **Components** tab from lesson 3 onwards to see the data inside each component.

## How It Works Behind the Scenes

When you open `http://localhost:5173/`:

```mermaid
sequenceDiagram
  participant B as Browser
  participant V as Vite dev server
  B->>V: GET /
  V-->>B: index.html (an empty div#root)
  B->>V: GET /src/main.jsx
  V-->>B: main.jsx, converted to plain JavaScript
  B->>V: GET /src/App.jsx
  V-->>B: App.jsx, converted to plain JavaScript
  Note over B: React calls App() and builds the h1 and p inside div#root
```

Prove it to yourself: right-click the page and choose **View Page Source**. You'll see the empty `<div id="root"></div>`, with no heading. Now open **Elements** in the developer tools: the `<h1>` is inside `#root`. The source is what the server sent; the Elements tab is what React built.

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Running `npm run dev` outside the project folder | `npm error Missing script: "dev"` | `cd ksr-care` first |
| Skipping `npm install` | `vite: command not found` | Run `npm install` once |
| Opening `index.html` by double-clicking it | A blank page | Use the dev server address, `http://localhost:5173/` |
| Closing the terminal that runs the dev server | "This site can't be reached" | Run `npm run dev` again |
| Component name in lowercase (`function app`) | Nothing renders, or a warning about an unknown tag | Capital first letter: `App` |
| Forgetting `export default App;` | `does not provide an export named 'default'` | Add the export |
| `class="container"` in JSX | Console warning: `Invalid DOM property 'class'` | Use `className` |
| Editing files in `node_modules` | Changes vanish after `npm install` | Only edit `src/`, `index.html` and config files |

## Practice Exercises

**Easy**

1. Change the `<h1>` to "Welcome to KSR Care" and watch hot reload update the page.
2. Add a second paragraph under the first: "Open 8 am to 8 pm, all days."
3. Stop the dev server with ++ctrl+c++, reload the browser, and note what you see. Start the server again.

**Medium**

4. Run `npm run build`. Which new folder appears? Open it and list the files inside.
5. Use **View Page Source** and the **Elements** tab to find one thing that appears in Elements but not in the source. Explain why in one sentence.
6. In `main.jsx`, change `"root"` to `"app"` and save. Read the error in the Console. What does it tell you? Change it back.

**Challenge**

7. Create a second component in `App.jsx`, a function called `OpeningHours` that returns a `<p>` with the opening hours. Show it inside `App` by writing `<OpeningHours />` under the first paragraph. (Lesson 2 explains this fully; try it first.)

??? success "Solutions (click to expand)"

    **4.** A `dist` folder appears, containing `index.html` and an `assets` folder with one `.css` file and one `.js` file. These are the files you deploy.

    ```{ .text .no-run }
    dist/index.html                   0.45 kB │ gzip:  0.29 kB
    dist/assets/index-2TUhEyQa.css    5.17 kB │ gzip:  1.45 kB
    dist/assets/index-BlVQrEIp.js   219.15 kB │ gzip: 68.54 kB
    ```

    **5.** The `<h1>` is in Elements but not in the page source, because the server sent an empty `#root` and React created the heading in the browser.

    **6.** There is no element with id `app`, so `document.getElementById("app")` returns `null` and React reports that the target container is not a DOM element.

    **7.**

    ```{ .jsx .no-run }
    function OpeningHours() {
      return <p>Open 8 am to 8 pm, all days.</p>;
    }

    function App() {
      return (
        <main className="container">
          <h1>KSR Care</h1>
          <p>Book a doctor's appointment in minutes.</p>
          <OpeningHours />
        </main>
      );
    }

    export default App;
    ```

!!! note "Mini Assignment"
    Create a second project called `my-clinic` with Vite, clean out the starter files, and show your own clinic's name, address and opening hours from `App.jsx`. Doing the setup a second time, without the lesson open, is the point.

## Interview Questions

!!! interview "1. What is React?"
    A JavaScript library for building user interfaces from components. You describe what the UI should look like for the current data, and React updates the DOM when the data changes.

!!! interview "2. Is React a library or a framework?"
    A library: it handles the UI only. Routing, data fetching and build tooling come from other packages (React Router, Vite) or from a framework built on React, such as Next.js.

!!! interview "3. What is a single-page application?"
    An app where the server sends one HTML page and JavaScript renders every screen in the browser. Moving between screens changes the content without loading a new page from the server.

!!! interview "4. What does Vite do?"
    It's the build tool. In development it serves your files, converts JSX to JavaScript and hot-reloads changes. For production, `vite build` bundles and minifies the code into a `dist` folder.

!!! interview "5. What is the difference between `dependencies` and `devDependencies`?"
    `dependencies` are packages the running app needs, such as `react`. `devDependencies` are needed only to develop and build it, such as `vite` and the linter.

!!! interview "Scenario: a colleague clones your React project and `npm run dev` fails with `vite: command not found`. Why?"
    `node_modules` is not committed to Git, so the packages are missing on their machine. They need to run `npm install` first.

## Summary

| Task | How |
|------|-----|
| Create a project | `npm create vite@latest ksr-care -- --template react` |
| Install packages | `npm install` (once) |
| Start working | `npm run dev`, then open `http://localhost:5173/` |
| Stop the server | ++ctrl+c++ |
| Build for deployment | `npm run build` (creates `dist`) |
| Where your code goes | `src/` |
| How the app starts | `index.html` → `main.jsx` → `App.jsx` |
| A component | A function with a capital-letter name that returns JSX |

Stuck? Download the [finished project for this lesson](../../assets/frontend/react/ksr-care-lesson-01.zip), unzip it, then run `npm install` and `npm run dev` inside the folder.

**Next lesson:** [JSX & Components](02-jsx-components.md), where the single heading becomes a header, a hero banner, a doctor card and a footer.
