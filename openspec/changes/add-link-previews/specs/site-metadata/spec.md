## ADDED Requirements

### Requirement: Link previews on every page
Every page SHALL include Open Graph and Twitter card tags with its title, description, address, site name and an image.

#### Scenario: Sharing the home page
- **WHEN** the home page address is pasted into LinkedIn
- **THEN** the preview shows the title, the company description and the default share image

#### Scenario: Sharing a post with a cover
- **WHEN** a post with a cover image is shared
- **THEN** the preview shows the post's title, description and cover image

#### Scenario: Sharing a post without a cover
- **WHEN** a post without a cover image is shared
- **THEN** the preview shows the default share image

### Requirement: Default share image
The site SHALL provide a 1200 by 630 pixel default share image with the logo and "Somerled Creative" on the deep-sea background.

#### Scenario: Image available
- **WHEN** a link preview requests the default image
- **THEN** a 1200 by 630 image with the logo and name is returned

### Requirement: Canonical addresses and descriptions
Every page SHALL declare its canonical address on www.somerled.dev and a description.

#### Scenario: Page head
- **WHEN** a search engine reads any page
- **THEN** it finds a canonical link on https://www.somerled.dev/ and a description

### Requirement: Search engine files
The site SHALL keep generating sitemap.xml and robots.txt, listing every public page including the privacy notice.

#### Scenario: Site map
- **WHEN** a search engine reads /sitemap.xml
- **THEN** it lists the home page, blog pages, projects page and privacy notice
