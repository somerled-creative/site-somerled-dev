# Tasks: Add Legacy Redirects

- [x] 1. Read `firebase.json` to understand current hosting configuration.
- [x] 2. Add a `redirects` array to the `hosting` block in `firebase.json` with four 301 redirect rules:
  - `/about/**` → `/#about`
  - `/archives/**` → `/posts/`
  - `/categories/**` → `/posts/`
  - `/posts/somerled-creative-sets-sail/**` → `/posts/`
- [x] 3. Validate the `firebase.json` is valid JSON after the edit.
- [x] 4. Commit the change with a descriptive message and push.
