## REMOVED Requirements

### Requirement: Welcome post unpublished but kept
**Reason**: The old welcome post describes the former game studio and will not be republished.
**Migration**: The post is deleted; its address redirects to the blog list (see the request "Redirects for old website addresses"). Its sailboat image is kept for the home page.

## ADDED Requirements

### Requirement: Old welcome post deleted
The "Somerled Creative Sets Sail" post SHALL NOT exist in the project or on the live site.

#### Scenario: Post file removed
- **WHEN** the change is complete
- **THEN** content/posts/2026-06-23-welcome-to-somerled-creative.md no longer exists

#### Scenario: Post absent from the site
- **WHEN** a visitor views the home page, the blog list, search, the RSS feed or tag pages
- **THEN** the "Somerled Creative Sets Sail" post does not appear
