# Remove two unused hidden form fields

## Why

The contact form still carries two hidden fields of the old site, `urlAjax` and `side_url`. Nothing reads them: the script posts to its own fixed address and takes the page address from the browser, the endpoint accepts only the script's JSON request, and the published Tag Manager container has no variable that looks at page elements (read again on 2026-12-29). The owner approved the removal on 2026-12-29.

## What Changes

- The two fields leave the contact page. The trap field against spam is the only hidden field left.
- The request that the form sends stays the same. It still has a value named `side_url`, the address of the page, because the endpoint stores it with the lead. The script fills it, not the field.

Visitors see no difference.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `contact--form`: new requirement that writes down what already happens and must survive this change: the page address and the campaign values travel with the lead.

## Impact

- `src/pages/contact.astro`
- `tests/e2e/behaviour.spec.ts` checks the whole request, so a missing or an extra value fails.
- `tests/parity/parity.spec.ts` skips the hidden fields of the form with one rule instead of a list of names.
- No dependency change.

## Non-goals

- No change to the endpoint, the emails, the stored lead or the events.
- No change to `scripts/verify-live.mjs`.
