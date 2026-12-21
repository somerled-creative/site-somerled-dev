# site-content Specification

## Purpose

TBD ... Update Purpose after archive

## Requirements

### Requirement: No game studio references
The website project SHALL NOT mention Godot, game development, Polliwog Hop or SCC Leaderboards anywhere outside the records of past changes.

#### Scenario: Searching the project
- **WHEN** someone searches the project for "Godot", "game", "Polliwog" or "Leaderboards"
- **THEN** the only matches are in openspec/changes/archive/

#### Scenario: The site still builds
- **WHEN** the site is built after the change
- **THEN** the build succeeds with no errors

### Requirement: Projects list shows Cadmus and Project Sentinel only
The projects list SHALL contain exactly two projects: Cadmus, marked as in development and linking to https://cadmus.work/, and Project Sentinel, marked as in development with no link.

#### Scenario: Visitor opens the Projects page
- **WHEN** a visitor opens /projects/
- **THEN** only Cadmus and Project Sentinel are listed
- **AND** the page does not mention games or Godot

### Requirement: About page removed
The site SHALL NOT have a standalone About page.

#### Scenario: About page absent
- **WHEN** the site is built
- **THEN** no page is generated at /about/

### Requirement: Search description fits the company
The site's search engine description SHALL describe Somerled Creative as an AI research and integrations company.

#### Scenario: Description on the home page
- **WHEN** a visitor or search engine reads the home page description
- **THEN** it describes AI research and integrations and does not mention games or Godot

### Requirement: Authoring guides fit the new blog
The new-post template and the agent and writing guides SHALL describe a blog about practical AI agent workflows, with no Godot or game development front matter, categories, tags, examples or wording.

#### Scenario: Creating a new post
- **WHEN** someone creates a post from the post template
- **THEN** its front matter has no Godot or game development values

#### Scenario: Reading the agent guide
- **WHEN** an agent reads AGENTS.md before editing a post
- **THEN** the guide describes Somerled Creative as an AI research and integrations company

### Requirement: Unused translations removed
The project SHALL NOT contain the unused Spanish, French and Portuguese project lists, the multilingual guide or the commented-out language settings.

#### Scenario: Project files
- **WHEN** the change is complete
- **THEN** data/es, data/fr, data/pt and MULTILINGUAL.md no longer exist
- **AND** hugo.toml has no commented-out language blocks

### Requirement: Old game images removed
The project SHALL NOT contain the old game cover images, and SHALL keep the sailboat image used by the home page.

#### Scenario: Image files
- **WHEN** the change is complete
- **THEN** the Polliwog Hop and other game cover images no longer exist
- **AND** static/images/posts/scc-sets-sail-cover.jpg still exists
