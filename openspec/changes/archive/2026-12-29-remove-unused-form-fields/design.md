# Design

## Decisions

1. **The field `side_url` goes, the value `side_url` stays.** They share a name but not a source: `contact-form.ts` sets the value from `window.location.href`, and `public/sideform.php` stores it.
2. **The parity test skips `input.Hidden`.** The old page has eight such fields and the new page one, the trap field, which was already skipped. Visible fields are still compared one by one.

## Deliberate differences from the live site

- `/contact/` has no fields `urlAjax` and `side_url`. They were hidden, so nothing changes on screen.
