# home-page Specification

## Purpose

TBD ... Update Purpose after archive

## Requirements

### Requirement: Neutral front-page tagline
The home page SHALL show the tagline "Software projects and the stories behind them" under the site name, in place of "Developing Games for Fun and Profit".

#### Scenario: Visitor opens the home page
- **WHEN** a visitor opens https://www.somerled.dev/
- **THEN** the tagline under "Somerled Creative" reads "Software projects and the stories behind them"
- **AND** the logo and site name are shown as before

### Requirement: Neutral welcome text
The home page SHALL show the welcome text "Ahoy! And welcome to Somerled Creative. We're documenting the projects we're working on here. Read on to get a behind-the-scenes look at what we're building." and SHALL NOT mention games.

#### Scenario: Visitor reads the welcome
- **WHEN** a visitor opens the home page
- **THEN** the welcome paragraph shows the new text exactly
- **AND** no text on the home page refers to creating games

### Requirement: Menu and social links unchanged
The home page SHALL keep the existing main menu and the YouTube, GitHub, LinkedIn and RSS links.

#### Scenario: Links still present
- **WHEN** a visitor opens the home page
- **THEN** the main menu and the YouTube, GitHub, LinkedIn and RSS links are shown and work as before
