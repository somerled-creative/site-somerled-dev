# blog-posts Specification

## Purpose

TBD ... Update Purpose after archive

## Requirements

### Requirement: Welcome post unpublished but kept
The "Somerled Creative Sets Sail" post SHALL NOT be published on the live site, and its source file SHALL remain in the project so it can be restored later.

#### Scenario: Post absent from the front page
- **WHEN** a visitor opens the home page
- **THEN** the "Somerled Creative Sets Sail" post is not listed and no posts are listed

#### Scenario: Post absent everywhere else
- **WHEN** a visitor views the Archive, Search, the RSS feed, or the tag and category pages
- **THEN** the "Somerled Creative Sets Sail" post does not appear

#### Scenario: Post kept in the project
- **WHEN** the change is complete
- **THEN** the post's source file still exists in the project and can be republished by changing its publish setting
