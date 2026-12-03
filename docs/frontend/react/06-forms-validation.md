---
lesson: true
category: React
short: Forms
description: Forms in React - controlled inputs with value and onChange, one state object for many fields, updating an object in state without mutating it, text inputs, number inputs, select, textarea and checkbox, handling submit with preventDefault, validating with a plain function, showing accessible error messages, unique ids with useId, and the KSR Care patient details form.
---

# Forms & Validation

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Build a **controlled input** with `value` and `onChange`
    - Keep a whole form in **one state object**, and update it **without mutating** it
    - Handle text, number, `select`, `textarea` and checkbox fields with **one** change handler
    - Handle **submit** and **validate** the form with a plain function
    - Show **accessible error messages** next to each field

**Prerequisites:** [State & Events](05-state-events.md), and HTML [Forms](../html/03-forms.md).

!!! tip "Joining here?"
    Download the [project as lesson 5 left it](../../assets/frontend/react/ksr-care-lesson-05.zip), unzip it, and run `npm install` and then `npm run dev` inside the `ksr-care` folder.

!!! note "Started before this lesson was published?"
    The stylesheet was extended for forms and pages. If your form looks unstyled, download [ksr-care.css](../../assets/frontend/react/ksr-care.css) again and replace the content of `src/index.css`.

## The Problem: Who Is the Appointment For?

In lesson 5, the patient picks a time and presses Confirm. The app answers "Request sent", but it never asked **who** the patient is. A clinic needs a name, a phone number and an age before it can hold a slot.

That means a form. Forms raise three questions that this lesson answers:

1. Where do the typed values live?
2. How do we check them before accepting the form?
3. How do we tell the user what's wrong?

## Controlled Inputs

In plain HTML, an input keeps its own value, and you read it when you need it (`input.value`). In React, we usually turn that around: **state holds the value**, and the input only displays it. This is called a **controlled input**.

### Example 1: One input

Try this in a playground file, rendered from `App.jsx` as you did with the counter:

```{ .jsx .no-run title="src/playground/NameInput.jsx" }
import { useState } from "react";

function NameInput() {
  const [fullName, setFullName] = useState("");

  return (
    <div className="playground">
      <label htmlFor="demo-name">Full name</label>
      <input
        id="demo-name"
        type="text"
        value={fullName}
        onChange={(event) => setFullName(event.target.value)}
      />
      <p>Hello, {fullName || "stranger"}! ({fullName.length} letters)</p>
    </div>
  );
}

export default NameInput;
```

Type in the box: the greeting and the letter count update on every keystroke.

Two attributes do the work:

| Attribute | Direction | Meaning |
|-----------|-----------|---------|
| `value={fullName}` | State → input | The input shows what's in state |
| `onChange={...}` | Input → state | Every keystroke puts the new text into state |

```mermaid
flowchart LR
  A["User types 'A'"] --> B["onChange fires<br/>event.target.value is 'A'"]
  B --> C["setFullName('A')"]
  C --> D["React re-renders"]
  D --> E["The input shows value='A'"]
```

`event.target` is the input element that fired the event, and `event.target.value` is its current text, exactly as in the JavaScript module.

!!! warning "`value` without `onChange` freezes the input"
    Remove the `onChange` line and try to type. Nothing appears, and the Console warns: *You provided a `value` prop to a form field without an `onChange` handler*. State never changes, so React keeps showing the same value. A controlled input always needs both.

!!! example "Real-life analogy: the receptionist fills the form"
    At some clinics you fill in a paper form yourself, and reception reads it afterwards (the HTML way). At others, you tell the receptionist each detail, they type it into the system, and the screen facing you shows what the system holds (the controlled way). The system always knows the current value, so it can check it, format it or reject it immediately.

Because state always has the current value, you can use it **while the user types**: show a character count, enable a button, filter a list.

### Example 2: Several fields, one state object

A form with six fields could use six `useState` calls and six handlers. It's tidier to keep the form in **one object**:

```{ .jsx .no-run }
const [values, setValues] = useState({ fullName: "", phone: "" });
```

Now the question is how to change **one property** of an object in state.

## Updating an Object in State

This is the most important rule in the lesson:

