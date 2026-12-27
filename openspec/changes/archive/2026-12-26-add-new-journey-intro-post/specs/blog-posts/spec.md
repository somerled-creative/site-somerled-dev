## ADDED Requirements

### Requirement: Introductory post kept as a draft
The project SHALL contain the post "Somerled Creative, a new journey" at content/posts/2027-01-05-somerled-creative-a-new-journey.md, with the agreed front matter and text, marked as a draft so it is not published.

#### Scenario: File present with the agreed content
- **WHEN** the change is complete
- **THEN** the file exists with the title, description, slug, tags, author, cover and body text given in the proposal
- **AND** its front matter has draft: true

#### Scenario: Not on the live site
- **WHEN** the site is built for production
- **THEN** the post does not appear on the home page, the blog list, search, tag pages or the RSS feed

#### Scenario: Visible in a draft build
- **WHEN** the site is built with drafts included
- **THEN** the post renders at /posts/somerled-creative-a-new-journey/ with the sailboat cover image and its caption

#### Scenario: Only one file changes
- **WHEN** the change is reviewed
- **THEN** the only content change is the new post file, and the existing sailboat image is reused rather than copied
