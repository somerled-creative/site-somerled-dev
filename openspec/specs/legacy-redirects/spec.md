# legacy-redirects Specification

## Purpose

TBD ... Update Purpose after archive

## Requirements

### Requirement: About page redirects to the home page About section
The site SHALL permanently redirect `/about/` to the About section of the home page (`/#about`).

#### Scenario: Visitor follows an old About link
- **WHEN** a visitor opens https://www.somerled.dev/about/
- **THEN** the response is a permanent (301) redirect
- **AND** the browser lands on the home page at its About section

### Requirement: Archive redirects to the blog list
The site SHALL permanently redirect `/archives/` to the blog list at `/posts/`.

#### Scenario: Visitor follows an old Archive link
- **WHEN** a visitor opens https://www.somerled.dev/archives/
- **THEN** the response is a permanent (301) redirect to /posts/

### Requirement: Category pages redirect to the blog list
The site SHALL permanently redirect `/categories/` and every address under it to the blog list at `/posts/`.

#### Scenario: Category index
- **WHEN** a visitor opens https://www.somerled.dev/categories/
- **THEN** the response is a permanent (301) redirect to /posts/

#### Scenario: A single category
- **WHEN** a visitor opens https://www.somerled.dev/categories/devlog/
- **THEN** the response is a permanent (301) redirect to /posts/

### Requirement: Retired welcome post redirects to the blog list
The site SHALL permanently redirect `/posts/somerled-creative-sets-sail/` to the blog list at `/posts/`.

#### Scenario: Visitor follows a link to the old welcome post
- **WHEN** a visitor opens https://www.somerled.dev/posts/somerled-creative-sets-sail/
- **THEN** the response is a permanent (301) redirect to /posts/

### Requirement: Current addresses are not redirected
The site SHALL NOT redirect addresses that still exist on the new site.

#### Scenario: Pages that remain
- **WHEN** a visitor opens /, /posts/, /projects/, /tags/, /search/ or /index.xml
- **THEN** the page or feed is served directly with no redirect
