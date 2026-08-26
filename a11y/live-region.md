# ARIA live regions

Use live regions to announce dynamic content to screen readers without stealing focus.

## Basic usage

```html
<p aria-live="polite">3 results found.</p>
```

## When to use

- `aria-live="polite"` for updates triggered by user actions (search results, notifications)
- `aria-live="assertive"` for urgent, time-sensitive updates (validation errors, save failures)
- `role="status"` maps to `aria-live="polite"` and is often preferred
- `role="alert"` maps to `aria-live="assertive"` and announces immediately

## Gotchas

- Don't render empty live regions on initial load; inject content later.
- Use `aria-atomic="true"` when the entire region should be read as a whole.
- Avoid using too many live regions; screen readers may queue announcements.
