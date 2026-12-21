## ADDED Requirements

### Requirement: Privacy notice page
The site SHALL have a privacy notice at /privacy/ with the agreed sections: what we collect, how we use it, who helps us, cookies and tracking, how long we keep it, your choices and changes, plus a last updated date.

#### Scenario: Visitor reads the notice
- **WHEN** a visitor opens /privacy/
- **THEN** the notice says details are used only to reply, never for marketing, and names Firebase and Brevo

### Requirement: Notice linked from the form and footer
The privacy notice SHALL be linked from the line under the contact form and from the footer of every page.

#### Scenario: Link under the form
- **WHEN** a visitor reads under the contact form
- **THEN** they see "We use your details only to reply to you, never for marketing." with a link to /privacy/