!!! warning "Never change a state object. Replace it with a new one."
    ```{ .jsx .no-run }
    values.fullName = "Asha";      // ✗ mutation: React doesn't notice, the screen doesn't update
    setValues(values);             // ✗ still the same object, so React sees "no change"

    setValues({ ...values, fullName: "Asha" });   // ✓ a new object with one property changed
    ```

React decides whether state changed by asking "is this the **same object** as before?". If you change a property inside the existing object, it's still the same object, so React skips the re-render.

The spread syntax builds a **new** object: `...values` copies every property, and `fullName: "Asha"` then overrides one.

### One handler for every field

Give each input a `name` attribute that matches its property in the state object. One handler can then update any field, using a **computed property name** (`[name]`):

```{ .jsx .no-run }
function handleChange(event) {
  const { name, value } = event.target;
  setValues({ ...values, [name]: value });
}

<input name="fullName" value={values.fullName} onChange={handleChange} />
<input name="phone" value={values.phone} onChange={handleChange} />
```

When the user types in the phone box, `name` is `"phone"`, so `[name]: value` means `phone: value`.

## Every Kind of Field

The same idea covers every form control. Two differ slightly.

| Control | Controlled with | Notes |
|---------|-----------------|-------|
| `<input type="text">`, `tel`, `email` | `value` + `onChange` | |
| `<input type="number">` | `value` + `onChange` | `event.target.value` is still a **string**: `"34"` |
| `<textarea>` | `value` + `onChange` | In JSX it's self-closing with a `value`, not text between tags |
| `<select>` | `value` on the `<select>` + `onChange` | No `selected` attribute on the options |
| `<input type="checkbox">` | **`checked`** + `onChange` | Read `event.target.checked` (a boolean), not `value` |

The checkbox needs one extra line in the handler:

```{ .jsx .no-run }
function handleChange(event) {
  const { name, type, value, checked } = event.target;
  setValues({ ...values, [name]: type === "checkbox" ? checked : value });
}
```

## Handling Submit

Put the handler on the **`<form>`**, not on the button. Then the form also submits when the user presses ++enter++ in a field.

```{ .jsx .no-run }
function handleSubmit(event) {
  event.preventDefault();          // stop the browser reloading the page
  console.log(values);
}

<form onSubmit={handleSubmit}>
  ...
  <button type="submit">Book</button>
</form>
```

`event.preventDefault()` is essential. Without it, the browser does what forms have always done: sends the data to the server and loads a new page, which restarts your React app and loses all its state.

## Validation

Validation answers "is this form acceptable, and if not, what's wrong?". Keep it in a **plain function**, outside any component: it takes the values and returns an object with one message per invalid field. An empty object means the form is valid.

```js title="src/utils/validate.js"
// Returns an object with one message per invalid field. An empty object means the form is valid.
export function validateBooking(values) {
  const errors = {};

  if (values.fullName.trim().length < 3) {
    errors.fullName = "Enter the patient's full name (at least 3 letters).";
  }

  if (!/^[6-9]\d{9}$/.test(values.phone)) {
    errors.phone = "Enter a 10-digit mobile number.";
  }

  const age = Number(values.age);
  if (values.age === "" || !Number.isInteger(age) || age < 1 || age > 120) {
    errors.age = "Enter an age between 1 and 120.";
  }

  if (!values.consent) {
    errors.consent = "Please confirm the details before booking.";
  }

  return errors;
}
```

| Check | Meaning |
|-------|---------|
| `values.fullName.trim().length < 3` | Spaces alone don't count as a name |
| `/^[6-9]\d{9}$/` | Starts with 6, 7, 8 or 9, followed by exactly 9 more digits: an Indian mobile number |
| `Number(values.age)` | The input gives a string; convert before comparing |
| `!values.consent` | The checkbox must be ticked |

A plain function has two advantages: it has no React in it, so it's easy to test, and the same rules can be reused by another form.

### Errors are calculated, not stored

Should `errors` be state? Apply the test from lesson 5: can it be calculated from something else? Yes, from `values`. So it's **not** state:

```{ .jsx .no-run }
const errors = validateBooking(values);     // recalculated on every render
```

