---
paths:
  - "client/components/**/*.js"
  - "public/**/*.html"
---
# Accessibility: the edit form and the week

- Every input and select has a visible label tied to it: `<label htmlFor="event-title">` with a matching `id`
  (explicit association is the best supported). A placeholder is not a label.
  Source: https://www.w3.org/WAI/tutorials/forms/labels/ (checked 2026-12-01)
- Button text sits inside the `<button>`.
  Source: https://www.w3.org/WAI/tutorials/forms/labels/ (checked 2026-12-01)
- A `<button>` in a form submits it unless it has `type="button"`; give every button that only runs a handler
  `type="button"`, and handle a real submit with `onSubmit` plus `preventDefault`.
  Source: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/button (checked 2026-12-01)
- After saving or deleting an event, confirm it in text; announce a message inserted without a page load through a
  live region (`role="status"`, or `role="alert"` for errors).
  Source: https://www.w3.org/WAI/tutorials/forms/notifications/ (checked 2026-12-01)
- On a failed submit, list the errors above the form, each naming the field and how to fix it; link each field to
  its message with `aria-describedby` and move focus to the first invalid field. Never use colour alone for
  invalid or valid states.
  Source: https://www.w3.org/WAI/tutorials/forms/notifications/ (checked 2026-12-01)
- Ids are unique on the page: a repeated `id="cal-day"` breaks label and ARIA references.
  Source: https://www.w3.org/WAI/tutorials/forms/labels/ (checked 2026-12-01)
