## ADDED Requirements

### Requirement: Our projects page leads with Cadmus
The page at /projects/ SHALL be titled "Our projects" and SHALL show Cadmus first as a feature card with its description, a sample conversation and a link to https://cadmus.work/ that says it opens the sign-in.

#### Scenario: Visitor opens the page
- **WHEN** a visitor opens /projects/
- **THEN** the heading reads "Our projects" and Cadmus is the first and largest entry

#### Scenario: Following the Cadmus link
- **WHEN** a visitor selects the Cadmus link
- **THEN** https://cadmus.work/ opens

### Requirement: Project Sentinel portfolio entry
The page SHALL show Project Sentinel after Cadmus, with its description and the three facts, and no link.

#### Scenario: Reading the Sentinel entry
- **WHEN** a visitor reads the Project Sentinel card
- **THEN** it shows the description and the Data used, AI model used and The note itself facts

### Requirement: Entries come from the projects data
The page SHALL take each project's name, text, link and facts from the projects data file.

#### Scenario: Editing a project
- **WHEN** the Sentinel description is changed in the data file and the site is rebuilt
- **THEN** the page shows the new description

### Requirement: Current page marked in the menu
On the Our projects page, the menu SHALL mark Our projects as the current page.

#### Scenario: Menu on the projects page
- **WHEN** a visitor opens /projects/
- **THEN** Our projects is underlined in the menu and marked as current