One refinement: showing "Enter a 10-digit mobile number" before the user has typed anything is rude. So we remember one fact in state, **whether the user has tried to submit**, and only show errors after that:

```{ .jsx .no-run }
const [wasSubmitted, setWasSubmitted] = useState(false);
const errors = wasSubmitted ? validateBooking(values) : {};
```

After the first submit attempt, the errors are recalculated on every keystroke, so each message disappears the moment its field becomes valid.

!!! note "Why `noValidate` on the form?"
    Browsers have their own validation bubbles for `required`, `min` and so on. They look different in every browser and can't be styled. `noValidate` switches them off so that our messages are the only ones.

!!! warning "The server must validate too"
    Validation in the browser is for the user's convenience. Anyone can send a request to your API without using your form. The backend must check everything again, which is exactly what Pydantic or Bean Validation does on the server.

## Accessible Fields

Every field needs a label, and every error must be connected to its field so that screen readers announce it. Each field repeats the same structure, so make it a component:

```jsx title="src/components/Field.jsx"
function Field({ label, htmlFor, error, children }) {
  return (
    <div className="field">
      <label htmlFor={htmlFor}>{label}</label>
      {children}
      {error && (
        <p className="field-error" id={`${htmlFor}-error`}>
          {error}
        </p>
      )}
    </div>
  );
}

export default Field;
```

It uses only things you know: props, `children` for the input itself, and `&&` to show the error when there is one.

On the input, two attributes tell assistive technology about the error:

| Attribute | Meaning |
|-----------|---------|
| `aria-invalid={Boolean(errors.phone)}` | "This field has a problem" (the stylesheet also uses it for the red border) |
| `aria-describedby="...-error"` | "Read the element with this id as the field's description" |

### Unique ids with `useId`

A label is connected to its input by an **id** (`htmlFor` on the label, `id` on the input). An id must be unique on the page. But two doctor cards can have their forms open at the same time, and then there would be two inputs with `id="fullName"`.

The **`useId`** hook gives each component instance its own unique prefix:

```{ .jsx .no-run }
const id = useId();                       // a unique string React generates, different for every form

<label htmlFor={`${id}-phone`}>Mobile number</label>
<input id={`${id}-phone`} name="phone" ... />
```

## The Booking Form

Now the complete component. Read it top to bottom; every part was explained above.

```jsx title="src/components/BookingForm.jsx"
import { useId, useState } from "react";
import Field from "./Field.jsx";
import { validateBooking } from "../utils/validate.js";

const initialValues = {
  fullName: "",
  phone: "",
  age: "",
  visitType: "first",
  reason: "",
  consent: false,
};

const MAX_REASON = 200;

function BookingForm({ doctorName, slot, onCancel }) {
  const [values, setValues] = useState(initialValues);
  const [wasSubmitted, setWasSubmitted] = useState(false);
  const [isBooked, setIsBooked] = useState(false);
  const id = useId();

  const errors = wasSubmitted ? validateBooking(values) : {};

  function handleChange(event) {
    const { name, type, value, checked } = event.target;
    setValues({ ...values, [name]: type === "checkbox" ? checked : value });
  }

  function handleSubmit(event) {
    event.preventDefault();
    setWasSubmitted(true);

    const problems = validateBooking(values);
    if (Object.keys(problems).length > 0) {
      return;
    }

    setIsBooked(true);
  }

  if (isBooked) {
    return (
      <div className="slot-picker">
        <p className="notice" role="status">
          Booked: {values.fullName.trim()} with {doctorName} at {slot}
        </p>
      </div>
    );
  }

  return (
    <form className="booking-form" onSubmit={handleSubmit} noValidate>
      <h4>Patient details for {slot}</h4>

      <Field label="Full name" htmlFor={`${id}-fullName`} error={errors.fullName}>
        <input
          id={`${id}-fullName`}
          name="fullName"
          type="text"
          autoComplete="name"
          value={values.fullName}
          onChange={handleChange}
          aria-invalid={Boolean(errors.fullName)}
          aria-describedby={errors.fullName ? `${id}-fullName-error` : undefined}
        />
      </Field>

      <Field label="Mobile number" htmlFor={`${id}-phone`} error={errors.phone}>
        <input
          id={`${id}-phone`}
          name="phone"
          type="tel"
          inputMode="numeric"
          autoComplete="tel"
          value={values.phone}
          onChange={handleChange}
          aria-invalid={Boolean(errors.phone)}
          aria-describedby={errors.phone ? `${id}-phone-error` : undefined}
        />
      </Field>

      <Field label="Age" htmlFor={`${id}-age`} error={errors.age}>
        <input
          id={`${id}-age`}
          name="age"
          type="number"
          min="1"
          max="120"
          value={values.age}
          onChange={handleChange}
          aria-invalid={Boolean(errors.age)}
          aria-describedby={errors.age ? `${id}-age-error` : undefined}
        />
      </Field>

      <Field label="Visit type" htmlFor={`${id}-visitType`}>
        <select id={`${id}-visitType`} name="visitType" value={values.visitType} onChange={handleChange}>
          <option value="first">First visit</option>
          <option value="follow-up">Follow-up</option>
        </select>
      </Field>

      <Field label="Reason for visit (optional)" htmlFor={`${id}-reason`}>
        <textarea
          id={`${id}-reason`}
          name="reason"
          rows="2"
          maxLength={MAX_REASON}
          value={values.reason}
          onChange={handleChange}
        />
        <p className="field-hint">{MAX_REASON - values.reason.length} characters left</p>
      </Field>

      <div className="field">
        <label className="checkbox-row">
          <input
            name="consent"
            type="checkbox"
            checked={values.consent}
            onChange={handleChange}
            aria-invalid={Boolean(errors.consent)}
          />
          I confirm these details are correct.
        </label>
        {errors.consent && <p className="field-error">{errors.consent}</p>}
      </div>

      <div className="form-actions">
        <button type="submit" className="btn btn-primary">
          Book {slot}
        </button>
        <button type="button" className="btn btn-outline" onClick={onCancel}>
          Back
        </button>
      </div>
    </form>
  );
}

export default BookingForm;
```

