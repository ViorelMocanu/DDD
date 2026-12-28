# Remove leftovers of the old site

## Why

A codebase audit in December 2026 found three things that are kept only because the old site had them. The owner approved their removal on 2026-12-28.

- `robotfilter.htm` is one unfinished sentence from 2022. No page, script, sitemap or robots file links to it.
- The deploy workflow protects the old site's styles and scripts on the server, for pages cached before the switch of 2026-11-11. Browsers kept those pages for one day, and the planned week is long over.
- The contact form copies the campaign values from the address into six hidden fields, then reads them back when it sends. Nothing else reads the fields: the published Tag Manager container has no variable that looks at the page.

## What Changes

- `robotfilter.htm` leaves the build.
- The deploy workflow no longer protects `_elderjs/` and `resources/script.js`, so the next real deploy deletes them from the server.
- The six hidden campaign fields leave the contact page. The script sends the same values straight from the address.

Visitors see no difference on any page. The address `/robotfilter.htm` stops working after the next deploy.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `hosting--delivery`: the build carries the old site's static files that something still requests, not every file it served.

`contact--form` has no requirement change: the form sends the same request as before. The deploy requirement in `hosting--delivery` already names only `env.php`, `.well-known/` and `php_errorlog` as protected, so the workflow now matches it.

## Impact

- `public/robotfilter.htm`, `.github/workflows/deploy.yml`, `src/pages/contact.astro`, `src/scripts/contact-form.ts`
- `tests/parity/parity.spec.ts` skips the six fields, because the old site still has them.
- `DEPLOY.md` and `docs/agent/session-resume.md`
- No dependency change.

## Non-goals

- No deploy and no change on the server as part of this work.
- No change to the endpoint, the emails, the events or the analytics ids.
- The other hidden fields (`urlAjax`, `side_url` and the trap field) stay.
