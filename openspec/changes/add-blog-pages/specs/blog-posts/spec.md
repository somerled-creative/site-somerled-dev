## ADDED Requirements

### Requirement: Blog list newest first
The blog list at /posts/ SHALL show published posts newest first, each with date, title, description and tags, ten per page with links to older and newer pages.

#### Scenario: Visitor opens the blog
- **WHEN** a visitor opens /posts/
- **THEN** posts are listed newest first with their date, title, description and tags

#### Scenario: More than ten posts
- **WHEN** twelve posts are published
- **THEN** the first page shows ten and a link to the next page shows the other two

### Requirement: Search posts
The blog list and /search/ SHALL let a visitor search posts by words in their title, description and text.

#### Scenario: Searching
- **WHEN** a visitor types "specs" in the search box
- **THEN** only posts mentioning specs are shown

### Requirement: Browse by topic
The blog list SHALL show a topic filter for each tag, and each tag page SHALL list only that tag's posts.

#### Scenario: Choosing a topic
- **WHEN** a visitor selects the OpenSpec topic
- **THEN** /tags/openspec/ opens and lists only posts tagged OpenSpec

### Requirement: Optional title image
A post with cover.image in its front matter SHALL show that image full width above the text with its alt text and caption; a post without one SHALL show no image area.

#### Scenario: Post with a cover
- **WHEN** a post sets cover.image, cover.alt and cover.caption
- **THEN** the image is shown above the text with that alt text and caption

#### Scenario: Post without a cover
- **WHEN** a post has no cover.image
- **THEN** the text follows the title with no empty image space

### Requirement: Any number of images in the text
Each Markdown image in a post SHALL be shown as a captioned figure filling the text column, with responsive sizes, and the post may contain none or many.

#### Scenario: Image with a caption
- **WHEN** a post contains ![A sailboat](images/boat.jpg "Calm water")
- **THEN** the image is shown in the text column with the caption "Calm water" and alt text "A sailboat"

#### Scenario: Several images
- **WHEN** a post contains three images
- **THEN** all three are shown where they appear in the text

#### Scenario: Missing alt text
- **WHEN** a post contains an image with empty alt text
- **THEN** the build prints a warning naming the post

### Requirement: Readable post text
The post text SHALL sit on a solid dark panel about 70 characters wide and support headings, lists, quotes, inline code and code blocks.

#### Scenario: Copying code
- **WHEN** a reader selects Copy on a code block
- **THEN** the code is copied and the button reads "Copied" for two seconds

### Requirement: On this page list
On screens 980px and wider, a post SHALL show a list of its headings that follows the reader down the page; on narrower screens it SHALL be hidden.

#### Scenario: Jumping to a heading
- **WHEN** a reader selects a heading in the list
- **THEN** the page scrolls to it with the heading clear of the header

### Requirement: Post footer
Each post SHALL end with the author line, an RSS link and links to the older and newer posts where they exist.

#### Scenario: Newest post
- **WHEN** a reader reaches the end of the newest post
- **THEN** only the older post link is shown

### Requirement: No moving sea on blog pages
Blog pages SHALL show the still sunset glow and SHALL NOT show the moving sea animation.

#### Scenario: Reading a post
- **WHEN** a reader opens any post or the blog list
- **THEN** nothing moves in the background