Points to notice:

- `initialValues` sits above the component: it's the same for every form and never changes.
- `handleSubmit` calls `validateBooking(values)` itself instead of using `errors`. Remember lesson 5: `wasSubmitted` doesn't become `true` until the **next** render, so `errors` is still `{}` inside this handler.
- "200 characters left" is calculated from `values.reason.length`. No extra state.
- The **Back** button has `type="button"`. Inside a form, a button without a type is a submit button.
- `onCancel` is a function prop: the form reports "the user wants to go back", and the parent decides what that means.

### Connect it to the slot picker

`SlotPicker` used to finish with a "Request sent" message. Now its button opens the form. Rename the state from `isConfirmed` to `isFormOpen`, and render `BookingForm` in the early return:

```jsx title="src/components/SlotPicker.jsx" hl_lines="2 6 8 9 10 11 12 13 14 15 16 39 41"
import { useState } from "react";
import BookingForm from "./BookingForm.jsx";

function SlotPicker({ doctorName, slots, bookedSlots }) {
  const [selectedSlot, setSelectedSlot] = useState(null);
  const [isFormOpen, setIsFormOpen] = useState(false);

  if (isFormOpen) {
    return (
      <BookingForm
        doctorName={doctorName}
        slot={selectedSlot}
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
        onClick={() => setIsFormOpen(true)}
      >
        {selectedSlot ? `Continue with ${selectedSlot}` : "Select a time"}
      </button>
    </div>
  );
}

export default SlotPicker;
```

Pressing **Back** in the form calls `onCancel`, which sets `isFormOpen` to `false`. The slot list returns with 10:30 still selected, because `selectedSlot` lives in `SlotPicker` and was never touched.

### Try it

Choose **Cardiologist**, press **Book appointment** on Dr. Asha Rao, pick **10:30** and press **Continue with 10:30**. Then press **Book 10:30** without filling anything in:

![The patient details form with four red error messages under the empty fields](../../assets/frontend/react/06-errors.png){ .ksr-shot data-page="/" data-width="1100" data-clip=".doctor-card:nth-child(1)" data-actions="click:text=Cardiologist | click:.doctor-card:nth-child(1) .btn-primary | click:.doctor-card:nth-child(1) .slot:nth-child(3) | click:.slot-picker .btn-primary | click:button[type=submit]" }

