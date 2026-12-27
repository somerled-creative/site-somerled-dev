# Tasks

## 1. Create the introductory post

- [x] 1.1 Create `content/posts/` directory and add the post file `2027-01-05-somerled-creative-a-new-journey.md` with the exact front matter and body from the proposal, then verify the file exists and contains `draft: true`

## 2. Verify the change

- [x] 2.1 Run `tools/check.sh` to confirm the change passes all CI gates, then report results

## 3. Pin the Hugo version in CI (engineer follow-up)

- [x] 3.1 Set `hugo-version: "0.158.0"` (replacing `"latest"`) in `.github/workflows/firebase-hosting-pull-request.yml` and `.github/workflows/firebase-hosting-merge.yml`, then verify a production and a draft build with Hugo 0.158.0. The plain version string is required because `peaceiris/actions-hugo` rejects the `v` prefix.

## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
