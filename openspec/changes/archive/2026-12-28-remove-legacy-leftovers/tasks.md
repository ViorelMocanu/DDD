## 1. Campaign values

- [x] 1.1 The browser test for an accepted submission covers all six campaign values, also the ones missing from the address, and passes before the change
- [x] 1.2 The form sends the same request without the hidden fields; the parity test skips them
- [x] 1.3 The request is identical before and after for a set of difficult addresses (repeated, empty, encoded and very long values)

## 2. Files of the old site

- [x] 2.1 `robotfilter.htm` is not in the build
- [x] 2.2 The deploy protects only `env.php`, `.well-known/` and `php_errorlog`
- [x] 2.3 `DEPLOY.md` no longer describes the week of protection

## 3. Close

- [x] 3.1 The build before and after differs only in the contact page and `robotfilter.htm`
- [x] 3.2 `pnpm verify`, `pnpm test` and `pnpm test:e2e` pass
- [x] 3.3 `docs/agent/session-resume.md` and `docs/agent/change-log.md` updated