Now type a name. The moment it has three letters, its error disappears, with no code written to hide it. Fill in the rest (a mobile number such as 9876500001, an age, tick the box) and submit:

![The form replaced by a green message: Booked: Asha Reddy with Dr. Asha Rao at 10:30](../../assets/frontend/react/06-booked.png){ .ksr-shot data-page="/" data-width="1100" data-clip=".doctor-card:nth-child(1)" }

!!! warning "The booking isn't kept anywhere"
    The message appears, but the header doesn't count the appointment, there's no "My appointments" list, and 10:30 is still free if you close and reopen the card. The booking lives only inside this one form. The next lesson moves it to where the whole app can see it.

!!! realworld "In Real Projects"
    - Large forms usually use a library such as **React Hook Form**, often with a schema validator such as **Zod**. They do what you built here (values, errors, submit state) with less code and fewer re-renders. Learn the manual way first; interviews ask about it.
    - **Uncontrolled inputs** leave the value in the DOM and read it on submit, with `new FormData(event.target)` or a ref. They suit simple forms where nothing reacts while typing. React 19 also lets a form call a function through its `action` prop.
    - Error messages come from two places: the browser-side rules, and the **server's response** (for example "this slot was just taken"). You'll handle the second kind when the form talks to an API.

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| `value` without `onChange` | Can't type; Console warning about a read-only field | Add `onChange`, or use `defaultValue` |
| `values.phone = "..."` then `setValues(values)` | The screen doesn't update | `setValues({ ...values, phone: "..." })` |
| `setValues({ phone: value })` | Every other field becomes `undefined` | Spread first: `{ ...values, phone: value }` |
| Missing `event.preventDefault()` | The page reloads on submit and state is lost | Call it first in the submit handler |
| `value={values.consent}` on a checkbox | The box doesn't tick | `checked={values.consent}` and `event.target.checked` |
| `useState()` with no initial value for an input | Warning: *changing an uncontrolled input to be controlled* | Start with `""`, never `undefined` |
| Comparing the age as a string | `"9" > "10"` is `true` | `Number(values.age)` |
| `onClick` on the submit button instead of `onSubmit` on the form | ++enter++ doesn't submit | `<form onSubmit={handleSubmit}>` |
| A button inside a form with no `type` | It submits the form unexpectedly | `type="button"` |
| `name` attribute doesn't match the state property | Typing creates a new, unused property | Keep `name="phone"` and `values.phone` identical |
| `for="..."` in JSX | Console warning; label not linked | `htmlFor` |

## Practice Exercises

**Easy**

1. Add an "Email (optional)" field. It needs a property in `initialValues`, a `Field` and an input. No validation yet.
2. Add a third visit type, "Report review", to the select.
3. Change the name rule so that names must have at least two words.

**Medium**

4. Validate the email: if it isn't empty, it must contain `@` and a dot after it.
5. Add a "Gender" choice with three radio buttons sharing `name="gender"`. Each uses `checked={values.gender === "female"}` and a `value`. It should work with the existing `handleChange`.
6. Add a "Clear" button that resets every field and hides the errors.

**Challenge**

7. Show errors per field only after the user has **left** that field (the `onBlur` event), instead of after the first submit. Keep a `touched` object in state, for example `{ phone: true }`, and show a field's error when it's touched **or** the form was submitted.

