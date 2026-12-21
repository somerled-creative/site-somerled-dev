## REMOVED Requirements

### Requirement: Menu and social links unchanged
**Reason**: The About page is removed and there is no YouTube channel.
**Migration**: Replaced by "Menu and social links" below.

## ADDED Requirements

### Requirement: Menu and social links
The main menu SHALL NOT include About, and the site SHALL show only the GitHub, LinkedIn and RSS social links.

#### Scenario: Menu without About
- **WHEN** a visitor opens the home page
- **THEN** the main menu has no About item

#### Scenario: Social links
- **WHEN** a visitor opens the home page
- **THEN** the GitHub, LinkedIn and RSS links are shown and work
- **AND** no YouTube, Steam, App Store or Play Store link is shown
