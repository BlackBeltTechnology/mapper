## MODIFIED Requirements

### Requirement: Mapper bundles SHALL deploy correctly in Karaf
All mapper OSGi bundles SHALL resolve and start without errors in a Karaf 4.5.1 container.

#### Scenario: Bundle deployment
- **GIVEN** a Karaf 4.5.1 container with mapper features installed
- **WHEN** the container starts
- **THEN** all mapper bundles are in ACTIVE state
