## ADDED Requirements

### Requirement: Messages reach the configured address
A message sent with the contact form SHALL be delivered by email to the address set in hugo.toml, with the visitor's email as the reply-to address.

#### Scenario: Visitor sends a message
- **WHEN** a visitor fills in name, email and message and selects Send message
- **THEN** an email with their name, email and message arrives at support@somerled.dev
- **AND** replying to it addresses the visitor
- **AND** the form is replaced by "Message sent"

#### Scenario: Changing the address
- **WHEN** the contact address in hugo.toml is changed and the site is deployed
- **THEN** new messages go to the new address

### Requirement: Recipient cannot be chosen by the browser
The contact function SHALL ignore any recipient sent with a request and SHALL only send to the configured address.

#### Scenario: Tampered request
- **WHEN** a request to /api/contact includes another recipient address
- **THEN** the message, if sent at all, goes only to the configured address

### Requirement: Brevo key kept as a secret
The Brevo API key SHALL be stored as the Firebase secret BREVO_API_KEY and SHALL NOT appear in the repository.

#### Scenario: Searching the repository
- **WHEN** someone searches the repository for the Brevo key
- **THEN** it is not found, and functions/.secret.local is ignored by git

### Requirement: Required fields and clear errors
The form SHALL require a name, a valid email address and a message, and SHALL explain any problem next to the field concerned.

#### Scenario: Missing email
- **WHEN** a visitor sends the form without an email address
- **THEN** nothing is sent and the email field says an address is needed

### Requirement: Spam protection
The contact function SHALL drop messages that fill in the hidden honeypot field and SHALL accept at most 5 messages per hour from one IP address.

#### Scenario: Bot fills the hidden field
- **WHEN** a submission includes a value in the honeypot field
- **THEN** no email is sent and the response looks like success

#### Scenario: Too many messages
- **WHEN** a sixth message arrives from the same IP address within an hour
- **THEN** it is not sent and the visitor is told to try again later or write to support@somerled.dev

### Requirement: Failure offers a fallback
If a message cannot be sent, the form SHALL say so and show support@somerled.dev to write to directly, keeping what the visitor typed.

#### Scenario: Email service unavailable
- **WHEN** Brevo returns an error
- **THEN** the visitor sees that the message could not be sent, their text is kept, and the address is shown

### Requirement: Function deployed with the site
The GitHub Actions deployment SHALL deploy the contact function together with hosting.

#### Scenario: Merge to main
- **WHEN** a change is merged to main
- **THEN** both hosting and the contact function are deployed
