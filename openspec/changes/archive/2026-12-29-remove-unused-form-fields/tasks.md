## 1. Hidden fields

- [x] 1.1 Nothing reads the two fields: form script, endpoint, tests, Tag Manager container
- [x] 1.2 The browser test for an accepted submission checks the whole request and passes before the change
- [x] 1.3 The contact page has no fields `urlAjax` and `side_url`; the parity test skips hidden form fields with one rule
- [x] 1.4 The request is identical before and after for a set of difficult addresses

## 2. Close

- [x] 2.1 The build before and after differs only in the contact page
- [x] 2.2 `pnpm verify`, `pnpm test` and `pnpm test:e2e` pass
- [x] 2.3 `docs/agent/session-resume.md` and `docs/agent/change-log.md` updated
