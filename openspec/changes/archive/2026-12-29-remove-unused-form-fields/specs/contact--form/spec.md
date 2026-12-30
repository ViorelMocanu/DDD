## ADDED Requirements

### Requirement: The lead says where it came from

The form SHALL send the page address and the campaign parameters of that address with the lead.

#### Scenario: Visitor from a campaign

- **GIVEN** a visitor who opened `/contact/` with some of the parameters `utm_source`, `utm_medium`, `utm_term`, `utm_content`, `utm_campaign` and `gclid`
- **WHEN** they send a valid form
- **THEN** the request carries the full page address and each parameter's value, with an empty text for the missing ones
