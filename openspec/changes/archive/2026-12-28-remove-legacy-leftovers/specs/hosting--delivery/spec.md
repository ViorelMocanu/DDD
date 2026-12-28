## MODIFIED Requirements

### Requirement: Server configuration ships with the build

The build output SHALL contain the Apache configuration, the endpoint and every static file of the legacy site that pages, browsers or outside services still request, and nothing that must stay private.

#### Scenario: Output inventory

- **GIVEN** a production build
- **WHEN** the output folder is inspected
- **THEN** it contains `.htaccess`, `sideform.php`, `robots.txt`, `sitemap.xml`, the web manifest and the icons, and contains no `env.php`, source map, SCSS source or vendored PHP library
