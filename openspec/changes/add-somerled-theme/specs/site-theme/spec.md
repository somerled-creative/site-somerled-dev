## ADDED Requirements

### Requirement: Own theme replaces PaperMod
The site SHALL be built with its own theme and SHALL NOT depend on PaperMod.

#### Scenario: Build without PaperMod
- **WHEN** the site is built from a fresh checkout
- **THEN** the build succeeds without fetching the PaperMod submodule
- **AND** the RSS feed and search index are still generated

### Requirement: Fonts served from the site
The site SHALL serve Archivo and JetBrains Mono from its own address and SHALL NOT request fonts from Google or any other font service.

#### Scenario: Loading a page
- **WHEN** a visitor opens any page
- **THEN** fonts load from www.somerled.dev
- **AND** no request goes to fonts.googleapis.com or fonts.gstatic.com

### Requirement: Night colour scheme on every page
Every page SHALL use the dark Night colours: the deep-sea gradient background, a still orange sunset glow behind the content, light text and the ember, sunset and swell accents.

#### Scenario: Any page
- **WHEN** a visitor opens any page other than the home page
- **THEN** the background shows the gradient and the still sunset glow
- **AND** no moving wave animation is shown

### Requirement: Home page menu links to its sections
On the home page, the header menu SHALL sit on the right and link to Blog, What we're building, Our projects, About and Contact, where all but Our projects are sections of the home page.

#### Scenario: Using the home page menu
- **WHEN** a visitor on the home page selects What we're building
- **THEN** the page scrolls to that section with its heading clear of the sticky header

#### Scenario: No contact button in the header
- **WHEN** a visitor views any page
- **THEN** the header has no Get in touch button

### Requirement: Other pages show a short menu with the current page marked
On every page except the home page, the header menu SHALL show only Blog and Our projects, and SHALL mark the current one with an underline and aria-current.

#### Scenario: Reading a blog post
- **WHEN** a visitor opens a blog post
- **THEN** the menu shows only Blog and Our projects
- **AND** Blog is underlined and marked as the current page

#### Scenario: Viewing the projects page
- **WHEN** a visitor opens /projects/
- **THEN** Our projects is underlined and marked as the current page

### Requirement: Shared footer
Every page SHALL end with a footer showing the copyright line for Somerled Creative LLC with the current year, links to Home, Blog, Our projects, Search and Privacy, and links to LinkedIn, GitHub and RSS.

#### Scenario: Footer links
- **WHEN** a visitor opens any page
- **THEN** the footer shows those links and each one works

### Requirement: Designed Not found page with a nautical phrase
An address that does not exist SHALL show the branded Not found page with one phrase from the agreed list, chosen at random when the page loads, and links to the home page and the blog.

#### Scenario: Unknown address
- **WHEN** a visitor opens an address that does not exist
- **THEN** the response status is 404
- **AND** the page shows one of the ten agreed phrases, the explanation line and the two buttons

#### Scenario: Different visits
- **WHEN** the Not found page is loaded several times
- **THEN** the phrase can differ between loads

#### Scenario: Scripts turned off
- **WHEN** the Not found page loads without scripts
- **THEN** the first phrase, "This page has drifted past the horizon.", is shown

### Requirement: Keyboard focus is always visible
Every link, button and form field SHALL show a 3px sunset-coloured focus outline when reached by keyboard.

#### Scenario: Tabbing through a page
- **WHEN** a visitor moves through a page with the Tab key
- **THEN** each focused control shows the outline

### Requirement: No comments
The site SHALL NOT show a comment area on any page.

#### Scenario: Post without comments
- **WHEN** a visitor reads a blog post
- **THEN** no comment area or comment script is present
