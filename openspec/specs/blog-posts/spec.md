# blog-posts Specification

## Purpose

TBD ... Update Purpose after archive

## Requirements

### Requirement: Old welcome post deleted
The "Somerled Creative Sets Sail" post SHALL NOT exist in the project or on the live site.

#### Scenario: Post file removed
- **WHEN** the change is complete
- **THEN** content/posts/2026-06-23-welcome-to-somerled-creative.md no longer exists

#### Scenario: Post absent from the site
- **WHEN** a visitor views the home page, the blog list, search, the RSS feed or tag pages
- **THEN** the "Somerled Creative Sets Sail" post does not appear
