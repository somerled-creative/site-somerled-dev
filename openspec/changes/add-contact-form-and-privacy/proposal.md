# Contact form and privacy notice

## Why

The front page invites visitors to say hello. The form needs to actually deliver messages to support@somerled.dev, without exposing the address to spammers or letting the form be used to email anyone else. Because it collects names and email addresses, the site also needs a short privacy notice.

In the requester's words:

> The contact form will be powered by a Firebase function. The Blaze plan has already been activated.
> I am getting the email sending setup for the domain now using Brevo. The email address does exist already and the appropriate SPF and DKIM records have already been created for the domain. The only thing that needs to be defined is where the Brevo API key will be added to the project (e.g. .env file, GitHub secret).
> A good boilerplate privacy notice can be added that basically covers that the email addresses will not be collected and used for marketing purposes. The email addresses will be used exclusively for correspondence.
> Email address for now will be support@somerled.dev and should be configurable in a toml file rather than hard-coded into the page.

## What Changes

- **Firebase function** (Cloud Functions for Firebase, in a `functions/` folder) served at `/api/contact` through a Firebase Hosting rewrite. It accepts name, email and message from the home page form and sends them through the Brevo transactional email API.
  - The recipient comes from configuration only: `params.contactEmail` in `hugo.toml` (currently support@somerled.dev), passed to the function at deploy time. The browser never sends or chooses a recipient.
  - The email arrives from a somerled.dev sender address with Reply-To set to the visitor's email, and a subject naming the visitor.
  - **The Brevo API key is a Firebase secret** named `BREVO_API_KEY` (Google Secret Manager), set with `firebase functions:secrets:set BREVO_API_KEY` and read with `defineSecret`. It is never stored in the repository, in `.env` files or in GitHub. For the local emulator it lives in `functions/.secret.local`, which git ignores.
  - Spam protection: a hidden honeypot field (filled in means silently dropped), checks for required fields, a valid email and a length limit on each field, and a rate limit of 5 messages per visitor IP address per hour.
- **The form** on the home page (fields from request #10): name, email and message are required. On send, the button shows that it is sending; on success the form is replaced by "Message sent" and "We will reply to the email address you gave."; on failure it says the message could not be sent and offers support@somerled.dev to write to directly. Errors are explained next to the field they concern.
- Under the form: "We use your details only to reply to you, never for marketing." with a link to the privacy notice.
- **Deployment**: the GitHub Actions workflows deploy the function as well as hosting. The deploy service account is given access to read the `BREVO_API_KEY` secret.
- **Privacy notice** at `/privacy/`, linked from the footer (request #9) and from under the form, with this text:
  - Intro: "Somerled Creative LLC runs somerled.dev. Questions about this notice go to support@somerled.dev. This notice explains what happens to the details you send us through this website. In short: we use them to reply to you, and for nothing else."
  - What we collect: the name, email address and message entered in the contact form, nothing else; the hosting provider may keep short technical logs, such as IP addresses, for security, which we do not use to identify anyone.
  - How we use it: only to read and reply to the message and keep a record of the conversation. No mailing list, no marketing, no selling or sharing for anyone else's use.
  - Who helps us: Google Firebase hosts the site and runs the form; Brevo delivers the form to our inbox and carries our replies.
  - Cookies and tracking: no advertising or tracking cookies and no analytics; fonts are served from our own site.
  - How long we keep it: as long as the conversation needs it, deleted when no longer needed or on request.
  - Your choices: ask to see, correct or delete your details by writing to support@somerled.dev; we reply within 30 days.
  - Changes: updates are posted here with a new "Last updated" date.
- Out of scope: the form's layout (request #10), a mailing list, and analytics.

## Capabilities

### New Capabilities
- `contact-form`: sending a message to Somerled Creative from the website.
- `privacy-notice`: the site's privacy notice page.

### Modified Capabilities
- None.

## Impact

- The Somerled Creative website (somerled.dev): a new Firebase function, `firebase.json` rewrites, `hugo.toml` settings, the GitHub Actions workflows, and a new privacy page.
- Visitors who write to Somerled Creative; the owner, who receives their messages at support@somerled.dev.
- Design reference (private to the owner; described above): the contact section of the "Front page" and the "Privacy notice" page of the website mockup, https://claude.ai/artifact/WNyrpknGTiJzFM4Rdb7qFQ.
