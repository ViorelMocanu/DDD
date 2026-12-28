# Design

## Decisions

1. **Campaign values are read once, when the page loads**, as today, and added to the request when the form is sent. A script that cleans the address afterwards (some tag tools do) therefore changes nothing. A missing parameter is still sent as an empty text, and the order of the keys stays the same.
2. **The six names stay in one list** (`CAMPURI_URMARIRE`) in `contact-form.ts`. It must match the list in `public/sideform.php`.
3. **The next real deploy does the server clean-up.** `rsync --delete` removes what is neither in `dist/` nor protected, so no step by hand is needed. The dry run lists the files first, as lines that start with `*deleting`.

## Deliberate differences from the live site

- `/contact/` has no fields `utm_source`, `utm_medium`, `utm_term`, `utm_content`, `utm_campaign` and `gclid`. They were hidden, so nothing changes on screen. The parity test skips them.
- `/robotfilter.htm`, `/_elderjs/` and `/resources/script.js` are not found.

## Risks

- A Tag Manager tag added later that looks for the hidden fields would find nothing. The values are in the page address, which Tag Manager reads by itself.
