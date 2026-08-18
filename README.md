# Client Scoping Questionnaire — AI Security System

A single-page, client-facing scoping questionnaire for the AI security camera project.
Branded to **Smart AI Solutions**. Hosted free on GitHub Pages, results emailed via
FormSubmit — no server, no build step, no dependencies.

**Live:** https://loxlyatkinson.github.io/client-scoping-questionnaire/

## Files

| File | Purpose |
|---|---|
| `index.html` | The questionnaire — 73 questions across 11 sections, entirely self-contained |
| `thanks.html` | Confirmation page the client lands on after submitting |

## How results reach you

The form POSTs to **FormSubmit.co**, which relays the answers to `loxly@lbtec.co.za`
as a formatted table, then redirects the client to `thanks.html`.

### ⚠️ One-time activation required

FormSubmit will **not** deliver anything until the address is activated:

1. Submit the form once yourself with any answers.
2. FormSubmit emails `loxly@lbtec.co.za` asking to confirm.
3. Click the link in that email.
4. Every submission from then on arrives automatically.

**Do this before sending the link to the client.** Skipping it means the client's
answers vanish silently — they see the thank-you page, you receive nothing.

### Optional: hide the email address

The address currently sits in the page source, where scrapers can find it. After
activation, FormSubmit gives you a hashed alias. Swap the form action to:

```html
<form action="https://formsubmit.co/YOUR_HASH_HERE" method="POST">
```

Same behaviour, address no longer public.

## Design decisions

- **Only name and email are required.** Every other field is optional. A half-completed
  form returned beats a complete one abandoned at question 40.
- **"Don't know" is offered wherever it is a real answer** — it is more useful than a blank,
  because it tells us what to go and find out.
- **Answers autosave to `localStorage`** as the client types, so closing the tab loses
  nothing. Cleared automatically on successful submit.
- **Progress counter** shows answered-of-total, which measurably improves completion.
- **Blocker vs Shapes-cost tags** tell the client which sections actually gate the build.
- **Field names are prefixed** (`A1`, `B9`, `F33`…) so the emailed table arrives in
  questionnaire order rather than alphabetically scrambled.
- **Light and dark themes**, following system preference with a manual toggle.
- `noindex, nofollow` — this is a client document, not marketing.

## Editing questions

Everything is plain HTML in `index.html`. To add a question, copy an existing `.q` block
and keep the `name` prefix convention so the email stays ordered. No build, no deploy
step — commit and GitHub Pages republishes within a minute.

## Reusing for another client

Change these four things:

1. `<title>` and the `<h1>`
2. The `_subject` hidden field
3. The section content
4. `_next` if the repo name changes

---

© 2026 Smart AI Solutions
