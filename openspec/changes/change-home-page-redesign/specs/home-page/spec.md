## REMOVED Requirements

### Requirement: Neutral front-page tagline
**Reason**: The interim tagline is replaced by the new hero.
**Migration**: See "Hero introduces the company".

### Requirement: Neutral welcome text
**Reason**: The interim welcome paragraph is replaced by the new front page sections.
**Migration**: See "Hero introduces the company" and "About section".

## ADDED Requirements

### Requirement: Hero introduces the company
The home page SHALL open with the logo, the heading "Somerled" with a changing second word, the line "Building practical integrations with agents.", the agreed supporting sentence, and the buttons "Read the blog" and "About us".

#### Scenario: Visitor opens the home page
- **WHEN** a visitor opens https://www.somerled.dev/
- **THEN** the hero shows the logo, the heading, both lines and both buttons

### Requirement: Changing word is visual only
The second word of the heading SHALL cycle every 2.8 seconds through the nine agreed words, staying centred, while the heading's accessible name stays "Somerled Creative".

#### Scenario: Watching the heading
- **WHEN** a visitor watches the hero for ten seconds
- **THEN** the second word changes, one word visible at a time, and the heading stays centred

#### Scenario: Screen reader
- **WHEN** a screen reader reads the heading
- **THEN** it reads "Somerled Creative"

#### Scenario: Reduced motion
- **WHEN** a visitor has asked for reduced motion
- **THEN** the heading shows "Somerled Creative" and does not change

### Requirement: Recent posts section
The home page SHALL show the newest published post featured, followed by the next two, newest first, and a link to all posts.

#### Scenario: Several posts published
- **WHEN** five posts are published
- **THEN** the newest is featured, the next two are listed below it, and "See all posts" goes to /posts/

#### Scenario: No posts yet
- **WHEN** no posts are published
- **THEN** the section says posts are coming instead of showing an empty list

### Requirement: What we are investigating section
The home page SHALL show the four agreed research topics, each with its heading and one line.

#### Scenario: Reading the topics
- **WHEN** a visitor scrolls to the section
- **THEN** Describing the goal, Reaching agreement before the build, Breaking work into small steps and Evaluating the result are shown with their lines

### Requirement: Cadmus feature
The What we're building section SHALL show the Cadmus card with its agreed text, a sample conversation, and a link to the projects page.

#### Scenario: Following the link
- **WHEN** a visitor selects "See all our projects"
- **THEN** the projects page opens

### Requirement: About section
The home page SHALL include the About Somerled Creative section with the sailboat image, its credit and the agreed two paragraphs.

#### Scenario: Old About links
- **WHEN** a visitor follows the home page menu's About item
- **THEN** the page scrolls to this section

### Requirement: Contact section shows the configured address
The contact section SHALL show the contact address configured in hugo.toml, currently support@somerled.dev, and SHALL NOT have it written into the page template.

#### Scenario: Changing the address
- **WHEN** the address in hugo.toml is changed and the site is rebuilt
- **THEN** the contact section shows the new address

### Requirement: Moving sea saves battery
The moving sea background SHALL appear on the home page only, SHALL stop when the tab is hidden or the hero is off-screen, and SHALL show a still frame with reduced motion.

#### Scenario: Tab hidden
- **WHEN** the visitor switches to another tab
- **THEN** the animation stops until the tab is shown again

#### Scenario: Scrolled past the hero
- **WHEN** the hero is fully off-screen
- **THEN** the animation stops, and starts again when the hero returns

#### Scenario: Reduced motion
- **WHEN** a visitor has asked for reduced motion
- **THEN** a single still frame is drawn and nothing moves