??? success "Solutions (click to expand)"

    **1.** Add `email: ""` to `initialValues`, then:

    ```{ .jsx .no-run }
    <Field label="Email (optional)" htmlFor={`${id}-email`} error={errors.email}>
      <input
        id={`${id}-email`}
        name="email"
        type="email"
        autoComplete="email"
        value={values.email}
        onChange={handleChange}
      />
    </Field>
    ```

    **3.**

    ```{ .js .no-run }
    if (values.fullName.trim().split(/\s+/).length < 2) {
      errors.fullName = "Enter the first name and the surname.";
    }
    ```

    **4.**

    ```{ .js .no-run }
    if (values.email !== "" && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
      errors.email = "Enter a valid email address.";
    }
    ```

    **5.** Add `gender: ""` to `initialValues`. A radio's `type` is `"radio"`, so `handleChange` stores its `value`:

    ```{ .jsx .no-run }
    {["female", "male", "other"].map((option) => (
      <label key={option} className="checkbox-row">
        <input
          type="radio"
          name="gender"
          value={option}
          checked={values.gender === option}
          onChange={handleChange}
        />
        {option}
      </label>
    ))}
    ```

    **6.**

    ```{ .jsx .no-run }
    function handleClear() {
      setValues(initialValues);
      setWasSubmitted(false);
    }

    <button type="button" className="btn btn-outline" onClick={handleClear}>Clear</button>
    ```

    **7.**

    ```{ .jsx .no-run }
    const [touched, setTouched] = useState({});

    function handleBlur(event) {
      setTouched({ ...touched, [event.target.name]: true });
    }

    const allErrors = validateBooking(values);
    const visibleError = (name) => (wasSubmitted || touched[name] ? allErrors[name] : undefined);

    <Field label="Mobile number" htmlFor={`${id}-phone`} error={visibleError("phone")}>
      <input name="phone" onBlur={handleBlur} ... />
    </Field>
    ```

!!! note "Mini Assignment"
    In your `my-clinic` project, build an "Enquiry" form: name, phone, a select for the service, a message textarea with a character counter, and a consent checkbox. Use one state object, one change handler, a separate `validate` function, errors shown after the first submit, and a success message. Check it with the keyboard only: ++tab++ through the fields and submit with ++enter++.

## Interview Questions

!!! interview "1. What is a controlled component?"
    A form element whose value comes from React state through the `value` (or `checked`) prop, and whose changes go back to state through `onChange`. State is the single source of truth, so the value can be validated or transformed on every change.

!!! interview "2. What is the difference between controlled and uncontrolled components?"
    A controlled input's value lives in React state. An uncontrolled input keeps its value in the DOM; you read it when needed, through a ref or `FormData`, and set a starting value with `defaultValue`. Controlled inputs suit forms that react while typing; uncontrolled ones are simpler for basic forms.

!!! interview "3. Why must you not mutate state directly?"
    React compares the previous and the new state by reference. A mutated object is the same reference, so React assumes nothing changed and skips the re-render. Mutation also breaks features that rely on comparing old and new values. Create a new object or array instead.

!!! interview "4. How do you handle many inputs with one handler?"
    Give each input a `name` matching its key in the state object, and write `setValues({ ...values, [event.target.name]: event.target.value })`. For checkboxes, use `event.target.checked` instead of `value`.

!!! interview "5. Why call `event.preventDefault()` in a submit handler?"
    A form's default behaviour is to send a request and load a new page. In a single-page app that would reload the app and lose its state. `preventDefault` cancels it so that JavaScript can validate and send the data itself.

!!! interview "6. Should validation errors be stored in state?"
    Usually not: errors can be derived from the current values, so calculate them during render. State is needed only for facts that can't be derived, such as whether the user has submitted or touched a field, and for errors returned by the server.

!!! interview "Scenario: a user types in an input and nothing appears. What do you check?"
    Whether the input has a `value` prop without a working `onChange`: a missing handler, a handler that doesn't call the setter, a `name` that doesn't match the state key, or a handler that mutates the state object instead of replacing it.

## Summary

| Task | Code |
|------|------|
| Controlled input | `<input value={values.phone} onChange={handleChange} />` |
| Form state | `const [values, setValues] = useState({ fullName: "", phone: "" });` |
| Update one field | `setValues({ ...values, [name]: value })` |
| Checkbox | `checked={values.consent}` and `event.target.checked` |
| Select | `<select value={values.visitType} onChange={handleChange}>` |
| Submit | `<form onSubmit={handleSubmit}>` with `event.preventDefault()` |
| Validate | A plain function: values in, `errors` object out |
| Errors | Calculated during render, shown after the first submit |
| Unique ids | `const id = useId();` |
| Accessibility | `label htmlFor`, `aria-invalid`, `aria-describedby` |

Stuck? Download the [finished project for this lesson](../../assets/frontend/react/ksr-care-lesson-06.zip).

**Next lesson:** [Thinking in React](07-thinking-in-react.md), where bookings and saved doctors move up so that the whole app can use them.
